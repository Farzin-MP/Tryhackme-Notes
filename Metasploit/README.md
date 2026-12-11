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
