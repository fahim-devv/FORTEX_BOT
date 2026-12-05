FORTEX ULTIMATE V3.1 — RENDER + GITHUB
=====================================

INSTALL / UPDATE
1. Extract this ZIP. Upload the CONTENTS of fortex-v3/ into the ROOT of your GitHub repository.
2. Keep your existing data/commands.json, data/settings.json, data/activity.json and data/warnings.json. Do not overwrite them if you want to preserve existing data.
3. Render > Web Service > Environment: configure the variables listed in .env.example. Do not upload a real .env file or secrets to GitHub.
4. Build Command: npm install
5. Start Command: npm start
6. Push to GitHub and use Render Manual Deploy if auto-deploy is off.

REQUIRED RENDER ENVIRONMENT VARIABLES
- DISCORD_TOKEN: your bot token
- CLIENT_ID: Discord Application ID
- DASHBOARD_PASSWORD: a long unique dashboard password

OPTIONAL
- GEMINI_API_KEY: Google AI Studio API key for Gemini chat
- GEMINI_MODEL: defaults to gemini-2.5-flash
- PORT: provided automatically by Render; defaults to 3000 locally

DISCORD DEVELOPER PORTAL
- Enable Server Members Intent and Message Content Intent.
- Invite with scopes: bot and applications.commands.
- Grant only the permissions the bot needs: View Channels, Send Messages, Read Message History, Manage Messages, Manage Channels, Ban Members, Kick Members, Moderate Members, and Manage Roles if you later add role automation.
- Put the bot's highest role above the members it must moderate. Discord role hierarchy still applies even when a user has a moderation permission.

COMMANDS
Prefix defaults to &.
General: &help, &ping, &ask <question>, &cmd <name>
Moderation: &ban @member [reason], &unban <user-id> [reason], &kick @member [reason], &timeout @member [minutes] [reason], &untimeout @member, &mute @member [minutes] [reason], &unmute @member, &warn @member <reason>, &warnings @member, &purge <1-100>, &lock, &unlock, &slowmode <0-21600>
Tickets: &ticket, &close, &claim, &add @member, &remove @member
Slash versions are registered globally at startup. Discord may take a little time to display newly registered global commands.

IMPORTANT BEHAVIOUR
- mute is implemented using Discord's native timeout feature; no separate mute role is created.
- Ticket support role configured in the dashboard can use ticket staff actions.
- Moderation checks actor permissions and role hierarchy. The bot also needs its own Discord permissions and a sufficiently high role. Server owners cannot be moderated.
- AutoMod features are controlled from the dashboard. Test with a private test channel before enabling broadly.
- Gemini AI requires a valid API key and may have usage limits or charges depending on the provider/account.
- The dashboard is protected by DASHBOARD_PASSWORD. Use the HTTPS Render URL and never share your password or bot token.
- Local JSON storage is suitable for small deployments, but Render ephemeral storage may not survive restarts/redeploys. For durable data, attach a Render persistent disk or migrate to a database and back up the data/ directory.

TROUBLESHOOTING
- Slash commands missing: confirm CLIENT_ID matches the bot application and the bot was invited with applications.commands; inspect Render logs for registration errors.
- Ban/timeout fails: check bot permissions and role order; the target must be below both the acting moderator (except owner) and the bot.
- Message commands fail: enable Message Content Intent and ensure the bot can read the channel.
- Welcome messages fail: enable Server Members Intent and set the correct welcome channel ID.
