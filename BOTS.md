# Personality Bots

This is a fork of [catabriga/graphwar](https://github.com/catabriga/graphwar) with three new AI personalities
for the computer players (bots), added on top of the original genetic-algorithm AI.

## Quick start

Everything is already compiled — just run the jar:

```
java -jar jars/graphwar.jar
```

This connects to the public graphwar server the same way the original client does. Add computer
players from the lobby as usual — the "Add Computer" button now cycles through the three
personalities below and prefixes the bot's name accordingly (e.g. "PeaceBot HAL").

If you'd rather run against a local server:

```
java -jar jars/globalServer.jar [your-server-ip]
java -jar jars/roomServer.jar [your-server-ip]
java -jar jars/graphwar.jar [your-server-ip]
```

To rebuild from source, use the included `makefile` / `compile.sh` as normal.

## The personalities

**PeaceBot** — talks calm, reluctant lines before every shot ("I don't want to do this, but okay.").
The moment a teammate dies, it permanently snaps: it announces the change ("...That's it. NO MORE
PEACE.") and from then on stops distinguishing teammates from enemies — it will happily hit anyone,
including its own team, for the rest of the match.

**LoveBot** — sends affectionate pre-shot lines ("Sending this with love <3"), is mechanically a
little less eager to actually land a kill than the other bots, and has its own "sorry babe" lines
when it does hit someone.

**TrickshotBot** — brags before firing ("Watch THIS.") and its scoring function is nudged to prefer
longer, curvier trajectories over the flattest/most efficient shot — it goes for style over
efficiency (as a tie-breaker; a guaranteed kill always still wins).

## Live "tracking" preview

While a bot is evolving candidate functions for its turn, it now periodically broadcasts its current
best-guess trajectory over the existing function-preview network message (throttled to ~2.5
times/second). Everyone watching the match sees the bot's aim visibly drift and lock on before it
commits to the final shot — the same visual channel used when a human is live-typing a function.

## What changed, code-wise

- `GraphServer/Constants.java` — personality constants + phrase banks for each personality/state.
- `Graphwar/ComputerPlayer.java` — personality field, enrage state, teammate-death reaction,
  pre-shot chat lines, scoring tweaks (friendly-fire-on-rage, trickshot path-length bonus,
  love kill-reluctance), and the throttled tracking-preview broadcast.
- `Graphwar/GameData.java` — hooks that detect a soldier's death (in combat or on disconnect) and
  notify local bots so PeaceBot can react; `addPC(...)` now also carries a personality.
- `Graphwar/PreGameScreen.java` — the "Add Computer" button cycles personalities and names bots
  accordingly.
