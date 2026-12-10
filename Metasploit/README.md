Metasploit Framework — Jr Pentester Notes (TryHackMe)





PART 1: CONCEPTS
1. Metasploit Framework vs Metasploit Pro

Metasploit comes in two versions. Metasploit Pro is the commercial, paid version with a graphical interface (GUI), built for automating and managing pentest tasks at scale. Metasploit Framework is the free, open-source, command-line version — this is what you actually use on Kali/AttackBox, and what these notes cover.

2. Vulnerability, Exploit, Payload

These three terms describe the full chain of an attack, and it's easy to confuse them:

Vulnerability — a design, coding, or logic flaw in the target system. On its own it does nothing; it's just a weakness that could be abused.
Exploit — the actual code that takes advantage of a vulnerability to gain some kind of unintended access or control. The exploit is the "key" that fits the flaw.
Payload — the code that runs on the target system once the exploit succeeds. The exploit gets you a foothold; the payload decides what you actually do with it (open a shell, add a user, run a command, launch meterpreter, etc.). Without a payload, a successful exploit achieves nothing useful.

Think of it as: vulnerability = unlocked window, exploit = the technique to climb through it, payload = what you do once you're inside.

3. Module Types

Metasploit organizes everything into modules by purpose:

Auxiliary — supporting modules that aren't exploits themselves: scanners, crawlers, fuzzers, login checkers, etc.
Encoders — reshape (encode) an exploit/payload so a signature-based antivirus database doesn't recognize it. Limited success, since modern AV also does behavioral checks.
Evasion — modules built specifically to dodge antivirus/EDR detection (more deliberate than encoders).
Exploits — the actual attack code, organized by target OS/platform (windows, linux, android, etc.).
NOPs (No Operation) — instructions that do nothing for one CPU cycle (0x90 on Intel x86). Used as filler/buffer to pad payloads to a consistent size. Mainly relevant in buffer overflow / exploit development work.
Payloads — the code that runs on the target after exploitation. Subdivided into:
Singles (inline) — fully self-contained, no second download needed (e.g. "add user", "launch notepad"). Named with an underscore: shell_reverse_tcp.
Stagers — small piece that establishes the connection channel back to you, then pulls down the rest.
Stages — the larger payload body downloaded by the stager. Named with a slash: shell/reverse_tcp.
Adapters — wrap a single payload into a different format/delivery method (e.g. wrapping a payload as a PowerShell command).
Post — post-exploitation modules, used after you already have a session (e.g. dumping credentials, enumerating domain users).
4. Single vs Staged Payloads — how to tell them apart

Look at the payload name:

Underscore between the shell type and connection type → single/inline (e.g. generic/shell_reverse_tcp). Fully self-contained; can be caught with a basic listener like nc.
Slash → staged (e.g. windows/x64/shell/reverse_tcp). Needs a stager first, then downloads the stage. Must be caught with a handler that understands staging (exploit/multi/handler), not plain netcat.
Meterpreter payloads are staged (e.g. windows/x64/meterpreter/reverse_tcp).
5. Antivirus (AV) and why it matters here

AV software scans files/processes and flags anything matching a known "signature" in its database — this is signature-based detection. This is why default Metasploit payloads are often caught: their signatures are already known. Encoders try to disguise the payload so it no longer matches a signature, but this has limited success because modern AV/EDR also watches behavior, not just file signatures. Evasion modules go further and actively try to bypass AV/EDR mechanisms.

6. msfconsole Context

msfconsole behaves like a normal Linux shell, but it also has a concept of context. When you use a module, the prompt changes (e.g. msf6 exploit(windows/smb/ms17_010_eternalblue) >) and any parameters you set apply only within that module. Switching to a different module resets those values — you are not navigating folders, you're just changing which module's settings you're editing. To make a value persist across every module, you need setg instead of set (see Commands).

7. show options output differs by module type

