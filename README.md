# World Dominion III

A turn-based world conquest game. Single HTML file, no build step, no dependencies.

**Play:** https://acgroup21.github.io/GameCentralOfficial/

## The idea

Two actions a turn, 33 countries, and five ways to take one:

| Route | How it works |
|---|---|
| **War** | Invade a bordering country. Defenders hold a fortification and morale bonus. |
| **Diplomacy** | Build influence. Past 25 a foothold compounds; at 80 the country defects to you intact. |
| **Propaganda** | Collapse a rival's stability. Cuts their income and defence, causes desertion and revolt. |
| **Espionage** | Reveal, sabotage, steal — and at Intelligence 2+, seize a collapsing state by coup. |
| **Alliance** | Allies and client states commit troops to your invasions. |

The two-action limit is the whole game: every action spent attacking is one not spent on
influence, intelligence or research.

## Interface

Flip a switch, then click a country. Every price is fixed and never changes — not with
your tech, not with the turn, not with the target.

## Relations

Every power holds a trust score toward you. Attacking, spying and propaganda burn it;
tribute, honoured pacts and shared battles build it. Pacts bar attacks both ways.
Alliances unlock call-to-arms and call-to-war. Breaking a pact costs 45 trust with them,
12 with everyone else, and stability at home.

Agreement slots are capped, so someone is always the odd one out. At turn 32 the peace
collapses: pacts void, entrenchment fails, and only true alliances survive.

## Winning

Hold the victory threshold in countries (15–20 depending on player count), or be the last
power standing. Turn 50 ends it on points.

## Credits

Original concept inspired by *World Domination 2* (YoudaGames, 2007). All code, map and
game systems here are original work.
