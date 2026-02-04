# Deril - ClawdBot Setup

## What is Moltbot?
Moltbot is a bot automation tool that helps run workflows and connect services like Telegram so you can trigger actions from chat.

## Purchase Server
VPS server setup
- Used Contabo
![contigure your Cloud VPS 10](Attachments/FA87F061-51DC-48A3-A57C-0DEECEEA5124.png)
- EU region (~150ms latency)
- 150 GB SSD
- Ubuntu image
- 1 IPv4 address

- User: `***`
- Password: `***`

![Pasted Graphic 1.png](Attachments/F6310505-CB36-407E-BC52-CA8877E6F96E.png)
- Contabo customer ID: `***`
- Contabo console password: `***`

Server provisioned in 15 mins
![COCONTADO](Attachments/289FC97B-263D-4C51-8E23-C0EFFC421B75.png)

## Login Server
First SSH login
![First SSH login screenshot](Attachments/980A8378-9508-4106-9C4F-C686F4CC9AEF.png)

## Server Moltbot Install
- Update system (first time)
  - `apt update && apt upgrade -y`
- Install Node
  - `curl -fsSL https://deb.nodesource.com/setup_22.x | bash -`
  - `apt install -y nodejs`
- Install Moltbot
  - `npm install -g moltbot@latest`
- It needed Node 24+
  - Re-ran:
    - `curl -fsSL https://deb.nodesource.com/setup_24.x | bash -`
    - `apt install -y nodejs`
  - Check with `node -v`
- Update npm
  - `npm install -g npm@11.8.0`
- Reinstall
  - `npm uninstall -g moltbot`
  - `npm install -g moltbot@latest`
- Still `moltbot` was not found; fix:
  - https://www.reddit.com/r/LocalLLM/comments/1qogzzq/moltbot_command_not_found_during_install_fixed_by/

## Server Moltbot for Telegram
- Used `@BotFather` to create a new bot and get the API token
  - Bot token: `***`
- Telegram user ID: `***`
- Setup done, tunneled into local
  - `ssh -N -L 18789:127.0.0.1:18789 ***@***`
  - `http://localhost:18789/?token=***`
- Approve Telegram pairing with ClawdBot
  - ![please don't hesitate](Attachments/CC0EBF41-6BE4-4CFB-A59A-A567BC250AC8.png)

Works now
![tomorrow at 9 to email X-](Attachments/11CFE0CE-6EF9-4A4C-970C-549FA58D975A.png)

## Install a Skill from ClawdHub
Use ClawdHub to install a skill directly into your bot environment.

- Open chat with your bot and share the ClawdHub skill URL.
- Ask the bot to install the skill from ClawdHub.
- Confirm the install output shows the installed skill name and location.
- You can then use the skill in your follow-up prompts.

![Install a skill from ClawdHub](Attachments/install-skill-from-clawhub.png)
