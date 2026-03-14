below is a ready-to-drop GitHub Actions workflow that captures push and pull_request events, writes a one-line JSON record (timestamp, event type, branch, user ids, commit/PR info) into a branch-specific log file, and uploads that file as an artifact. Each run produces an artifact named for the branch so you can collect a sequence of activity artefacts over time.

Save this as .github/workflows/branch-activity-log.yml in your repo.

name: Branch activity logger

on:
  push:
    branches: ['**']
  pull_request:
    branches: ['**']
  workflow_dispatch:

permissions:
  contents: read

jobs:
  log-activity:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout (for workspace)
        uses: actions/checkout@v4

      - name: Install jq (JSON parsing)
        run: |
          sudo apt-get update -y
          sudo apt-get install -y jq

      - name: Build activity record and append to log
        env:
          GITHUB_EVENT_PATH: ${{ github.event_path }}
          GITHUB_EVENT_NAME: ${{ github.event_name }}
          GITHUB_ACTOR: ${{ github.actor }}
          GITHUB_SHA: ${{ github.sha }}
          REPO: ${{ github.repository }}
        run: |
          set -euo pipefail

          # timestamp in UTC ISO
          timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

          event="${GITHUB_EVENT_NAME}"
          actor="${GITHUB_ACTOR}"
          sha="${GITHUB_SHA}"
          repo="${REPO}"

          # default branch placeholder
          branch="unknown"
          pr_number=""
          pr_action=""
          pusher_name=""
          pusher_email=""
          pr_user=""

          # parse the GitHub event payload (available in GITHUB_EVENT_PATH)
          if [ "$event" = "push" ]; then
            branch=$(jq -r '.ref' "${GITHUB_EVENT_PATH}" | sed 's#refs/heads/##')
            # pusher details (may be null for some push contexts)
            pusher_name=$(jq -r '.pusher.name // empty' "${GITHUB_EVENT_PATH}")
            pusher_email=$(jq -r '.pusher.email // empty' "${GITHUB_EVENT_PATH}")
          elif [ "$event" = "pull_request" ]; then
            # use the base branch (where the PR targets) as the branch of interest
            branch=$(jq -r '.pull_request.base.ref // empty' "${GITHUB_EVENT_PATH}")
            pr_number=$(jq -r '.pull_request.number // empty' "${GITHUB_EVENT_PATH}")
            pr_action=$(jq -r '.action // empty' "${GITHUB_EVENT_PATH}")
            pr_user=$(jq -r '.pull_request.user.login // empty' "${GITHUB_EVENT_PATH}")
            # prefer the head sha for PRs if available
            sha=$(jq -r '.pull_request.head.sha // empty' "${GITHUB_EVENT_PATH}")
          else
            # other events: try to extract a ref
            branch=$(jq -r '.ref // empty' "${GITHUB_EVENT_PATH}" | sed 's#refs/heads/##')
          fi

          # sanitize branch name for filename (replace slashes)
          safe_branch=$(echo "${branch}" | sed 's#[/:]#-#g')
          if [ -z "${safe_branch}" ]; then
            safe_branch="no-branch"
          fi

          # create logs dir
          mkdir -p .github/logs

          # build a JSON line for the log
          log_entry=$(jq -n \
            --arg ts "$timestamp" \
            --arg evt "$event" \
            --arg branch "$branch" \
            --arg actor "$actor" \
            --arg sha "$sha" \
            --arg repo "$repo" \
            --arg pusher_name "$pusher_name" \
            --arg pusher_email "$pusher_email" \
            --arg pr_number "$pr_number" \
            --arg pr_action "$pr_action" \
            --arg pr_user "$pr_user" \
            '{
              timestamp: $ts,
              event: $evt,
              branch: $branch,
              actor: $actor,
              commit_sha: $sha,
              repository: $repo,
              pusher_name: $pusher_name,
              pusher_email: $pusher_email,
              pr_number: $pr_number,
              pr_action: $pr_action,
              pr_user: $pr_user
            }')

          logfile=".github/logs/branch-activity-${safe_branch}.log"

          # append the JSON line (newline-separated JSON lines)
          echo "$log_entry" >> "$logfile"

          echo "Appended to $logfile:"
          tail -n 5 "$logfile" || true

          # expose the logfile path for the next step
          echo "LOGFILE=${logfile}" >> $GITHUB_OUTPUT

      - name: Upload branch activity artifact
        uses: actions/upload-artifact@v4
        with:
          name: branch-activity-${{ github.ref_name || 'manual' }}
          path: ${{ steps.log-activity.outputs.LOGFILE }}
Quick notes & behavior

Triggers: runs on push and pull_request (and can be manually triggered).

Output: a small log file saved under .github/logs/branch-activity-<branch>.log is uploaded as an artifact. Each workflow run produces its own artifact (you can download them from the Actions run page).

Each line in the file is a single JSON object (newline-delimited JSON), so you can concatenate many files and jq them to build a full chronological sequence.

For a PR event the workflow records pr_number, pr_action, and pr_user. For a push it records pusher_name/pusher_email if present in the event payload.

Note: PRs from forks have restricted access to secrets — the run still logs basic event payload fields but cannot access repo secrets. GITHUB_TOKEN usage is minimal here (read-only), so this workflow will run fine from forks but with standard fork limitations