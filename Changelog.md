# Changelog

Here are the list of changes that addresses a few issues with some new features of my own.

* Heroku support.

* Migrated from SQLite -> PostgreSQL to add support for `heroku-postgresql` add-on, and to prevent `feeds.db` from being deleted on every redeploy & dyno restart since heroku uses a [ephemeral filesystem](https://devcenter.heroku.com/articles/dynos#ephemeral-filesystem).

* Implemented better feed parsing logic which solves [this](https://github.com/BoKKeR/RSS-to-Telegram-Bot#known-issues) issue.

* Implemented a better way to handle env variables.

* Added a filter to prevent unauthorized access to the bot. Only the Bot Owner can now use the commands.

* Added two new commands, `/unsuball` & `/get`.

* Added verbose logging to handle errors.

* Added a new env key `INIT_FEEDS` to prevent feed spam on redeploy.

* The bot now sets the commands automatically.

* Better text (message) formatting on telegram.

