# Just a heads-up
Sakura was designed and intended to be run on a VPS. You are more than welcome to try and selfhost Sakura on free platforms such as Glitch and Repl.it; however, I have not tried it myself and do not plan to. As I don't know how things work on those platforms, I am unable to provide support for them. 

# Operating systems
Sakura works with the following operating systems:

- Ubuntu 20.04 (64-bit)

# Requirements
- Node.js (v14 or higher is required)
- PostgreSQL

# Installing Node

First, we'll retrieve the installation script for Node v14 with the following:
```shell-session
$ cd ~
$ curl -sL https://deb.nodesource.com/setup_14.x -o nodesource_setup.sh
```

Now that we have the script, we can install Node with:
```shell-session
$ sudo bash nodesource_setup.sh
$ sudo apt install nodejs
```

Once installed, you can verify that you've installed Node with:
```shell-session
$ node -v
```

```shell-session
(Output)
v14.15.4
```

Reference: [How To Install Node.js on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04#option-2-%E2%80%94-installing-nodejs-with-apt-using-a-nodesource-ppa)

# Installing PostgreSQL

Install the PostgreSQL package with:
```shell-session
$ sudo apt install postgresql postgresql-contrib
```

PostgreSQL works with "roles", or user accounts for the database. Due to the previous command, both a `postgres` role and a `postgres` user account (for your Linux server) have been created. If you'd like to use the "postgres" role for the datbase, you are more than welcome to do so; however, let's make a **new** role (for the purpose of this guide).

**NOTE:** `sakura` and `petals` will be used as the role and password in this example, you may use whatever you like.

Switch to the `postgres` account with:
```shell-session
$ sudo -i -u postgres
```

To create a new role, run:
```shell-session
$ createuser --interactive
```

```shell-session
(Output)
Enter name of role to add: sakura
Shall the new role be a superuser? (y/n) y
```

Let's add a password for our role. We can do that with:
```shell-session
$ psql
```

```shell-session
postgres=# ALTER USER sakura WITH PASSWORD 'petals';
postgres=# \q
```

Now, logout back to your user account in the root folder using:
```shell-session
$ logout
$ cd ~
```

Reference: [How To Install PostgreSQL on Ubuntu 20.04 [Quickstart]](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart)

# Setting up Sakura
## 1. Repository

Clone the repository using:
```shell-session
$ git clone https://github.com/Chiitoi/Sakura.git
```
## 2. The ".env" file
Let's navigate into our cloned repository with:
```shell-session
$ cd Sakura (or whatever you called the folder)
```

Now, we'll need to create a file with a few enviroment variables. Create a `.env` file with:
```shell-session
$ nano .env
```

At this point, you'll see a blank editor. Enter the following:
```shell-session
INTERVAL=111
LOG_CHANNEL_ID=222
MAX_PORTALS=333
OWNER_ID=444
STATUS=555
TOKEN=666
```
Replace:
- `111` with a positive integer (that is a multiple of 100). **NOTE: LOWER=FASTER; however, too low of an integer will result in rate limits easily. 1000 is a good number to go for.**
- `222` with the channel ID that you want to log portal joins, portal leaves, and rate limit events with.
- `333` with number of portals you'd like to have with your instance of Sakura **(Please keep it below 50 to minimize issues. You may go higher, but 50 is a safe number.)**
- `444` with your user ID (you are the owner)
- `555` with either `online`, `dnd`, `idle`, or `invisible`
- `666` with your bot token

Once done, type (CTRL + X on Windows or COMMAND + X on Mac) to exit. Type `y` to save, keep the file name as `.env`, and press enter.

## 3. The "ormconfig.json" file
Upon cloning the repository from earlier, you should notice a `ormconfig.example.json` file. Sakura uses this file to connect to the database. We'll need it to edit it here.

To edit, run
```shell-session
$ nano ormconfig.example.json
```

It will look like:
```json
{
    "name": "default",
    "type": "postgres",
    "host": "localhost",
    "port": 5432,
    "username": "unknown",
    "password": "unknown",
    "database": "unknown",
    "entities": [
        "dist/entities/*.*"
    ],
    "logging": true,
    "synchronize": false
}
```

Edit the `"unknown"` value for the `"username"` and `"password"` properties with the role name and password from earlier. Replace the `"database"` property value with a database name of your choosing, I'll use "sakura" here **(lowercase names are easier to work with)**.

After editing, you should have 

```json
{
    "name": "default",
    "type": "postgres",
    "host": "localhost",
    "port": 5432,
    "username": "sakura",
    "password": "petals",
    "database": "sakura",
    "entities": [
        "dist/entities/*.*"
    ],
    "logging": true,
    "synchronize": false
}
```

Once done, type (CTRL + X on Windows or COMMAND + X on Mac) to exit. Type `y` to save, use `ormconfig.json` for the file name, and press enter.

## 4. Final steps
Install all dependencies with:
```shell-session
$ npm install
```

Install [PM2](https://pm2.keymetrics.io/) (used to keep the bot running forever) with:
```shell-session
$ npm install pm2 -g
```

Compile code with:
```shell-session
$ npm run build
```

Start the bot with:
```shell-session
$ pm2 start dist/bot.js --node-args="-r dotenv/config" --name="Sakura"
```
**NOTE:** You may use whatever name you want instead of "Sakura", it's just a name to label the process.

# Final notes
- To update Sakura, run the following:
```shell-session
$ git pull
$ npm run build
$ pm2 restart Sakura (or whatever you called the process)
```
- Restart the bot once a week (to reset the priority counter). 

**CONTEXT:** The priority counter is how Sakura determines the order of its invite checks. It starts off at 1000 and goes down by 1 every time an invite check is queued. A weekly restart ensures that the priority counter doesn't go into negative integers.