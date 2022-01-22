# Heroku

### The EASY way:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

### The CLI way:

* Install [heroku-cli](https://devcenter.heroku.com/articles/heroku-cli#standalone-installation).

* Clone the [repo](https://github.com/hyPnOtICDo0g/rss-chan).
```
git clone https://github.com/hyPnOtICDo0g/rss-chan.git
```
* Login into your heroku account.
```
heroku login -i
```
* Create a new heroku app. (change *appname* to your preferred name)
```
heroku create appname
```
* Navigate to the repo's folder & connect it to the app.
```
cd rss-chan && heroku git:remote -a appname
```
* Set the Dyno Stack to a Docker Container.
```
heroku stack:set container
```
* Attach the `heroku-postgresql` addon to your app.
```
heroku addons:create heroku-postgresql
```
* Commit your changes & push it to heroku.
```
git add -f config.env; git commit -m "Added Config"; git push heroku master -f
```
* Start/Stop the Worker.
```
heroku ps:scale worker=1 -a appname
```
```
heroku ps:scale worker=0 -a appname
```
# Self-host

Self-hosting the bot is as simple as executing the python script. It can be deployed via docker as well.

* Install python & pip.
```
sudo apt update && sudo apt install python3 python3-pip
```
* Install the necessary packages.
```
cd rss-chan && pip3 install -r requirements.txt
```
* Execute the python script.
```
python3 -m bot
``` 