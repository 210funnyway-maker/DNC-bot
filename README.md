# DNC Discord Bot
Node.js 22+, discord.js v14. Starter project for one Discord server.

1. Create an application at https://discord.com/developers/applications named DNC. On Bot, enable Server Members Intent. Copy the token privately; never share it or commit it.
2. In Installation or OAuth2 URL Generator, select bot and applications.commands. Grant View Channels, Send Messages, Embed Links, Read Message History, Manage Channels, Manage Roles, Manage Messages, Kick Members, Ban Members, Moderate Members. Do not grant Administrator. Invite to your server. Move the bot role above ordinary member roles it manages.
3. Enable Discord Developer Mode, right-click your server and copy Server ID.
4. Locally: copy .env.example to .env, fill DISCORD_TOKEN and GUILD_ID, run npm install then npm start.
5. Cloud: upload project files (not .env or node_modules) to a private GitHub repository. On Railway (https://railway.com), create a project from that repository. Set DISCORD_TOKEN and GUILD_ID in Variables. Set DATA_DIR=/app/data and mount a persistent volume at /app/data. Start command npm start. Check deployment logs. Hosting may cost money; review billing with a parent/guardian if needed. A persistent volume is essential for settings and giveaways across restarts. Use one replica only.
6. Create welcome and logs text channels, a tickets category, ordinary member/verified roles and a support role. Run /setup with the relevant options. Run /ticket and /verify in their intended public channels. Use /setup fivem with the code from your cfx.re/join link.
7. Test in a private test server before using in production. Restrict logs to staff. Message deletion logs include metadata only, not content. Warnings are saved locally; no warning-history command yet. Giveaway entry is free and winners are chosen randomly. FiveM status depends on the public Cfx.re endpoint, which may change or fail. No external account or live Discord testing was performed.
