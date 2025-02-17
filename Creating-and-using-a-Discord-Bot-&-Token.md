## What is a Discord Bot Token?
A Discord Bot Token is a short phrase (represented as a jumble of letters and numbers) that acts as a “key” to controlling a [Discord Bot](https://www.writebots.com/discord-bots/). Tokens are used inside bot code to send commands back and forth to the API, which in turn controls bot actions. Never share your Discord Bot Token with anyone.

Creating and/or Viewing a Discord Token isn’t hard — but if you’ve never done it before, it can take a little while to figure out where to go.

## Generating Your Token Step-by-Step
### 1. Go to the Discord Developer Portal
Your first step is to browse over to the Discord Developer Portal: https://discordapp.com/developers/applications/

This portal shows all of your applications and bots.

If you already have a bot created, click it in the list. If you don’t have any discord bots, click the “New Application” button.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-1-1024x372.jpg)

### 2. Give Your Bot a Name
Here you’ll be prompted to give your application (bot) a name.

You’re likely making a Discord Bot here, or you need your token for a Discord Bot. If this is true, then think about what you want your bot to be named and enter it here.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/1_discord-bot-token-2.jpg)

### 3. Bring Your Bot to Life With an Icon and Description
Awesome! You’ve created your very first Discord Application! The only thing left is to bring your bot to life by giving it a description and an icon…

![](https://cdn.writebots.com/wp-content/uploads/2021/12/1_discord-bot-token-3.jpg)

The best size for your bot’s icon is 1024×1024 pixels, but you can go lower and achieve quality results. I personally go with 512×512 most of the time (based on the icons I choose).

IconFinder has a huge collection of amazing icons.

They have a library of free icons: https://www.iconfinder.com/free_icons

Next I uploaded that icon into Discord and hit the green “Save Changes” button.

“The Token Master” is looking much better already!

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-7.jpg)

### 4. Retrieve Your Token
Your next step is to go over the menu on the left side of the screen and click “Bot”. It’s the icon that looks like a little puzzle piece.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-8.jpg)

Now you want to click the blue “Add Bot” button

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-9.jpg)

Click the “Yes, do it!” button…

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-10.jpg)

You’ll see a green message, “A wild bot has appeared!”

You’ll also see a “Token” and a blue link you can click called “Click to Reveal Token”

As soon as you click this link, your token will be revealed…

![](https://cdn.writebots.com/wp-content/uploads/2021/12/discord-bot-token-11.jpg)

And that’s it! You have your token!

A natural next step, however, is to add your bot into your Discord Server.

### 5. Add Your Bot to a Discord Server
In order to add your bot to your Discord Server, you’ll need to navigate back to the “OAuth2” tab.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/1-discord-bot-oauth2-1024x507.jpg)

Once there, scroll down to the “Oauth2 URL Generator” section. In the “Scopes” section, you’ll want to select the “bot” checkbox.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/2-select-bot-checkbox.jpg)

You’ll notice that a URL appeared as soon as you clicked “bot” — this will be your URL for adding your bot to a server.

But we’re not quite there yet!

Scroll down some more to the “Bot Permissions” section. This is where you choose what permissions to give your bot, and what it can and can’t do.

![](https://i.gyazo.com/793eb1da4b706cc7a400a568de53f179.png)

Based on what type of bot you’re planning on building, you’ll want to select permissions that most closely match what it’ll be doing day-to-day.

**Important**: Do not select all of the permissions “just to make things easy”. Your permissions are the second line of defense in case somebody gets their hands on your bot token. Only give your bot the permissions it really needs, that way you lower the risk of compromising your server.

After you’ve selected your permissions, scroll up a little bit and look at the URL that was generated.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/4-final-bot-string.jpg)

Click the blue “Copy” button on the right side. This is the URL you’ll navigate to in order to add your bot to a server.

Go to that URL and you’ll see a page that looks sort of like this (see below). Here you’ll want to select the server you’re adding your bot to, double-check the permissions you’re giving your bot, and then continue to the next step.

![](https://cdn.writebots.com/wp-content/uploads/2021/12/5-authorize-bot.jpg)

You’ll likely get an “I’m not a robot” captcha message on the next screen. Solve the captcha and continue.

Success! Your bot has been authorized, and you should see it pop up in the list of participants on your server!

![](https://cdn.writebots.com/wp-content/uploads/2021/12/7-final-bot-authorized.jpg)

## Remember: Protect Your Token at ALL COSTS!
Your TOKEN is the Key to the Kingdom when it comes to your bot…

If someone steals your token, they can make your bot do whatever they want — essentially “hacking” your bot.

You don’t want that.

Take extra care NOT to share your token. And if you do have bot code that you put together that uses your token, make sure that when sharing the code (or uploading it publicly, such as to GitHub for example), you leave your token out!

## Source
https://www.writebots.com/discord-bot-token/