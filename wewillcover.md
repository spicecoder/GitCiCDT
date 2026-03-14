we will cover:->>

Short conceptual difference: CI vs CD

Branch / environment mental model (working → staging → deploy)

Versioning & image-tag convention (how Git becomes the source-of-truth for releases)

Minimal, copy-paste GitHub Actions: CI, staging CD, production CD (with promotion)

Team process checklist / roles (so a learner can repeatably run a team workflow)
--------------------------------------------------------------------------------
1 — CI vs CD (one-line definitions)

CI (Continuous Integration): automated checks that run on development activity (PRs or commits) — lint, tests, build. Goal: catch defects early and produce artifacts (builds, images).

CD (Continuous Delivery / Deployment): automated promotion of a validated artifact into environments (staging, production). CD is triggered by pushes to specific branches, tags, or by manual promotion. Goal: reliably move the tested artifact from staging → production.

Key mental separation: CI validates code; CD promotes validated artifacts.

2 — Branch / environment mental model (working → staging → deploy)

A simple, repeatable set of branches and their purpose:

feature/* — developer work on a small change. PR → develop or staging.

develop or integration — an integration branch where successful feature PRs land. CI runs on PRs and on develop. Deploy to ephemeral or developer preview if desired.

staging — branch that triggers staging CD. Used by QA and integration tests. Builds here become the staging image.

main / master — protected branch; only merge release PRs / tags. Merge or tag triggers production CD.

release/* or tags (e.g. v1.2.3) — definitive releases. Create a tag for production; use semantic version vMAJOR.MINOR.PATCH. Tags are the most trustworthy source-of-truth for images.

Mental flow: feature → develop → staging (auto-deploy) → QA → tag/release → main/production.

3 — Versioning & image-tag conventions

Use semantic versioning (semver) and also tag images with commit SHA for traceability.

Image tagging policy (recommended):

ghcr.io/<owner>/<repo>:v1.2.3 — the semantic release tag (primary canonical image).

ghcr.io/<owner>/<repo>:staging — latest staging build (mutable).

ghcr.io/<owner>/<repo>:sha-abcdef — commit-specific tag for debug/rollback.

How Git becomes repository-of-images:

Use Git tags (git tag v1.2.3 → git push origin v1.2.3) to mark a release. CI/CD reads the tag, builds the image, pushes v1.2.3 and sha-.... The repository (via tags) becomes the canonical record of published images and their sources.

Optional: embed the image digest in the release notes or in the deployment manifest.

4 — Minimal GitHub Actions templates

Below are copy-pasteable workflows. They assume:

A single Dockerfile at repo root (or a server/ directory; adapt context/file).

Using GitHub Container Registry (GHCR) with GITHUB_TOKEN for write permissions (works for packages if org/repo allows it).

secrets only needed if you deploy to an external cloud provider.

4A — ci.yml (CI on PRs and pushes to develop/main)

Runs lint, tests, builds artifact (and optionally builds docker image but does not push).

# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [ develop, main ]
  push:
    branches: [ develop, main ]
  workflow_dispatch:

jobs:
  test-build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x, 20.x]

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm test

      - name: Build (artifact)
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: web-build
          path: ./build   # adjust to your build output

Notes: CI must be fast; fail early on lint or tests. Artifacts are uploaded so CD can consume them (or you can rebuild in CD).

4B — staging-deploy.yml (build image & push to GHCR, deploy to staging)

Triggered on push to the staging branch. Build & push image; optionally run a deploy step (ssh, cloud CLI, or provider action).

# .github/workflows/staging-deploy.yml
name: Staging Deploy

on:
  push:
    branches: [ staging ]

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup QEMU (for cross-platform)
        uses: docker/setup-qemu-action@v2

      - name: Setup buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to GHCR
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v4
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:staging
            ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:sha-${{ github.sha }}

      - name: Optional: Deploy to staging host
        env:
          IMAGE: ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:staging
        run: |
          echo "Deploy step would use $IMAGE"
          # Example: ssh user@staging 'docker pull $IMAGE && docker-compose up -d'
          # Or call cloud provider CLI to update service with $IMAGE

Important: Make your staging environment accept image:staging and have a process for rolling back (pull older sha if required).

4C — release-and-prod.yml (create release from tag → build image & deploy to production)

Trigger on push tags. This ensures production images are only created from explicit release tags (v1.2.3).

# .github/workflows/release-and-prod.yml
name: Release & Deploy to Production

on:
  push:
    tags:
      - 'v*.*.*'   # match semver tags like v1.2.3
  workflow_dispatch:

permissions:
  contents: read
  packages: write
  id-token: write

jobs:
  build-push-and-deploy:
    runs-on: ubuntu-latest
    environment:
      name: production   # configure environment protection in repo settings
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to GHCR
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push image (semver + sha)
        uses: docker/build-push-action@v4
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:${{ github.ref_name }}
            ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:sha-${{ github.sha }}

      - name: Deploy to production
        env:
          IMAGE: ghcr.io/${{ github.repository_owner }}/${{ github.repository }}:${{ github.ref_name }}
        run: |
          echo "Production deploy using $IMAGE"
          # Example: gcloud run deploy ... --image $IMAGE
          # Or kubectl set image deployment/myapp myapp=$IMAGE

Production safety: set environment: production and configure required reviewers and wait rules in the repository settings so that deployment requires manual approval (optional but recommended).

5 — Promotion strategies (how to move a staging artifact to prod)

Two common approaches:

A. Rebuild from same commit / tag

After QA approve on staging, create a Git tag vX.Y.Z at the exact commit that was tested and push the tag. The release-and-prod.yml will build & push semver-tagged image and deploy it. Advantage: identical source-to-release traceability.

B. Promote existing staging image (artifact promotion)

Use the sha-abcdef image created by staging and retag/push it as vX.Y.Z (no rebuild). This requires token/permissions to tag/push the image in the registry. Advantage: faster, guarantees identical image digest. Use registry APIs or docker pull → docker tag → docker push.

Which to choose? For small teams, (A) is simpler and auditable. For strict reproducibility and speed, (B) is common in larger CI/CD pipelines.

6 — Team process template (repeatable checklist)

Use this as a one-page SOP for the team:

Developer creates feature/xxx branch → opens PR to develop.

CI runs on PR: lint → tests → build. Fix until CI passes.

PR approved by at least one reviewer (branch protection rules enforce this).

Merge into develop. CI runs on develop. Optionally auto-deploy to preview.

When a set of features is ready, open PR from develop → staging (or push to staging). On push to staging, CD builds and publishes :staging image and deploys to staging.

QA tests on staging. If issues, fix on feature/* → PR → develop and repeat.

On QA signoff, create git tag -a vMAJOR.MINOR.PATCH -m "release notes" at the tested commit and git push origin vMAJOR.MINOR.PATCH. This triggers production release build and deploy.

Update changelog and release notes (link PRs and issues). Postmortem any failures.

Roles:

Developer — write code and tests, open PRs.

Reviewer — verify code quality and run local repro.

Release manager / QA — approves staging → release, runs acceptance tests.

Ops (optional) — manages infra secrets & protects production environment.

7 — Practical tips & anti-patterns

Do keep CI green — make CI fast (split long-running integration tests to nightly).

Do tag and release from Git; the tag is the canonical release artifact.

Do store secrets (cloud keys) in GitHub Secrets; limit scopes.

Do use environment protection (required reviewers) before production job runs.

Don’t let main be directly force-pushed — protect it.

Don’t push ephemeral credentials into CI logs. Use ACTIONS_STEP_DEBUG only when troubleshooting & do not enable in production.

Do tag images with both vX.Y.Z and sha-... to allow deterministic rollbacks.

8 — Extra: Quick snippet — how to create and push a release tag

Run locally (on tested commit):

# create signed/annotated tag
git tag -a v1.2.3 -m "Release v1.2.3 - summary of changes"
git push origin v1.2.3
# This push will trigger release-and-prod.yml