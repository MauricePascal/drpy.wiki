# Updating bot-stats to api

Hey there,
so in version 0.5+ we have this thing called send_stats

## What is that?
So the api stores some informations about your bot that can't be gathered from discord. These informations are

 - user_count
 - server_count
 - shard_count

if you call this function drpy will send these informations to the drAPI which stores them.

## How can I update the stats?

Really, its very simple
just create your discordRobotsAPI object and call the method send_stats:

```py
from discordrobotsapi.drpy import DiscordRobots

TOKEN = "The Bot Token that your Bot currently has"

api = DiscordRobots()
api.connect(TOKEN)

server_count = 10
shard_count = 1
user_count = 51

api.send_stats(server_count, shard_count, user_count)
```

easy, isnt it?

## But aren't there some cool error-codes?

Yes, of course there are!
But the cool thing is, drpy handle them for you and sends you a nice written text what happend wrong.


Btw, there's also a partner-wiki-entry post to this one, you can find it [here]()!
