-name: Narkbot

# Checks every 15 minutes for failed workflow runs and emails the narc report.
# Put this file in .github/workflows/ in the repo that hosts the bot.
# Secrets to set in that repo (Settings > Secrets and variables > Actions):
#   NARKBOT_TOKEN  token that can read Actions on the watched repos
#   SMTP_USER       sending email address
#   SMTP_PASS       app password for that address
#   MAIL_TO         who gets the email, comma separated for two people

on:
  schedule:
    - cron: "*/15 * * * *"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  narc:
    runs-on: ubuntu-latest
    environment: narkbot
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Restore seen list
        uses: actions/cache@v4
        with:
          path: .narkbot_seen.json
          key: narkbot-seen-${{ github.run_id }}
          restore-keys: narkbot-seen-
      - name: Download seen list artifact
        uses: actions/download-artifact@v4
        continue-on-error: true
        with:
          name: narkbot-seen
          path: .
      - name: Run narkbot
        env:
          GITHUB_TOKEN: ${{ secrets.NARKBOT_TOKEN }}
          WATCH_OWNER: Jtack6769
          SMTP_HOST: smtp.gmail.com
          SMTP_PORT: "587"
          SMTP_USER: ${{ secrets.SMTP_USER }}
          SMTP_PASS: ${{ secrets.SMTP_PASS }}
          MAIL_TO: ${{ secrets.MAIL_TO }}
          REPO_MAIL_TO: ${{ secrets.REPO_MAIL_TO }}
          AUTO_RERUN: "0"
        run: |
          set -o pipefail
          python narkbot.py 2>&1 | tee narkbot.log
      - name: Upload seen list and log artifacts
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: narkbot-seen
          path: |
            .narkbot_seen.json
            narkbot.log
          if-no-files-found: ignore
          retention-days: 30
