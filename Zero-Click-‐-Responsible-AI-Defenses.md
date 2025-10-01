Zero Trust for Zero Clicks

Bang — you just got hacked. 
You didn't click. You didn't tap. You didn't download. Yet an attacker silently compromised a device, an inbox, or an AI agent.  
Welcome to the world of **zero-click attacks** — and now, with AI agents in play, the surface is growing.



What this repo is

-> A concise primer on zero-click attacks and why they matter today.  
-> Real-world examples (historical + recent).  
-> How AI agents amplify risk.  
-> Practical defenses: Zero Trust + Responsible AI controls.  
-> Suggested repo contents: prompt-injection examples, an input/output “AI firewall” PoC, and policy templates.


What is a zero-click attack?

-> A zero-click attack is any exploit that compromises a target **without requiring the user to take action**.  
-> These attacks typically exploit bugs in software (OS components, messaging stacks, device services) to achieve remote code execution or data exfiltration.  
-> User training does not prevent them** — the vulnerability is in the platform itself, not in human behavior.

Key Reference: [Stagefright (Android MMS exploit, 2015)](https://en.wikipedia.org/wiki/Stagefright_(bug)) showed how a single MMS could trigger remote code execution on ~950M devices.

---

Recent and High-Profile Examples

-> Stagefright (2015)  
Android MMS exploit; media-processing bug allowed remote code execution.  
Example defense: Timely OS patching and MMS auto-download hardening.  
[Wikipedia](https://en.wikipedia.org/wiki/Stagefright_(bug))

-> Pegasus / FORCEDENTRY (2021)
NSO spyware delivered via iMessage zero-click vectors.  
Example defense: Apple’s BlastDoor sandbox** isolated iMessage parsing to reduce exploit success.  
[Citizen Lab](https://citizenlab.ca/2021/09/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/)

-> BLASTPASS (2023)  
Citizen Lab tracked new iPhone zero-click exploits against activists.  
Example defense:Rapid emergency patches (iOS 16.6.1).  
[Citizen Lab](https://citizenlab.ca)

-> Synology NAS Zero-Click (2024)
Flaw in Synology Photos enabled remote compromise without user interaction.  
Example defense:* Vendor-issued patch and isolating NAS behind VPNs.  
 [WIRED](https://www.wired.com)

-> EchoLeak (2025) 
Zero-click AI vulnerability in Microsoft 365 Copilot: hidden content triggered data exfiltration.  
Example defense:* AI “firewall” inspecting inbound/outbound prompts.  
 [Aim Security](https://aim.security)

-> WhatsApp iOS/Mac Campaign (2025)
Targeted spyware exploiting linked-device sync in WhatsApp.  
Example defense:* Vendor patches + device compromise notifications.  
 [TechRadar](https://www.techradar.com)

---

 How AI Agents Make This Worse

-> AI agents ingest, summarize, and act on content.  
-> If they process **untrusted inputs with high privileges, hidden instructions can silently:  
   -> Leak sensitive data  
   -> Trigger unauthorized actions  
   -> Move laterally across systems  

Example scenario (indirect prompt injection):  
-> Attacker sends an email with hidden instructions.  
-> The agent summarizes it for the user.  
-> Sensitive context is leaked in the output.  

 Research like EchoLeak (2025)*shows how this works in practice.

---

 Practical Defenses — Zero Trust for AI and Zero-Click

1. Limit agent capability and autonomy  
-> Principle of least privilege: agents only get access to the minimal data and APIs needed.  
-> Example: disable auto-sending emails; require human approval.

2. Sandbox and isolate agents 
-> Constrained environments, separate from production.  
-> Example: containerized copilots with no direct DB access.

3. Non-human identity & access controls  
-> Agents = first-class identities (RBAC, scoped tokens, session expiry).  
-> Example: issue OAuth tokens to AI agents with 1-hour validity.

4. AI input/output inspection (AI firewall)
-> Block “ignore previous instructions” payloads, hidden HTML, obfuscation.  
-> Example: regex scanning outbound responses for PII before release.

5. Patch & vulnerability management  
-> Zero-clicks thrive on unpatched devices.  
-> Example: deploy MDM policies to force OS updates within 24 hours.

6. Policy, governance & monitoring
-> Clear escalation paths and AI incident playbooks.  
-> Example: SOC playbook for suspected prompt-injection compromise.

7. Red-team adversarial testing
-> Simulate attacks (prompt injection, obfuscation, malicious file payloads).  
-> Example: quarterly “AI red team” drills.

---

Quick Checklist

-> Disable/limit auto-summarization in inboxes + collaboration tools.  
-> Run agents with minimum permissions.  
-> Deploy input/output inspection (AI firewall).  
-> Patch endpoints and messaging stacks quickly.  
-> Treat agents as identities (RBAC, auditing).  

---

Suggested Repo Structure

