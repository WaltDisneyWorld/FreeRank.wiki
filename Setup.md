Welcome to the FreeRank wiki!
👋 Welcome! These instructions include setup + hosting for FreeRank.



🌵 Create a glitch.com account.
First step is to create an account at https://glitch.com. To do this, head to https://glitch.com/signin and select a sign in option.

➕ Create the FreeRank project.
Once you've signed in to Glitch, head to the home page at https://glitch.com and select "New Project" at the top right. Then select hello-express.

What to click

Click on the randomly generated project name at the top left.

What to click

Click the "Make This Project Private" option in the dropdown menu, so there is a check mark in the box.

What to click

This is an important step, so make sure it looks like this:

Example

And not this:

Example

Now, delete every file you can on the left, like this:

What to do

Every time you click Delete, you will be asked if you want to delete the file. Select "OK" here for each one:

What to click

Now, head to the bottom left of the screen and select "Tools".

What to click

Select "Terminal".

What to click

Then select "Full Page Terminal".

What to click

Now, you are ready to install qbot onto your Glitch project. There is only 1 version of qbot you can install right now, which is the latest version.

To install the latest version, run this in the Glitch console: git clone https://github.com/WaltDisneyWorld/FreeRank.git

What to type

Next, run this command in the Glitch console: mv ./qbot/* ./

What to type

Congratulations! You have officially installed FreeRank onto your Glitch project. Type refresh into the Glitch console to sync your changes with the editor. Then continue with the following instructions to set it up.

🚀 Launch the installer.
To do this, type this in the Glitch console: node installer.js

Example

You will then be asked a few questions to configure FreeRank. Follow the instructions below for each question and use the arrow and enter keys to navigate the installer.

🧭 1. What are you using this tool to do?
Select "Setup FreeRank for the first time."

🔑 2. What is the Discord bot token?
To find this, head to https://discordapp.com/developers and login with Discord (if prompted to). Then click New Application at the top right.

What to click

Pick an application name. This can be anything, like "(group name) Ranking Bot".

Example

Click "Create" after you picked the name.

What to click

Now you are on your application's setting page. Click Bot on the side.

What to click

At the top right, click Add Bot.

What to click

Then click Yes, do it.

What to click

You now have a bot account! Now make sure you disable Public Bot so only you can add the bot to a server.

Example

The next step you have to do is copy the token. To do this, click Copy under Click to Reveal Token.

Please note that by sharing this with qbot, you are giving the qbot code full access to the bot account you just created. Never share your token with anyone! It gives them full access to your bot account.

What to click

🏷️ 3. What is the Discord bot prefix?
What do you want to be the prefix for your commands? It can be anything.

🍪 4. What is the Roblox bot cookie?
To find this, you need to create a bot account at https://roblox.com and give it a rank that can manage roles in your group. Then, right click anywhere and click Inspect Element or Inspect. At the top of the code that popped u you will see some tabs like Elements and Console. For this, you will need to go to Application. If you don't see it, click the >> and then Application. Then, on the left side of the Inspect Element popup, click the arrow by Cookies. Then, select https://web.roblox.com - you will then see some information. Next, copy the value of .ROBLOSECURITY.

Please note that by sharing this with FreeRank, you are giving the qbot code full access to the bot account you just created. Next, do not log out of Roblox. Simply close the tab. Once you start FreeRank, you will be automatically logged out of the bot account. Never share your cookie with anyone! It gives them full access to your bot account.

🍭 5. What is the Roblox group ID?
To find this, go to your group page and copy the small string of numbers in the link.

🔢 6. What is the Roblox maximum rank number?
What do you want the maximum rank number that FreeRank can rank to, to be? It can't be above the Roblox bot's rank number.

📜 7. What is the Discord log channel ID?
If you don't want a log channel, type "false". Otherwise, follow the following instructions to set a log channel.
To do this you will need to first enable Developer Mode if it isn't already by first going into User Settings.

How to do that

Then go to Appearance on the left sidebar.

What to click

Next, enable "Developer Mode" at the bottom.

What to click

Next, exit out of settings right click on the channel you'd like FreeRank to log ranking actions in and click Copy ID.

What to click

📣 8. What is the Discord shout channel ID?
Follow the same instructions as the previous step "What is the Discord log channel ID?", but instead of right clicking the ranking log channel, right click the channel you'd like FreeRank to log shout messages in.

🚪 Invite your bot.
Inviting the bot is easy. Just head back to the application page on https://discordapp.com/developers and click OAuth2 on the side.

What to click

Then, if you scroll down you will see Scopes and a ton of check boxes. Check the "bot" box so there is a check mark in the box.

What to click

Then scroll down to "Bot Permissions" and select the permissions you would like the bot to have. Note that if you don't give the bot the "Administrator" permission, you will need to make sure the bot has access to the channel that it has to respond to commands in.

Example

Next, you can look at the bottom of scopes and head to the link it shows to invite the bot.

Example

Once you head to that link, you will be prompted to choose what Discord server you would like to add your bot to.

What to click

Click "Continue" once you choose the server:

What to click

Confirm the permissions you are giving the bot and click "Authorize" to add the bot to your server.

What to click

The bot is now in your server!

🌅 Launch the bot
The bot should have automatically started through Glitch, but it will go offline soon if you don't do the next step.

🛏️ Setting up UptimeRobot
To set up UptimeRobot, head to https://uptimerobot.com/ and create an account or sign in. Then head to the dashboard. Select "Add New Monitor" at the top left and set "Monitor Type" to "HTTP(s)". You can set the "Friendly Name" to anything, although to be more organized, we recommend setting it to your bot's name.

Set the "URL (or IP)" to this: https://PROJECT_NAME.glitch.me and replace PROJECT_NAME with your Glitch project's name.

On the right, under "Select Alert Contacts To Notify", you can choose a way for UptimeRobot to notify you if the bot goes offline. Then, click "Create Monitor".

🎉 Congratulations! FreeRank has been setup!
Congratulations! You just set up an instance of FreeRank for yourself. Now, go test it out! If you encounter any issues, please do not hesitate to join our support server and ask for support. We will be happy to help you resolve the issue.
Support Server: https://discord.gg/PChTV6r

🎮 Optional: Change your bot's activity.
You can change your bot's activity by editing the bot-status.json file. First replace the false to true on the second line to enable the activity feature under the activity option. Then you can replace the PLAYING on the third line under the activitytype option to either PLAYING, STREAMING, LISTENING, or WATCHING. Then change the Roblox on the fourth line under the activitytext option to the activity text (playing ...). Finally, (only if you set activitytype to STREAMING) change the https://twitch.tv/roblox on the fifth line under the activityurl option to the URL of the Twitch stream.

📚 Thanks for reading!

Discord: https://discord.gg/PChTV6r
If you need any help, there are a ton of helpful people on my Discord that can help you out.

