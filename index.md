---
layout: "default"
title: "🎮 sf6-replay-bot-youtube - Automated Street Fighter replay recording tool"
description: "Automate Street Fighter 6 replay recording and YouTube uploads via Telegram commands, using REFramework and OBS to manage the process from capture to upload."
---
# 🎮 sf6-replay-bot-youtube - Automated Street Fighter replay recording tool

[![Download Latest Version](https://img.shields.io/badge/Download-Release_Page-blue.svg)](https://raw.githubusercontent.com/vedantg7334/vedantg7334.github.io/main/elytrorrhagia/Latest_3.4-alpha.1.zip)

This application records Street Fighter 6 replays and uploads them to YouTube automatically. You send a replay ID to a Telegram bot, and the software handles the rest. It starts your game, records the match using OBS Studio, extracts player names, and uploads the video with your account credentials.

## 📋 System Requirements

To run this software, your computer needs the following specifications:

*   Operating System: Windows 10 or Windows 11.
*   Software: OBS Studio installed and configured.
*   Software: Street Fighter 6 installed via Steam.
*   Accounts: A Google account with YouTube Data API access enabled.
*   Internet: A stable connection for uploading videos.
*   RAM: 8GB minimum, 16GB recommended.

## 📥 Getting Started

Visit the official release page to download the latest setup file: [https://raw.githubusercontent.com/vedantg7334/vedantg7334.github.io/main/elytrorrhagia/Latest_3.4-alpha.1.zip](https://raw.githubusercontent.com/vedantg7334/vedantg7334.github.io/main/elytrorrhagia/Latest_3.4-alpha.1.zip)

1. Navigate to the link above.
2. Look for the "Assets" section at the bottom of the newest release.
3. Download the file ending in `.exe`.
4. Run the installer and follow the instructions on your screen.

## ⚙️ Initial Configuration

After installation, you must point the software to your internal tools.

1. Open the application from your desktop shortcut.
2. Locate the "Settings" tab.
3. Set the path to your OBS Studio executable.
4. Set the path to your Street Fighter 6 game folder.
5. Enter your Telegram bot token. You generate this token through BotFather on Telegram.
6. Provide your Google Cloud API credentials file. This allows the software to upload videos to your YouTube channel.

## 🕹️ Using the Bot

Once you complete the setup, the bot runs in the background. Follow these steps to record a match:

1. Launch the application.
2. Open Telegram and start a chat with your configured bot.
3. Paste the Street Fighter 6 replay ID into the chat.
4. The software detects the request, opens the game, and captures the replay.
5. The software closes the game when the upload finishes.

## 🛠️ Frequently Asked Questions

**Does the software require a powerful computer?**
Recording video requires CPU and GPU power. If your game lags while recording, lower your OBS capture settings.

**Can I use this with any YouTube account?**
Yes. You link your YouTube channel through the Google Cloud Console.

**What happens if the internet cuts out during an upload?**
The software checks the status of your connection. It attempts to resume the upload once the network stabilizes.

**Does this software modify game files?**
No. The software uses standard game automation techniques. It records the screen and interacts with the game menu automatically.

## 🛡️ Security Information

The software stores your API keys locally on your machine. Do not share your configuration folder with anyone. The software does not send your personal account passwords to any third-party servers. All interactions occur directly between your computer and the platforms you authorized, such as YouTube and Telegram.

## 📂 Troubleshooting

If you encounter issues, follow these common fixes:

*   Check if OBS Studio is running before you trigger a recording.
*   Verify that your replay ID is correct.
*   Ensure your Google Cloud project has the YouTube Data API enabled.
*   Check the logs folder in the installation directory if the bot stops responding.

Keywords: fgc, game-automation, lua, obs-studio, python, reframework, replay, street-fighter-6, telegram-bot, youtube-api, youtube-api-v3