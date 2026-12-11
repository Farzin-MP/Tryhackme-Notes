# Metasploit Framework: Jr Pentester Notes (TryHackMe)

## Part 1: Concepts

### Metasploit Framework vs Metasploit Pro

- **Metasploit Pro:** the commercial, paid version with a GUI, built for automating and managing pentest tasks at scale.
- **Metasploit Framework:** the free, open-source, command-line version. This is what you use on Kali/AttackBox, and what these notes cover.

### Vulnerability, Exploit, Payload

These three terms describe the full chain of an attack, and they're easy to confuse.

- **Vulnerability:** a design, coding, or logic flaw in the target system. On its own it does nothing; it's just a weakness that could be abused.
- **Exploit:** the code that takes advantage of a vulnerability to gain unintended access or control. It's the "key" that fits the flaw.
- **Payload:** the code that runs on the target once the exploit succeeds. The exploit gets you a foothold; the payload decides what you do with it (open a shell, add a user, run a command, launch meterpreter, etc.). Without a payload, a successful exploit achieves nothing useful.

> Vulnerability = unlocked window, exploit = the technique to climb through it, payload = what you do once you're inside.

### Module Types

| Module | What it does |
|--------|--------------|
| **Auxiliary** | Supporting modules that aren't exploits: scanners, crawlers, fuzzers, login checkers, etc. |
| **Encoders** | Reshape (encode) an exploit/payload so a signature-based AV database doesn't recognize it. Limited success, since modern AV also does behavioral checks. |
| **Evasion** | Built specifically to dodge AV/EDR detection (more deliberate than encoders). |
| **Exploits** | The actual attack code, organized by target OS/platform (windows, linux, android, etc.). |
| **NOPs** | "No Operation" instructions that do nothing for one CPU cycle (`0x90` on Intel x86). Used as filler to pad payloads to a consistent size. Mainly relevant in buffer overflow / exploit development. |
| **Payloads** | Code that runs on the target after exploitation (see below). |
| **Post** | Post-exploitation modules, used once you already have a session (e.g. dumping credentials, enumerating domain users). |

**Payload subtypes:**

- **Singles (inline):** fully self-contained, no second download needed (e.g. "add user", "launch notepad"). Named with an underscore: `shell_reverse_tcp`.
- **Stagers:** a small piece that establishes the connection channel back to you, then pulls down the rest.
- **Stages:** the larger payload body downloaded by the stager. Named with a slash: `shell/reverse_tcp`.
- **Adapters:** wrap a single payload into a different format/delivery method (e.g. wrapping a payload as a PowerShell command).

### Single vs Staged Payloads: How to Tell Them Apart

Look at the payload name:

- **Underscore** between the shell type and connection type means **single/inline** (e.g. `generic/shell_reverse_tcp`). It's fully self-contained and can be caught with a basic listener like `nc`.
- **Slash** means **staged** (e.g. `windows/x64/shell/reverse_tcp`). It needs a stager first, then downloads the stage. It must be caught with a handler that understands staging (`exploit/multi/handler`), not plain netcat.
- Meterpreter payloads are staged (e.g. `windows/x64/meterpreter/reverse_tcp`).

### Antivirus (AV) and Why It Matters Here

- AV scans files/processes and flags anything matching a known **signature** in its database (signature-based detection).
- This is why default Metasploit payloads are often caught: their signatures are already known.
- **Encoders** try to disguise the payload so it no longer matches a signature, but success is limited because modern AV/EDR also watches behavior.
- **Evasion modules** go further and actively try to bypass AV/EDR mechanisms.

### msfconsole Context

- msfconsole behaves like a normal Linux shell, but it also has a concept of **context**.
- When you `use` a module, the prompt changes (e.g. `msf6 exploit(windows/smb/ms17_010_eternalblue) >`) and any parameters you set apply **only within that module**.
- Switching to a different module resets those values. You're not navigating folders, just changing which module's settings you're editing.
- To make a value persist across every module, use `setg` instead of `set`.

