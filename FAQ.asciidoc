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