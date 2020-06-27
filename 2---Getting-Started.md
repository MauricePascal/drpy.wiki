# Getting Started

So, first of all, its important to know, where and when to getting started.

To use DiscordRobotsAPI in Python, we first need to import DiscordRobots and initialize the object.

```py
from discordrobotsapi.discordrobotsapi import DiscordRobots

TOKEN = "The Bot Token that your Bot currently has"

api = DiscordRobots()
api.connect(TOKEN)
```

So, the TOKEN is your bot token that you need to enter in api.connect().
After that, DiscordRobots will try to connect to the API so always make sure to write api.connect() after you initialize your own DiscordRobots class!

Now you have your api initialized and be able to use all of the cool DiscordRobot functions :D


Btw, it's important to know, that one class Object can be used for multiple bots. You just need to use api.connect with another token!