### `show options` Output Differs by Module Type

- An **exploit** typically needs `RHOSTS`, `RPORT`, maybe credentials.
- A **post-exploitation module** typically just needs a `SESSION` ID, because it acts on a connection you already have, not a fresh target.
- Always run `show options` after `use`-ing a module to confirm what's required before running it.

### Sessions

- Once an exploit succeeds, Metasploit creates a **session**: the active communication channel between you and the target. Each session gets an ID number.
- Post-exploitation modules operate against a session, not an IP/port.
- You can background a session (return to msfconsole while keeping the connection alive), list all sessions, and interact with any of them by ID.

### Exploit Ranking

Exploits are rated by reliability, from best to worst:

**Excellent → Great → Good → Normal → Average → Low → Manual**

- This is a reliability/safety indicator, not a guarantee.
- A low-ranked exploit can still work fine; an excellent-ranked one can still fail or even crash the target (e.g. BSOD).
- Rank matters most when the target is fragile or production-like. Prefer higher-ranked exploits if you have a safer option.

### msfconsole Prompts: Know Where You Are

| Prompt | Meaning |
|--------|---------|
| `root@kali:~#` | Regular shell. Ordinary Linux, no Metasploit commands work. |
| `msf6 >` | msfconsole is running, but no module is selected, so context-specific commands (`set RHOSTS`, etc.) won't work. |
| `msf6 exploit(windows/smb/ms17_010_eternalblue) >` | Context prompt. A module is selected; you can set its parameters and run it. |
| `meterpreter >` | A Meterpreter payload connected back; use Meterpreter-specific commands here. |
| `C:\Windows\system32>` | Plain command shell on the target. Everything typed here executes on the target, not your attack box. |

Always check which prompt you're at before typing a command. The same word can mean different things (or fail entirely) depending on context.

### Common Parameters

| Parameter | Meaning |
|-----------|---------|
| `RHOSTS` | Remote Host(s): the target IP. Supports a single IP, CIDR notation (`/24`), a range (`10.10.10.1-10.10.10.50`), or a file of targets (`file:/path/to/list.txt`). |
| `RPORT` | Remote Port: the port the vulnerable service runs on. Often pre-filled with a default (e.g. 80), but verify it matches your target. |
| `PAYLOAD` | Which payload to pair with the exploit. |
| `LHOST` | Local Host: your attacking machine's IP (where the reverse connection comes back to). |
| `LPORT` | Local Port: the port on your machine that listens for the reverse connection. |
| `SESSION` | ID of an existing session, used by post-exploitation modules. |

---

## Part 2: Commands

### `msfconsole`

Launches the Metasploit console, the entry point to everything else in this list.

```
msfconsole
msfconsole -q    # skip the banner
```

### `search`

Searches the module database by name, CVE number, or target system.

```
search <term>
search type:<module_type> platform:<platform> cve:<cve>
```

**Examples:** `search ms17-010`, `search type:auxiliary telnet`, `search apache`

- Returns a numbered list; you can `use` a result by its full path or its number.
- Run `help search` to see every available filter.

### `use`

Selects a module and enters its context so you can configure and run it.

```
use <module_path>
use <number>
```

**Example:** `use exploit/windows/smb/ms17_010_eternalblue` or `use 4`

- Changes your prompt to reflect the selected module.
- Needed before you can set module-specific options or run/exploit.

### `back`

Leaves the current module context and returns to the plain `msf6 >` prompt. Module settings aren't lost; they just become inactive until you `use` that module again.

```
back
```

Use it when switching to a different module (e.g. from an exploit to a scanner).

### `show options`

Lists every parameter the current module accepts, whether it's required, and its current value.

```
show options
```

Use it right after `use`-ing a module. Output differs by module type (exploit vs auxiliary vs post).

### `show <module_type>`

Lists modules of a given type, e.g. compatible payloads for the selected exploit.

