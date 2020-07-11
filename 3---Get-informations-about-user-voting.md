# Get informations about user voting


So, there's also a function to get the information if a user has already voted:

```py
from discordrobotsapi.drpy import DiscordRobots

api = DiscordRobots()
api.connect(TOKEN)

user_vote_state = api.has_voted("Discord User ID")
```

This will return a boolean dependend on the vote state.

Throws an exception if the user id is invalid.


Please notice, there are ratelimits! You can find more informations about ratelimits [here](https://github.com/MauricePascal/drApi#ratelimits).


Let's get over to the next wiki entry, [here](https://github.com/MauricePascal/drpy/wiki/4---Updating-bot-stats-to-api)!