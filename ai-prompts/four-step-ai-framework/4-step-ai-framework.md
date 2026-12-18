# The 4-Step Framework for Using AI as a Network Engineer

Go from AI handing you commands to AI checking your network for you. Each step builds on the one before it, so do them in order.

| Step | Do this | Now you have |
|---|---|---|
| 1 | Use your company's AI, and check its policy | A tool you're allowed to use, and what you can put in it |
| 2 | Give it your real configs | A second set of eyes on your configs |
| 3 | Collect your whole network's state | AI that sees what's happening, not just what's configured |
| 4 | Ask it anything about your network | An assistant that checks your network while you make the decisions |

## Step 1: Use your company's AI, and check its policy

Use the business plan your company pays for, not your free personal account. Business plans usually come with data protections, meaning your data isn't used to train the public models. Then read the AI policy for two things:

- [ ] Which AI tools am I allowed to use?
- [ ] What kind of data can I put in them? Are device configs included?

No policy? Ask your manager before you paste anything.

## Step 2: Give it your real configs

1. Export the running configs from one site, or grab the backups your monitoring tool already keeps. One device is fine to start. A whole site is better, because AI can also catch problems between devices, like a VLAN missing on a trunk.
2. Take out anything in plain text or type 7, such as SNMP communities and old passwords and keys. Anyone can reverse type 7. The free [redaction script](https://github.com/GTalksTech/netops-toolkit/tree/main/scripts/netmiko/ai-network-documentation) does this for Cisco IOS configs: `python 02-redactor.py your-config.cfg`. Read the result before you share it.
3. Attach the configs and paste this. Fill in the brackets:

```
You're a senior network engineer reviewing configs before a change window.

Context: these are the running configs for [my edge router / every device at one site],
running [vendor and OS version, e.g. Cisco IOS-XE 17.9]. The site is [e.g. a branch
office with about 50 users, two switches and a firewall to the internet].

Tell me:
1. What's misconfigured, including problems between devices
   (like a VLAN missing on one side of a trunk)
2. Any security concerns
3. Anything else that sticks out to you

Rules: quote the config lines behind each finding. If you're not sure, say so.
Don't invent settings or commands that my OS version doesn't have.

Format: a table, worst first, with severity, device, finding and the config lines.
Put any fix commands in a code block I can copy.
```

In a chat window this context matters, because the AI knows nothing about your network yet. Once it can see your network (step 3), a plain question is enough.

Then log in and check each finding on the device yourself. Sometimes it's right and sometimes it's wrong, and checking is how you learn when to trust it.

## Step 3: Collect your whole network's state

A config shows what should happen. State shows what is happening: which neighbors are up, which routes were learned and which port each host is plugged into.

First, go back to your AI policy:

- [ ] Does it cover an AI agent logging into devices, or only a chat window? If it doesn't say, ask your manager.

The free [NetOps Skills](https://github.com/GTalksTech/netops-skills) plugin collects this for you in Claude Code, using a read-only account:

```
/plugin marketplace add GTalksTech/netops-skills
/plugin install network-ops@netops-skills
```

Try it in a lab first. Then ask: `Take a snapshot of my network.`

## Step 4: Ask it anything about your network

Ask in plain language, like you'd ask another engineer on your team. Start with questions you already know the answer to:

- Where is 10.30.0.80 plugged in?
- What changed since the last snapshot?
- Are all my OSPF neighbors up?
- Which firewall rule would block this server from reaching the internet?

Start read-only. Letting AI make changes comes later, once you've built that trust. You still make every decision and approve every change.

## Where to go next

- Watch the next step: [How to Use Claude Code as a Network Engineer](https://youtu.be/njerxFIa974)
- More prompts: [The Network Engineer's AI Prompt Pack](https://github.com/GTalksTech/netops-toolkit/tree/main/ai-prompts/prompt-engineering-network-engineers)
- Everything else: [gtalkstech.com](https://gtalkstech.com)

Made by Garrett Masters, G Talks Tech.