What you need to set depends entirely on what kind of module you're in:

An exploit typically needs RHOSTS, RPORT, maybe credentials.
A post-exploitation module typically just needs a SESSION ID (because it acts on a connection you already have, not a fresh target). Always run show options after use-ing a module to confirm what's required before running it.
8. Sessions

Once an exploit succeeds, Metasploit creates a session — the active communication channel between you and the target. Each session gets an ID number. Post-exploitation modules operate against a session, not against an IP/port. You can background a session (return to msfconsole while keeping the connection alive), list all sessions, and interact with any of them by ID.

9. Exploit Ranking

Exploits are rated by reliability, from best to worst: Excellent → Great → Good → Normal → Average → Low → Manual. This is a reliability/safety indicator, not a guarantee. A low-ranked exploit can still work fine; an excellent-ranked one can still fail or even crash/destabilize the target (e.g. BSOD). Rank matters a lot when the target is fragile or production-like — prefer higher-ranked exploits if you have a safer option. (I don't have your rank-table image, so double check the exact wording/definitions in it against this list.)

10. msfconsole prompts — know where you are

There are five distinct prompts you'll see, and each allows different commands:

Regular shell prompt (root@kali:~#) — ordinary Linux, no Metasploit commands work.
msfconsole prompt (msf6 >) — Metasploit is running, but no module is selected yet, so context-specific commands (set RHOSTS, etc.) won't work.
Context prompt (msf6 exploit(windows/smb/ms17_010_eternalblue) >) — a module is selected; you can set its parameters and run it.
Meterpreter prompt (meterpreter >) — a Meterpreter payload successfully connected back; you use Meterpreter-specific commands here.
Target shell prompt (C:\Windows\system32>) — you have a plain command shell on the target itself; everything typed here executes on the target machine, not your attack box.

Always check which prompt you're at before typing a command — the same word can mean different things (or fail entirely) depending on context.

11. Common parameters you'll set constantly
RHOSTS — Remote Host(s): the target IP. Supports a single IP, CIDR notation (/24), a range (10.10.10.1-10.10.10.50), or a file of targets (file:/path/to/list.txt).
RPORT — Remote Port: the port the vulnerable service is running on. Often pre-filled with a common default (e.g. 80), but verify it matches your actual target.
PAYLOAD — which payload to pair with the exploit.
LHOST — Local Host: your own attacking machine's IP (where the reverse connection comes back to).
LPORT — Local Port: the port on your machine that listens for the reverse connection.
SESSION — the ID of an existing session, used by post-exploitation modules.






PART 2: COMMANDS

Each command below includes what it does, syntax, an example, and notes on when/why you'd use it.

msfconsole

Launches the Metasploit console, the main interface for everything else in this list.

Syntax: msfconsole (add -q to skip the banner for a quieter start)
Use it as the entry point to any Metasploit session.
search

Searches Metasploit's module database for anything matching your term — by name, CVE number, or target system.

Syntax: search <term> or with filters: search type:<module_type> platform:<platform> cve:<year> <term>
Example: search ms17-010, search type:auxiliary telnet, search apache
Returns a numbered list; you can use a result either by its full path or by its number.
Run help search to see every available filter.
use

Selects a module and enters its context, so you can configure and run it.

Syntax: use <module path> or use <number from search results>
Example: use exploit/windows/smb/ms17_010_eternalblue or use 4
Changes your prompt to reflect the selected module. Needed before you can set module-specific options or run/exploit.
back

Leaves the current module context and returns to the plain msf6 > prompt, without losing the module settings you had (they just become inactive until you use that module again).

Syntax: back
Use this when you want to switch to a different module (e.g. go from an exploit to a scanner).
show options

Lists every parameter the current module accepts, whether it's required, and its current value (if set).

Syntax: show options
Use this immediately after use-ing a module to see exactly what you need to configure before running it. Output differs depending on module type (exploit vs auxiliary vs post).
show <module_type>

Lists modules of a given type, e.g. compatible payloads for the currently selected exploit.

Syntax: show payloads, show exploits, show auxiliary, etc.
Example: after use-ing an exploit, show payloads lists only the payloads compatible with it.
From the bare msf6 > prompt (no module selected), show <type> lists all modules of that type.
set

Sets a parameter's value, but only within the current module's context. If you switch modules, this value is lost.

Syntax: set <PARAMETER_NAME> <VALUE>
Example: set RHOSTS 10.10.165.39, set LPORT 6666
Run with no value to print the current value of that option; run with nothing at all to print every currently-set option.
setg

Same as set, but the value becomes global — it stays set even after you switch to a different module, and persists until you exit Metasploit or clear it.

Syntax: setg <PARAMETER_NAME> <VALUE>
Example: setg RHOSTS 10.10.19.23
Useful when you're going to test the same target with several different modules in a row (e.g. a scanner, then an exploit) and don't want to re-type RHOSTS every time.
Caveat: it's easy to forget a global value is still set and accidentally aim a later module at the wrong target — check with show options or plain setg (no arguments) to see what's globally set.
unset

Clears one specific parameter's value in the current module.

Syntax: unset <PARAMETER_NAME>
Example: unset RHOSTS
unset all

Clears every parameter currently set in the current module's context at once.

Syntax: unset all
Use this to reset a module to its defaults instead of unsetting each option one by one.
unsetg

Clears a global value that was set with setg.

Syntax: unsetg <PARAMETER_NAME>
This is the specific command for clearing a set payload or any other globally-set parameter.
info

Displays full details about a module: author(s), description, available targets, references/CVEs, whether check is supported, and more. This is not a help menu — it documents the module itself.

Syntax: info (while inside a module's context) or info <module path> (from anywhere)
Example: info exploit/windows/smb/ms17_010_eternalblue, info auxiliary/scanner/ssh/ssh_login
help

Shows usage instructions, either generally or for one specific command.

Syntax: help or help <command>
Example: help set, help search
check

For modules that support it, tests whether the target is actually vulnerable, without running the full exploit. Safer than firing the exploit blind, since some exploits can crash or destabilize a target.

Syntax: check (while in a module's context, after setting required options)
Not every module supports this — the info output shows "Check supported: Yes/No".
exploit / run

Executes the currently configured module.

Syntax: exploit or run (they're aliases — run exists because "exploit" didn't make sense for non-exploit modules like scanners)
exploit -z: runs the exploit and immediately backgrounds the resulting session, returning you to the module's context prompt instead of dropping you into the new session.
background

Leaves an active session (e.g. a Meterpreter session) and returns to the previous msfconsole/module prompt, without killing the session.

Syntax: background (from inside the session) — or press Ctrl+Z as a shortcut.
sessions

Lists all currently active sessions, or interacts with one of them.

Syntax: sessions (list all), sessions -i <session_id> (interact with a specific one)
Example: sessions -i 2 drops you into session 2's Meterpreter (or shell) prompt.
Works from the bare msf6 > prompt or from inside any module context.
Plain Linux commands inside msfconsole

msfconsole supports most normal shell commands directly, since you haven't actually left your own machine's shell — you're just running them through msfconsole.

Works: ls, ping -c 1 <ip>, clear, history, exit, exit -y (skips the exit confirmation prompt)
Does not work: output redirection, e.g. help > help.txt fails with "No such command". If you need to save output, redirect at the OS shell level instead, or use Metasploit's own logging features.
Quick Reference — Recent Section's Fill-in Answers
Set LPORT to 6666 → set LPORT 6666
Set global RHOSTS to 10.10.19.23 → setg RHOSTS 10.10.19.23
Clear a set payload → unsetg PAYLOAD (or unset PAYLOAD if it was set locally, not globally)
Command to proceed with exploitation → exploit (or run)
