This guide is for Ubuntu/Debian Linux distributions & WSL. Deploying the bot on other distributions may vary.

**Skip this page if you're using the heroku deploy button.**

## Environment variables

>Rename the given sample config.
```
mv config_sample.env config.env
```
>Use your preferred text editor & fill up the env variables in `config.env`.

* **BOT_TOKEN**: The Telegram bot token that you get from [@BotFather](https://t.me/BotFather).  
* **OWNER_ID**: The Telegram User ID of the Bot Owner. Can be obtained from [@MissRose_bot](https://t.me/MissRose_bot) by using the `/info` command.
* **CHAT_ID**: The chat ID where you want your feeds to be dumped. The ID which you get from [@MissRose_bot](https://t.me/MissRose_bot) in a group by using `/id` command. (If you want the feeds in DM, fill this with the same value as OWNER_ID)
* **DELAY**: The delay between each feed request. Feed delay is set to 600s (10 mins) by default. Fill this in **seconds** only.
* **DATABASE_URL**: Check the [Database](https://github.com/hyPnOtICDo0g/rss-chan/wiki/Configuration#database) section for more info.
* **INIT_FEEDS**: Fill this as `True` to prevent feed spam on redeploy.  
* **CUSTOM_MESSAGES**: To display a custom message at the top of every new feed.

<details>
    <summary><code>INIT_FEEDS</code>, Explained.</summary>
<br><p>
Basically, the database is used to store the latest feed. When the bot is redeployed & there are <b>multiple</b> new feeds, the bot spams your telegram chat with all the new feeds.
<br>
To prevent this, setting <code>INIT_FEEDS</code> as <code>True</code> re-writes the database with the current latest feed.
    </p>
</details>

## Database

**Skip this if you're deploying to heroku using CLI.**

Change the given variables below (`YOUR_USER`, etc.) to your preferred values.

* Install PostgreSQL.
```
sudo apt-get update && sudo apt install postgresql
```
* Start the `postgresql` service.
```
sudo service postgresql start
```
* Switch over to the postgres user.
```
sudo -iu postgres
```
* Create a new Database user & enter a password when prompted.
```
createuser -P -s -e YOUR_USER
```
* Create a new Database table.
```
createdb -O YOUR_USER YOUR_DB_NAME
```
* Test the database connection.  

>`HOST`: 0.0.0.0  
`PORT`: 5432  
```
psql YOUR_DB_NAME -h HOST -p PORT YOUR_USER
```
This should allow you to connect to your database via terminal. Finally, your database URI will be:

```
postgres://YOUR_USER:password@HOST:PORT/YOUR_DB_NAME
```


To secure your Database, read the [debian](https://wiki.debian.org/PostgreSql) wiki.
