# Kevin

Kevin is a Discord bot and website that plan your meals around the food you already have, starting with whatever expires first.

We built Kevin in a weekend at the Pivot Hack hackathon in September 2026. We're students living away from home, and we wanted an easier way to manage food and waste less of it.

[Watch the demo](https://www.youtube.com/watch?v=HKOaAGz1Ivk) · [Devpost](https://devpost.com/software/kevin-pivothacks-ai-bot)

![Today's lunch and dinner on the website, with the dinner recipe open](docs/screenshots/week.png)

| Grocery list | Fridge | Preferences |
|:---:|:---:|:---:|
| ![Grocery list with package sizes and prices](docs/screenshots/grocery.png) | ![Fridge items sorted by expiry date](docs/screenshots/fridge.png) | ![Preferences for budget, time, currency and diet](docs/screenshots/preferences.png) |

<sub>The screenshots use made-up sample data.</sub>

## What it does

- **Reads receipts.** Post a photo of a grocery receipt in Discord and Kevin adds the food to your fridge, with an estimated expiry date for each item.
- **Plans the week.** Kevin plans lunches and dinners from your fridge, recent groceries and cravings. It uses soon-to-expire food early and turns dinners into leftovers.
- **Fits how you cook.** You set your diet, budget per serving, cooking experience, time limit and currency.
- **Writes the grocery list.** The list is the plan minus what's in your fridge, priced by the package you'd actually buy. Ticking an item puts it in the fridge.
- **Swaps a meal.** If you run out of something, `/meal-swap` makes a new meal from what's left.
- **Helps while you cook.** Join a voice channel, run `/cook` and say "Kevin, the sauce is too salty". Kevin posts a tip in the chat.
- **Reminds you to defrost.** Kevin checks every evening for frozen meat or fish you need the next day.

You can also type normally in the meal channel, like "bought 2 lbs chicken, expires Friday" or "what's in the fridge?".

## How it works

```
Discord  <->  bot (discord.js)  ----\
                                     >--  backend (Express)  -->  Google Gemini
Browser  <->  website (Next.js) ----/            |
                                              SQLite
```

Only the backend touches the database and Gemini. The bot and the website both call its API, so a receipt scanned in Discord shows up on the website by itself.

| Folder in `meal-planner/` | What it's for |
|---|---|
| `backend/routes/` | The API: fridge, groceries, cravings, plans, preferences, receipts and voice |
| `backend/services/aiService.js` | Every Gemini prompt and call |
| `backend/services/planService.js` | Weekly plans, the grocery list and keeping the fridge in sync |
| `bot/commands.js`, `bot/index.js` | Slash commands, normal messages and receipt photos |
| `bot/voice.js` | Listens in the voice channel and records each sentence |
| `bot/notifications.js` | Defrost reminders and the weekly plan |
| `frontend/` | The website |

## What we learned

- **Keep outside services in one place.** We switched from Claude to Gemini partway through because our API key was for Gemini. The AI calls sat behind one layer, so that was the part we had to swap.
- **Small limits force simpler designs.** We kept running into Gemini's daily free quota.
- **Live voice was the hardest part.** Kevin has to receive Discord audio, decode it, transcribe it and only answer when someone says its name.
- **Do the features in order.** We had too many ideas for one weekend, so we got each one working before starting the next.

## Running it

You need [Node.js 22.12 or newer](https://nodejs.org/), a [Gemini API key](https://aistudio.google.com/apikey) and a Discord server you can add a bot to.

```bash
git clone https://github.com/wangjmryan/KevinAI.git
cd KevinAI/meal-planner
```

Run each part in its own terminal, starting from `meal-planner/`.

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env      # add your GEMINI_API_KEY
npm start                 # http://localhost:4000
```

To check it, open <http://localhost:4000/api/health>. It should say `{"ok":true}`.

### 2. Website

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev               # http://localhost:3000
```

### 3. Discord bot

1. In the [Discord Developer Portal](https://discord.com/developers/applications), create an application.
2. Under **Bot**, reset the token and copy it. Turn on **Message Content Intent**.
3. Under **OAuth2 > URL Generator**, pick the scopes `bot` and `applications.commands`, then the permissions View Channels, Send Messages, Read Message History, Embed Links and Connect. Open the link to add the bot to your server.
4. In Discord, turn on Developer Mode, then right-click your meal channel and copy its ID.

```bash
cd bot
npm install
cp .env.example .env      # fill in the values below
npm run deploy-commands   # run again whenever the commands change
npm start
```

| Variable | Value |
|---|---|
| `DISCORD_TOKEN` | The bot token from step 2 |
| `DISCORD_CLIENT_ID` | The application ID, under **General Information** |
| `DISCORD_GUILD_ID` | Your server's ID, so new commands show up right away. Delete this line to register them everywhere |
| `MEAL_CHANNEL_ID` | The channel ID from step 4 |

The other settings, like reminder times, have defaults in `.env.example`. You can also add `COOK_WAKE_WORD` to call Kevin something else.

## Commands

| | |
|---|---|
| **Plan** | `/plan-generate` `/plan-today` `/meal-swap` `/craving` |
| **Fridge** | `/receipt` `/fridge-add` `/fridge-remove` `/fridge-list` |
| **Groceries** | `/grocery-list` `/grocery-add` `/grocery-bought` |
| **Cooking** | `/cook` `/stop-cooking` |
| **Settings** | `/preferences` `/preferences-show` `/help` |

## Known limits

- There's one shared fridge and no login. Anyone who can reach the backend can change it, so keep it on your own machine or network.
- Prices and expiry dates are Gemini's estimates. Check the food before you eat it.
- The automatic Saturday plan covers the week that's ending, not the next one.
- Asking for your plan or grocery list in a normal message doesn't show it yet. Use `/plan-today` or `/grocery-list`.
- Every sentence in the voice channel goes to Gemini to check for Kevin's name, which uses up quota.

## What's next

A meal calendar and favourites, live grocery prices, more than one household, faster voice replies and a hosted database.

## Team

Ryan Wang, Julia Chen, Andrew Huangjin and Sammy.

Julia wrote most of the code here. Receipt scanning started as [Ryan's Python bot](https://github.com/wangjmryan/KevinAI/blob/2a54a76/fridge-bot/ryanstuff.py), which became part of the main bot. This is Ryan's fork of the [team repo](https://github.com/aren-gg/pivot-hacks).
