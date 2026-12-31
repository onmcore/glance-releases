# Privacy Policy

_Last updated: 2027-01-01_

[English](PRIVACY.md) | [한글](PRIVACY.ko.md) | [日本語](PRIVACY.ja.md) | [Deutsch](PRIVACY.de.md)

Glance is a Windows desktop application, designed to collect as little as possible.

## What Glance sends automatically

- **Update checks.** To offer updates, Glance asks `glance-api.onmcore.com` whether a
  newer version exists, sending only the **current version, operating system, and CPU
  architecture**. This is required to serve the correct update and is not used to
  identify you.
- **Git version check.** Opening Settings asks GitHub's public API for the latest Git
  version, so Glance can tell you if yours is outdated. No personal data is sent.
- **Profile pictures.** To show pictures next to commit authors, Glance asks
  [Gravatar](https://gravatar.com) using a **hash of the author's email address**. If you
  have connected a GitHub or GitLab account and Gravatar has no picture, Glance asks
  that service instead (GitLab by the author's email address).
- **Automatic fetch.** Glance fetches from the Git remotes you configured, every three
  minutes by default. You can change the interval or turn it off in Settings.
- **Connected accounts.** After you connect GitHub or GitLab, Glance regularly asks that
  service for your pull requests and notifications.
- **Pictures in documents.** When you open a pull request or a Markdown file that contains
  pictures from the web, Glance downloads them from the address given there.

As with any network request, these services can see your IP address.

## What you can choose to send

- **Crash reports (Stable and Preview channels only).** Glance never sends a crash
  report automatically — there is no background telemetry and no setting that turns
  one on. If Glance crashes, or if the app window hits an unexpected error, it always
  shows a popup asking whether to send a diagnostic report to our error-tracking
  provider, [Sentry](https://sentry.io) (hosted in the United States), **before**
  anything is sent. A report can include: the error message and stack trace, your OS
  and app version, a pseudonymous device identifier, and — because Glance is a
  developer tool — **file paths and Git branch names that were open at the time**.
  Your Windows username is removed before sending; other paths and names are not.
  Declining sends nothing; the next crash asks again independently.
- **Bug reports.** If you use the in-app "Report a Bug" feature (Help menu, or the
  "Report" button on some error messages), Glance sends what you typed, plus — only if
  you leave the checkboxes on — a recent log excerpt and a screenshot of the app
  window. You always see a preview of exactly what will be sent **before** you submit.
  This goes through our Cloudflare Worker to a **private** GitHub repository that only
  the developer can read; it is not published automatically.
- **AI features.** AI review and AI tasks run the Claude Code or Codex command-line tool
  that you installed and signed in to. The diff, the repository files the AI reads, and
  your instructions are sent through that tool to **Anthropic or OpenAI** under your own
  account with them. When reviewing a pull request, the tool also receives the token of
  your connected GitHub or GitLab account so that it can read the pull request. AI tasks
  run only when you start them. AI review runs when you start it, or automatically for the
  repositories where you turned automatic review on.
- **Issue trackers.** If you connect Jira, Glance reads the issues you link to a task.

## What stays on your device

- Settings, window state, and the list of repositories you open are stored **locally
  only** and are never transmitted.
- Glance does **not** require an account and does not collect general usage analytics.

## Your repositories

Glance reads and writes your local Git repositories on your machine. Glance
never sends their contents to us. Contents leave your machine only when you push or use
Git LFS, post to a pull request, or use the AI features described above, or if you include
them in a bug report. Crash reports may include file *paths* and branch *names*, but not
file contents. Network access to Git remotes
(fetch / push / clone) goes **directly to the remotes you configure**, exactly as Git
itself would — Glance adds no intermediary.

## Third parties

- **Sentry, Inc.** (United States) — processes crash reports as described above.
- **Cloudflare** — proxies bug-report submissions and update checks.
- **GitHub** — hosts the private repository bug reports are filed to, and its public
  API is queried for the latest Git version.
- **Gravatar** — provides profile pictures.
- **Anthropic, OpenAI, GitHub, GitLab, Atlassian** — only if you use the AI features or
  connect an account, under your own agreement with them.

## Changes

If this policy changes, the updated version will be published in this repository.

## Contact

Questions: glance@onmcore.com
