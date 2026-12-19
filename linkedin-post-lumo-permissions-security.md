# What We Learned Attacking Our Own AI Agent's Permission Rules

Proton's Lumo Code is an agentic coding assistant that ships with a permissions file. You list what the agent may do, what it should ask about, and what it should refuse outright. We spent a day deliberately trying to defeat our own configuration, on the theory that a permission system you have not attacked is a permission system you cannot vouch for. The short version is that the model is sounder than it looks, but several of the intuitive ways to tighten it do not work the way people expect. That is worth knowing before you write your own rules and assume they hold.

## The rules match text, not paths

An allow rule looks at the literal command string, not the path the command resolves to. A rule that reads "allow ls in this folder" matched `ls ./..` without complaint, and the agent listed the parent directory, which is to say the entire home directory. Any relative path trick can walk out of a path-scoped allow rule. Anchor allows to absolute paths, and add a deny rule for any command containing a ".." segment.

## Deny beats allow, and there is no default-deny

A blanket "deny everything not explicitly allowed" rule blocks everything, including the things that were explicitly allowed. The catch-all eats the whitelist. Deny has priority over allow, without exception, so the realistic configuration is the default ask behavior plus a carefully maintained deny list, with silent execution reserved for the boring everyday commands. Default-deny is not one of the available options.

## A malformed file disables the whole ruleset, silently

A typo in the JSON file does not produce an error or a warning. The rules simply stop applying, and the tool falls back to prompting for everything, which is how the mistake usually gets noticed. If permission rules appear to stop working, check that the file parses before checking anything else. The three behaviors of a permission system are also easy to distinguish once you know to look: a block names the rule that fired, a prompt means no rule matched at all, and silent execution means an allow rule matched.

## Different tools have different walls

The filesystem tools are confined by the harness itself to the project workspace and a scratch folder. No entry in the permissions file can widen that. The shell tool is not path-confined at all: an allowed `cat` can read any file on the machine, and the permissions file is the only fence it has. This is the right way around, because it means the most dangerous channel is the one where every rule counts, and the safest channel has a wall that does not depend on the file being correct.

## Modes and rules are separate layers

The run modes sit on top of the permission rules and override them in both directions. Read-only mode blocks commands that are explicitly allowed. The never-ask mode does not weaken deny rules. The mode decides whether the agent asks, the rules decide what it may never do, and configuring one while expecting the behavior of the other is a waste of an afternoon.

## Why this matters

None of this is an indictment of the tool. The deny rules held every time, including in the never-ask mode, and the filesystem confinement never moved. What the exercise changed is the basis for trusting it, from "it seems to work" to a known boundary with known holes.

Every agentic coding tool now on the market asks its users to write rules governing what an autonomous process may do to their machines. The defaults are reasonable and the configuration language is honest about what it can express, but none of that survives an hour of deliberate misuse unless someone has done the attacking first. The exercise costs half a day: one agent, one list of things it should not be able to do. For anyone running an AI agent with access to a real machine, that is the cheapest security audit available.

The sample configurations we ended up with, for Linux and Windows, are in the repository alongside this write-up. Test them against your own setup before trusting them. That is the whole point.
