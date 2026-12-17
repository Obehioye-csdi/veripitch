# VeriPitch: player-owned, tamper-evident match records for grassroots football

**Status:** open specification v0.2 (pre-pilot). **Pilot:** Delight Football Academy, Edo State, Nigeria, 2027.

## The problem
To gain visibility, grassroots players in Nigeria are asked for a full playing CV and unedited footage of every touch across 3–5 full matches. Most cannot produce it, and nothing proves footage is genuine. Fake and exploitative agents fill the gap by charging families for access.

## What VeriPitch does
1. Seals match video at the moment of recording using the open C2PA standard, so cuts, speed changes and AI edits are detectable.
2. A sideline tagger marks each touch, and the platform cuts them into one sealed Every-Touch Reel per player per match, linked to the full match.
3. Coach and match official confirm identity and match details.
4. The player controls which verified scouts see the record, for what purpose and for how long.

## Principles
- Open standard first, app second.
- A free core record for every player.
- Scouting access from age 18 only.
- Player footage is not used to train commercial AI without explicit, revocable consent.

## In this repository
- [Player Record Format](player-record-format.md): what a verified player record contains.
- [Fair-Play Charter](fair-play-charter.md): consent, age and safeguarding rules.
- [Capture and Verification](capture-and-verification.md): how footage is recorded, sealed, tagged and checked.

## Roadmap
| Stage | When |
|---|---|
| Specification v0.2 | Done |
| Capture app prototype | Jun–Aug 2027 |
| Club pilot | Sep–Nov 2027 |
| Scout view and independent tamper test | Dec 2027–Feb 2028 |
| Open-source release and public report | Mar–May 2028 |

## Proof of concept
Sealing demo, built with developer Joseph Iruobe Ohiwere: https://github.com/spydarnet/veripitch

## Licence
Code: Apache 2.0. Specification documents: CC BY 4.0.

## Contact
Obehioye Kimberly Ogun, obehioye@csdisolutions.com
