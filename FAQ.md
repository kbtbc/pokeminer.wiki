**Random Tips and FAQs:**

**PokeMiner Upgrading:**
```
git checkout develop
git pull
pip3 install -U -r requirements.txt
```
If you're not on Windows, optional:
```pip3 install cchardet aiodns aiosocks uvloop```

----------
**Q.  How can I send *everything* to the webhooks (i.e. for PokeAlarm) **

A.
The easiest way:
```
NOTIFY_IDS = None
NOTIFY_RANKING = None
ALWAYS_NOTIFY_IDS = tuple(range(1, 152))
```
But, it would be faster to enable some filtering in Pokeminer so that it can skip sending stuff to the webhook that will be ignored anyways.  One option would be putting everything in NOTIFY_IDS and overriding their rarity scores.

For example:
```
NOTIFY_IDS = (149, 143, 19, 16)
RARITY_OVERRIDE = {149: 1, 143: .7, 19: 0.2, 16:0.2}
INITIAL_SCORE = 0.6
MINIMUM_SCORE = 0.6
```
Here they all need to have a total score of at least 0.6. Dragonite has a rarity score of 1, so it only needs a .2 to hit the threshold. Pidgey has a rarity score of 0.2 so it would need perfect IVs to hit it.

Note:  if the rarity scores weren't overridden in that example, they would be generated based on the order listed, so 1, .66, .33, 0.

This should accomplish the same:
```
ALWAYS_NOTIFY_IDS = (3, 6, 9, 143, 149)
INITIAL_SCORE = 0.9
MINIMUM_SCORE = 0.9
NOTIFY_IDS = tuple(range(1, 152))
IGNORE_RARITY = True
```

---------
**Q. How can I use multiple Hash Keys?**

A. You can add multiple hash key support by changing HASH_KEY to a tuple of keys and changing this line in worker.py:

from: `self.api.activate_hash_server(config.HASH_KEY)`
to: `self.api.activate_hash_server(choice(config.HASH_KEY))`

However, pgoapi's mechanism for keeping track of maximum and remaining hashes only applies to the most recently used key, so you'll have a little weirdness with those stats jumping between keys.
----------
**Q: How do i set accounts in config if all have same passwords/provider?**

A: `ACCOUNTS = [['x'], ['y']]`

---------
Q. What is the differences between known/unknown count in console display vs. map display vs. actual database entries.   

A.  The console display is based on pickle data stored inside the cell ids.  The map uses the database.   Known are spawn points that it knows the cycle for, unknown/mysteries are spawn points that it doesn't know the cycle for. GetMapObjects returns a list of spawn points for S2 cells. Pokeminer uses those so that it has places to go when it hasn't seen enough pokemon to have many points.  

Q. What does the `--no-pickle` flag do? 
A. This mode tells Pokeminer to skip loading cell points from the pickle files (and use the database instead?) If you disable MORE_POINTS, it is a good idea to use `--no-pickle`.  It's currently a good idea to use --no-pickle if you change or constrict your scan area since there will likely be mystery points from the old area in spawns.pickle.    Cell (MORE) points don't show up on the map (they are loaded from the database).


Q. What does the `--bootstrap` flag do?
A. This mode spreads out the workers evenly over your grid and repeats visits to those initial points if something goes wrong. It does that automatically if no spawn points are known (like on the first run).

---------
GIVE_UP_KNOWN = 75   # try to find a worker for a known spawn for this many seconds before giving up
GIVE_UP_UNKNOWN = 60 # try to find a worker for an unknown point for this many seconds before giving up
SKIP_SPAWN = 90      # don't even try to find a worker for a spawn if the spawn time was more than this many seconds ago

i don't understand last one. if a pokemon spawned 1:30 minutes ago and no worker was able to go there in that 1:30 minutes it will skip?
or if he only has 1:30 minutes left?

The first. It skips that point if it spawned more than 90 seconds ago.

oh. hmm, is that good? cause with 30+ minutes spawns is ok to find it even after 10 minutes
gousao - Today at 6:56 PM
Yes
You can set like 1200
BigFun - Today at 6:56 PM
what is the difference between "give_up" and "skip" ... I mean aren't they all either known/unknown?
Noctem - Today at 6:57 PM
I have many more spawn points than I can keep up with. So I can either be visiting them 10 minutes after they spawn and have 20 minutes of warning, or I can be visiting them 90 seconds after and have 28.5 minutes of warning.
If you can keep up with your spawn points you'll probably have workers ready before 90 seconds have passed.
BigFun - Today at 6:58 PM
oh wait, I think I got it ... skip is for points that have already spawned
Noctem - Today at 6:58 PM
SKIP is whether it tries to find a worker or not.
GIVE_UP is how long it tries to find a worker.
BigFun - Today at 6:58 PM
thanks!
realDanger - Today at 6:59 PM
ok, so if i see: Skipped: 1539, unnecessary: 1
that means i didn't had enough workers to keep up with all spawn points in that window of 90 seconds
gousao - Today at 6:59 PM
You have not enough worker
Noctem - Today at 7:00 PM
So with SKIP_TIME at 90, it's iterating through the spawn points and it sees that the spawn point spawned 91 seconds ago, it skips it without even trying to find a worker. The next one spawned 89 seconds ago so it starts trying to find a worker, if there aren't any workers that can get to it under the speed limit it waits a couple seconds and tries again until GIVE_UP seconds have passed since the time it started trying.(edited)
------------
Btw with pickle module how do you output the accounts, pickletools worked but gave opcodes etc, pickle works when piping in Unix, but on windows not sure how people would achieve it
Noctem - Today at 5:26 PM
@Veela
print_accounts.py  - https://cdn.discordapp.com/attachments/266691017669869568/272492232211300353/print_accounts.py 
204 bytes

Q. How can I install the optional python dependencies on Windows?

A. See http://www.lfd.uci.edu/~gohlke/pythonlibs/.  `Use pip3 install [filename]`

-----------
**Polygon tools:** 
https://www.keene.edu/campus/maps/tool/


