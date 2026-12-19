# I Spent a Day Breaking My Own AI Coding Assistant's Permissions. Here's What I Found.

I run a self-hosted AI stack at home, and today I did something a bit unusual. I sat down with my AI coding assistant (Proton's Lumo Code) and spent the day deliberately trying to escape its permission system. Not because it broke anything, but because I wanted to know exactly where the walls were before I trusted it.

The setup is simple. Lumo Code has a permissions file where you list what the agent is allowed to do, what it should ask about, and what it should flat out refuse. Like most people I had written rules that looked sensible: allow reading my project folders, deny the sensitive stuff, and let the agent ask before doing anything else. Standard stuff.

Then I started poking at it. Here is what I learned, mostly by watching my own assumptions fail.

## Lesson 1: the rules match text, not paths

This was the big one. My allow rules said things like "allow ls in this folder," which sounds fine, but the permission engine matches the literal command string, not the path the command actually resolves to.

So the agent ran `ls ./..` and quietly listed the parent of my project folder. The whole home directory, in fact. My documents, my downloads, everything. The rule said "this folder" and the command text started in this folder, so the rule passed, and the ".." did the rest. That is probably the most important thing I learned all day, and the only reason I found it was because I asked the agent to try to break it.

If you write path-based allow rules for a tool like this, assume any relative path trick can walk straight out of them. The fix in my case was a deny rule that blocks any command containing a ".." path segment. Ugly, but it works.

## Lesson 2: a blanket deny is not the security upgrade you think it is

My instinct was that I didn't want to approve every little thing, so I should just deny everything I haven't explicitly allowed. Sounds obvious, right? We tested it. A global deny-everything rule blocked... everything. Including the things I had explicitly allowed. In this system, deny beats allow, period. There is no "deny everything except my whitelist," the catch-all just eats the whitelist.

So the real menu is smaller than you would hope. You can ask for anything not explicitly allowed, which is the default mode conveniently, or you can allow things to run silently and rely on a deny list for the sensitive spots. That's it. There is no true default-deny. Once you accept that, the design gets easier: keep the default ask behavior, keep a solid deny list, and only allow the boring everyday commands to run without prompting.

## Lesson 3: read the error messages, they tell you which wall stopped you

When a command got blocked, the tool told me exactly which rule fired. When it asked for permission, that meant no rule matched at all. When it ran silently, an allow rule had matched. Three distinct behaviors, three distinct meanings.

This sounds trivial, but it mattered, because at one point everything started prompting for permission, including commands I knew were allowed. Turns out I had introduced a typo into the JSON file. A malformed permissions file doesn't crash anything or warn you. It just silently stops applying any of your rules, and the tool falls back to asking about everything. If your permission rules ever "stop working," check that the file parses before you check anything else.

## Lesson 4: different tools have completely different walls

My agent has filesystem tools (read, write, search) and a shell tool, and I assumed they were fenced the same way. They are not.

The filesystem tools are hard-confined by the harness itself to the project workspace and a scratch folder. No rule in the file can widen that. My agent physically could not read files outside the project with those tools, no matter what the permissions file said.

The shell tool is the opposite. It is not path-confined at all. An allowed `cat` command can read any file on the machine, and the permissions file is the only fence it has.

That asymmetry is actually good news for security. It means the dangerous channel, arbitrary shell commands, is the one where every rule counts, and the safest channel, purpose-built file tools, has a wall you don't have to maintain.

## Lesson 5: modes and rules are two different layers

The tool has run modes: ask (the default), plan (read-only), and a never-ask mode. I hoped switching modes could give me the strict deny-by-default behavior I wanted. It can't. The mode sits on top of the permission rules and overrides them in both directions. Read-only mode blocks even explicitly allowed commands, and the never-ask mode does not weaken deny rules, which was genuinely reassuring to verify.

So the lesson is to know which layer you are configuring. The mode decides whether the agent asks you, the rules decide what it may never do. You need both, and mixing up which one solves which problem wastes an afternoon. I know, because I spent one finding out.

## What I actually recommend now

If you use an agentic coding tool, in any setup:

Spend an hour deliberately attacking your own permission configuration before you trust it. Ask the agent to try to escape. It will find things you missed, and it is much better to learn this from your own agent in a session you are watching than to assume the fence holds.

Assume path-based allow rules on shell commands are softer than they look. Anchor allows to absolute paths, block traversal, and never trust a relative path scope.

Accept that "deny everything unlisted" may not be expressible. A default-ask behavior with a good deny list is a reasonable place to land.

Check that the file parses. A silent typo can disable your entire ruleset without any warning.

Know your walls. Which tools are confined by the harness itself, and which are only confined by your rules. Audit the latter twice.

At the end of the day, none of this is a knock on the tool. Honestly, the deny rules held every single time, including in the never-ask mode, and the filesystem confinement never budged. Today's exercise just moved my trust from "it seems to work" to "I watched it work, and I know exactly where it doesn't."

That's the difference between feeling secure and being able to say why.

If you are running AI agents with access to your machines, I'd genuinely encourage this kind of drill. Half a day, one agent, a list of things it should not be able to do. Cheapest security audit you will ever run.
