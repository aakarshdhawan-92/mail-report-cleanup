# Changelog

## 1.0.0.3 – 14 Dec 2026

First public release.

- Finds a report email by sender (`SenderAddress`) and subject text (`SubjectContains`) in all folders, ignoring Deleted Items and Junk Email.
- Keeps the newest copy and every copy newer than `HoursToKeep` (default `168` = 7 days).
- Skips members of an Entra ID exclusion group, and mailboxes outside the Exchange management scope.
- Three delete modes: `DryRun`, `SoftDelete`, `HardDelete`.
- One log row per mailbox in the SharePoint list `CleanupRunLog`.
- One run summary email per completed run, plus alerts for a failed run or an invalid `DeleteMode`.
- All rule values are environment variables.
