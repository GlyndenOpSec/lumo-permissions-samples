# Lumo Code Permissions: Findings and Recommended Configuration

A permissions file governs what Proton's Lumo Code agent may execute, what it must request, and what it is refused. This write-up records the results of testing a configuration against deliberate attempts to defeat it, and the rules that held.

**Rules match command text, not resolved paths.** A path-scoped allow rule matches the literal string, so `ls ./..` satisfies a rule written for the project folder and lists the parent. Allows should be anchored to absolute paths, with a deny rule for any command containing a ".." segment.

**Deny takes priority over allow.** A blanket deny blocks explicitly allowed commands as well, so a default-deny configuration cannot be expressed. The workable arrangement is the default ask mode, a maintained deny list, and silent execution limited to routine commands.

**A malformed file fails silent.** Invalid JSON disables the entire ruleset without warning and reverts the tool to prompting for everything. Validate after every edit.

**Tool confinement differs by channel.** Filesystem tools are confined to the project workspace by the harness, irrespective of the rules file. The shell is not, and the rules file is its only boundary.

**Modes and rules are independent.** Run modes override the rules in both directions; read-only mode blocks allowed commands, and never-ask mode does not weaken denies.

The sample configurations for Linux and Windows are in this repository. Validate them and test against a live installation before relying on them.
