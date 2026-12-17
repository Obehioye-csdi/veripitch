# VeriPitch Player Record Format (draft v0.2)

A VeriPitch player record follows the assessment requirements set out by a UEFA Pro-licensed former national team fitness coach: a full playing CV plus unedited footage of every touch across 3–5 full matches.

Every field is marked as either **verified** (confirmed by someone other than the player) or **self-declared**.

| Block | Fields | Verified by |
|---|---|---|
| Identity | Full name, date of birth, nationality, photo; guardian (only if under 18) | ID document seen by the club; coach confirmation |
| Physical | Height, weight, dominant foot (left, right or both) | Measured at the club on a recorded date |
| Playing history | Primary and secondary positions, years playing, current club and league, matches for the past 3 years | Club records and match sheets |
| Match footage | 3–5 full, unedited matches (wide camera plus ball camera) | C2PA seal applied at recording |
| Every-Touch Reel | One reel per match with every touch, in order, with the match clock shown | Cut and sealed by the platform; linked to the full match; coach sign-off |
| Match details | Date, venue, competition, opponent, referee | Match official sign-off |
| Consent | Who may view, purpose, expiry date, AI-training permission (default: no) | The player (and guardian if under 18) |
| Other information | Anything else the player finds useful | Self-declared; marked as unverified |

## Rules
- Original full-match videos are never altered. Clips and reels are new files, each sealed and linked back to the original.
- A player can hide a whole match from scouts, but cannot delete single touches from a reel, so a reel can never become a highlight reel.
- Every scout view is logged and visible to the player.

## Footage tiers
| Tier | How it was recorded | How scouts see it |
|---|---|---|
| Verified Match | VeriPitch app at a match, with coach and match-official sign-off | Gold badge; counts toward the verified record |
| Self-Recorded | VeriPitch app, filmed by the player or family, no official sign-off | Silver badge; sealed but context unconfirmed |
| External Upload | Any other footage | Grey "unverified" label; never counts toward the verified record |
