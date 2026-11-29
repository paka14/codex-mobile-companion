# Changelog

Public versions identify source snapshots. Keep the package version, Git tag
(`v<version>`), and changelog in sync. A preview tag does not imply a packaged
installer, a stable release, or verified desktop compatibility.

## Unreleased

- Show when the mobile connection is retrying and refresh the active chat,
  chat list, and approvals on recovery without resending a draft.
- Offer separate Continue and Send actions after an interruption so continuing
  the task leaves any unsent draft intact.
- Resolve the default configuration beside the launcher on Windows PowerShell
  5.1, including when starting it from another directory.

## 0.1.0-preview.1

- First versioned source preview, based on `cd1247f`. No runtime changes from
  that baseline.
- Includes the Windows launcher and its read-only preflight, mobile conversation
  access, approvals, connection diagnostics, goal controls, and status badges.
- Clean Windows installation and real-phone operation are not yet verified.
