Guide to go from zero to fully running

## Homebrew

Install homebrew by following the instructions [here](https://docs.brew.sh/Installation)

## Git

3 ways to install git. Here they are (in order of preference):

1. Homebrew `$ brew install git`
2. Mac/Xcode Command Line Tools `$ xcode-select --install`
3. Manually from the [git site](https://git-scm.com/downloads)

Then you gotta set up some stuff so that Git & GitHub know who you are:
1. [Setting up Git](https://help.github.com/en/articles/set-up-git#setting-up-git)
2. [Set up SSH and connect it to GitHub](https://help.github.com/en/articles/connecting-to-github-with-ssh)

Finally, get this shit on your computer:

    $ git clone https://github.com/phroggy/updated-octo-adventure.git
    $ cd updated-octo-adventure

## Heroku

2 ways to install Heroku command line tools

1. Download from heroku site [here](https://devcenter.heroku.com/articles/heroku-cli)
2. Homebrew `$ brew tap heroku/brew && brew install heroku`

Then...

    $ heroku login
    $ heroku git:remote -a secret-dusk-50437

Make sure you have permissions as a collaborator for the project in Heroku to push/deploy

## Docker

1. Download Docker Desktop for Mac [here](https://download.docker.com/mac/stable/Docker.dmg), install it.
2. Open Docker Preferences (command+,) -> File Sharing -> Add (+) -> Enter `/usr/local/var/mongodb`

## MongoDB

    $ brew install mongodb
    $ brew services start mongodb

## Node

2 ways to install Node.js

1. Download from Node site [here](https://nodejs.org/en/download/)
2. Homebrew `$ brew install node`

## Next Steps

Go to the [README](https://github.com/phroggy/upgraded-octo-adventure/blob/master/README.md) and get the app running