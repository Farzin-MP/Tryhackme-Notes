Metasploit Notes :
Metasploit is the most widely used exploitation framework. Metasploit is a powerful tool that can support all phases of a penetration testing engagement, from information gathering to post-exploitation :

Framework vs Pro: Framework is the free, open-source, command-line version. Pro is the paid GUI version.
msfconsole is the main interface that ill work in 


Vulnerability = the flaw. 
Exploit = code that uses it. 
Payload = code that runs on the target.

Module types:
auxiliary, encoders, evasion, exploits, nops, payloads, post.

Payloads:
_ between shell and reverse = single (inline). / = staged.
Staged = small stager sets up the connection, then downloads the stage.
Encoders ≠ evasion. Encoders only try to dodge signature-based AV. Evasion modules actually target AV.
show payloads lists payloads compatible with the selected exploit.
