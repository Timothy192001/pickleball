# Players

Kai is an original Character Forge athlete. Rebuild him with python3 tools/players/athlete.py <path to a character-forge checkout> after the base roster. His MakeHuman body, fitted court shorts, jersey and footwear use the CC0 sources listed below.

The other players are Tim's own characters from Fogline (bodies, skin and hair settings in fogline/recipes/blight/), built with Tim's
Character Forge and dressed in pickleball kit by tools/players/build.py. Rebuild with:

    python3 tools/players/build.py <path to a character-forge checkout>

Third-party pieces, all CC0 (public domain): free to use, change and ship, no credit required (credit given anyway).

- MakeHuman (http://www.makehumancommunity.org): base body, skins, hair, eyes, eyebrows, eyelashes, the t-shirt and
  long pants (male_casualsuit04: repainted, logo removed, the jeans made plain athletic pants) and the court shoes
  (shoes05). Released as CC0 by Data Collection AB, Joel Palmius and Jonas Hauquier (2020).
- Quaternius Universal Animation Library (https://quaternius.com): the 65-bone skeleton and the clips in
  animations.glb (Idle_Loop, Walk_Loop, Jog_Fwd_Loop, Sword_Idle used as the ready stance).
- meshoptimizer (MIT, Arseny Kapoulkine): compression of the .glb files.
