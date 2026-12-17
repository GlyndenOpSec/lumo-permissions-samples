Lumo Code Permissions Samples

Hardening samples for the Lumo Code agent harness, distilled from a full-day security drill: we attacked our own permissions.json to map exactly where the walls hold and where they don't.

Contents

* sample-permissions-linux.json   - starter permissions for the average Linux user
* sample-permissions-windows.json - starter permissions for the average Windows user
* linkedin-post-lumo-permissions-security.md - write-up of what we learned

The lessons encoded here

* Deny beats allow, always. There is no "deny everything unlisted" - a catch-all deny eats your allowlist. Default-ask mode plus a good deny list is the realistic target.
* Rules match literal command text, not resolved paths: relative scopes are escapable (block ".."), bare folders need explicit denies, and flags break anchored allows.
* Pinned full script paths admit arguments without admitting other scripts.
* Filesystem tools are harness-confined to the project workspace; the shell is not. The deny list is the shell's only fence.
* Malformed JSON silently disables the entire ruleset. Validate after every edit.

Usage

Copy the sample for your OS to ~/.lumo/permissions.json (Linux) or %USERPROFILE%.lumo\permissions.json (Windows), edit the YOURUSER placeholders, validate the JSON, and restart Lumo Code.

No warranty. Test against your own setup before trusting it - that is the whole point of the exercise.
