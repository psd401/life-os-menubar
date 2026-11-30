# Files

- [Credentials, token storage, and degradation](credentials-and-secrets.md) - How Life OS Menubar models the GitHub credential (access token, optional expiry and refresh token), stores it only in one Keychain item, validates it, renews it, and degrades when the token lacks read:project. Also lists what must never be logged or persisted elsewhere.
- [Label contract and the task-repo standard](label-contract.md) - What a GitHub repo must contain to be a Life OS task repo (13 required labels, optional Project v2 date fields), how LabelRules.requiredLabelNames is the single source of truth, how task labels are normalized and repaired, and what the app does when no repo is configured.
- [Nexus design system rules](nexus-design-system.md) - How the App target consumes NexusKit tokens, where the theme is applied, the vendoring and refresh policy for Vendor/NexusKit, the copy rules, the accessibility chrome wrapper, and the documented exceptions to "tokens only".
