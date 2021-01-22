# Operating systems
As of writing this, Sakura is confirmed to work on the following operating systems:
* Ubuntu 20.04 x64

# Setting up
* Install Node.js (v14 or newer is required)
* Install PostgreSQL
* Clone the repository using `git clone https://github.com/Chiitoi/Sakura.git`
* Create a file with the name `.env` (right in the project folder) with the following variables:
    * `LOG_CHANNEL_ID=` with the channel ID to log server join and leaves 
    * `MAX_PORTALS=` with the max number of servers you'd like to have on your bot (~50)
    * `OWNER_ID=` with your user ID
    * `TOKEN=` with your bot token
* Edit the `username`, `password`, and `database` property values in `ormconfig.example.json` file and save it as **ormconfig.json**
* Run `npm install` to install all dependencies
* Run `npm run build` to build the project
* Run the bot either using `npm run start` or with [PM2](https://pm2.keymetrics.io/)
    * If using PM2, run `pm2 start dist/bot.js --node-args="-r dotenv/config" --name="Sakura"` to save the process
    * **NOTE:** Restart the bot once a week (to reset the priority counter)
* Invite Sakura to your server once the bot is up and running

That's it.

# To update
* Run `git pull`
* Run `npm run build`
* Run `npm run start` or `pm2 restart ...` (if using PM2)