```
show payloads
show exploits
show auxiliary
```

- After `use`-ing an exploit, `show payloads` lists only payloads compatible with it.
- From the bare `msf6 >` prompt (no module selected), `show` lists all modules of that type.

### `set`

Sets a parameter's value, but **only within the current module's context**. If you switch modules, the value is lost.

```
set <PARAMETER_NAME> <value>
```

**Examples:** `set RHOSTS 10.10.165.39`, `set LPORT 6666`

- Run with no value to print the current value of that option.
- Run with nothing at all to print every currently-set option.

### `setg`

Same as `set`, but the value becomes **global**. It stays set after you switch modules, until you exit Metasploit or clear it.

```
setg <PARAMETER_NAME> <value>
```

**Example:** `setg RHOSTS 10.10.19.23`

- Useful when testing the same target with several modules in a row (e.g. a scanner, then an exploit).
- **Caveat:** it's easy to forget a global value is still set and accidentally aim a later module at the wrong target. Check with `show options` or plain `setg` (no arguments).

### `unset`

Clears one specific parameter's value in the current module.

```
unset <PARAMETER_NAME>
```

**Example:** `unset RHOSTS`

### `unset all`

Clears every parameter set in the current module's context at once, resetting it to defaults.

```
unset all
```

### `unsetg`

Clears a global value that was set with `setg`.

```
unsetg <PARAMETER_NAME>
```

This is the specific command for clearing a set payload or any other globally-set parameter.

### `info`

Displays full details about a module: author(s), description, available targets, references/CVEs, whether `check` is supported, and more. This is not a help menu; it documents the module itself.

```
info                    # while inside a module's context
info <module_path>      # from anywhere
```

**Examples:** `info exploit/windows/smb/ms17_010_eternalblue`, `info auxiliary/scanner/ssh/ssh_login`

### `help`

Shows usage instructions, either general or for one specific command.

```
help
help <command>
```

**Examples:** `help set`, `help search`

### `check`

For modules that support it, tests whether the target is actually vulnerable **without** running the full exploit. Safer than firing blind, since some exploits can crash or destabilize a target.

```
check
```

- Use it while in a module's context, after setting required options.
- Not every module supports it. The `info` output shows "Check supported: Yes/No".

### `exploit` / `run`

Executes the currently configured module.

```
exploit
run
```

- They're aliases. `run` exists because "exploit" didn't make sense for non-exploit modules like scanners.
- `exploit -z` runs the exploit and immediately backgrounds the resulting session, returning you to the module's context prompt instead of dropping you into the new session.

### `background`

Leaves an active session (e.g. Meterpreter) and returns to the previous msfconsole/module prompt **without killing the session**.

```
background
```

Run it from inside the session, or press `Ctrl+Z` as a shortcut.

### `sessions`

Lists all active sessions, or interacts with one of them.

```
sessions            # list all
sessions -i <id>    # interact with a specific one
```

**Example:** `sessions -i 2` drops you into session 2's Meterpreter (or shell) prompt. Works from the bare `msf6 >` prompt or from inside any module context.

### Plain Linux Commands Inside msfconsole

msfconsole supports most normal shell commands directly, since you haven't actually left your own machine's shell.

- **Works:** `ls`, `ping -c 1 <ip>`, `clear`, `history`, `exit`, `exit -y` (skips the exit confirmation)
- **Does not work:** output redirection. For example, `help > help.txt` fails with "No such command". To save output, redirect at the OS shell level or use Metasploit's own logging features.

---

## Quick Reference: Fill-in Answers

| Task | Command |
|------|---------|
| Set LPORT to 6666 | `set LPORT 6666` |
| Set global RHOSTS to 10.10.19.23 | `setg RHOSTS 10.10.19.23` |
| Clear a set payload | `unsetg PAYLOAD` (or `unset PAYLOAD` if it was set locally, not globally) |
| Proceed with exploitation | `exploit` (or `run`) |
```
msfconsole
