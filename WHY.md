# WHY

## The short version

The LegalQuants are scattered across the planet — dozens of cities, more
than two dozen countries, most of a day's worth of time zones. This project
began as a simple question asked out loud: *where in the world are the
LegalQuants?* The globe is the answer. One file, one green phosphor screen,
every member signal waiting to be acquired.

## The longer version

LegalQuants is a community that lives at the intersection of law and
quantitative/technical work. Like most communities that form online, it has
no campus, no office, no map on a wall. People know each other by handle and
by timezone math — "she's twelve hours ahead," "he's just waking up." The
community was everywhere and therefore, visually, nowhere.

This project is an effort to fix that: to take the roster and make it a
*place*. Search for signals and spin the globe; as the directory comes
online, the community stops being an abstraction. The cluster over Europe,
the spine of beacons down the American West, the lone signal in Montevideo,
the sunrise line crossing Seoul while Reno sleeps — each becomes something
you found. The world clock panel, the local-time-and-weather intel card on
every acquired beacon, and the meetup markers all exist to make the
distances real and the togetherness realer.

The rest of the globe grew from the same impulse. If you're going to look at
the world your community lives on, you may as well see the world as it
actually hums: the ISS passing overhead, air and sea traffic threading
between cities, the subsea cables that carry every message the community has
ever exchanged, the power grids and data centers underneath it all, the
courts — because this is, after all, a community of legal people — and a
ticker for the markets some of its members watch by profession.

## Why it looks like this

The green-on-black CRT terminal is not nostalgia for its own sake. A
signal-tracking console is the honest metaphor for what this is: a station
listening for friendly signals around a planet. The boot sequence, the
scanlines, the radio panel — they set the tone that this is an instrument,
lovingly over-built, and meant to be *played with* rather than merely read.

## Why there's a locked terminal at the front door

Because finding the LegalQuants should take a moment of finding. The way in
is a small puzzle — part greeting, part handshake. Members know the phrase;
newcomers can earn it at the terminal (it plays fair — try `help`, and pay
attention to what the page calls itself). Publishing the answer would spoil
the one ritual the project has, so it is written down nowhere in this
repository. No spoilers.

Once inside, the `[D]` Terminal changes roles: it becomes a field console
for acquiring directory and meetup signals. The Panel records what has been
found and what remains. The front-door handshake stays a one-time ritual;
the post-boot Terminal turns the map itself into the longer game.

## Design principles

The whole thing is a single HTML file that runs from a double-click: no
build step, no server, no accounts, no keys. Live data comes only from
keyless, terms-friendly public sources, and every live layer degrades to a
clearly labeled deterministic simulation, so the file keeps working on an
airplane, in a decade, or when a hobby API finally goes dark. The HUD never
lies about which is which. Member data stays at city granularity — this is
a map of a community, not of people. And it is licensed Apache-2.0 so that
anyone who wants to build their own community globe can start from this one.

*— Joel A. Kaufmann, July 2026*
