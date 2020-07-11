# Getting Started

So, first of all, its important to know, where and when to getting started.

To use DiscordRobotsAPI in Python, we first need to import DiscordRobots and initialize the object.

```py
from discordrobotsapi.drpy import DiscordRobots

TOKEN = "The Bot Token that your Bot currently has"

api = DiscordRobots()
api.connect(TOKEN)
```

So, the TOKEN is your bot token that you need to enter in api.connect().
After that, DiscordRobots will try to connect to the API so always make sure to write api.connect() after you initialize your own DiscordRobots class!

Now you have your api initialized and be able to use all of the cool DiscordRobot functions :D

Let's run over to the next topic [here](https://github.com/MauricePascal/drpy/wiki/3---Get-informations-about-user-voting) :D

## Logging

So, there's a cool logging update at V0.4.3+ that allow you to pass some optional keywords in the constructor of DiscordRobots():
```py
logging_format='%(asctime)s - %(process)d: %(message)s' # This is the format of your logging (default recommended)
logging_datefmt="%d.%m.%Y %I:%M:%S (%p)"                # Format of the time of logging (default recommended)
logging_level="WARNING"                                 # min. level for logging (default and "INFO" recommended)
logging_file=None                                       # the logging file (should end with ".log")
logging_mode="a+"                                       # the logging file write mode, currently "a+" for append so the logs append to the last log (recommended)
```

For beginners, without logging_file set to a file, logging is pretty much useless. But we implemented it because there are many people who wants some cool logs.

Btw, it's important to know, that one class Object can be used for multiple bots. You just need to use api.connect with another token!