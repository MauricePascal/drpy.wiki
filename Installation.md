# Getting Started

So, first of all, its important to know, where and when to getting started.

To use DiscordRobotsAPI in Python, we first need to import DiscordRobots and initialize the object.

```py
from discordrobotsapi.discordrobotsapi import DiscordRobots

TOKEN = "The Bot Token that your Bot currently has"

api = DiscordRobots(TOKEN)
api.connect()
```

So, the TOKEN is your bot token that you need to enter in the class.
After that, discordRobots will try to connect to the API so make sure to always write api.connect() after you initialize your own DiscordRobots class!

Now you have your api initialized and be able to use all of the cool DiscordRobot functions :D