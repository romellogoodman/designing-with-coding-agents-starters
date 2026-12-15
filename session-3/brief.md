# Loose Ends

The brief for tonight. Everyone in the class makes the same pieces for the same conference, each with their own tool, so the walls can be put side by side at the end.

## The conference

- **Name:** Loose Ends
- **Line:** Two days on design, rules and accidents.
- **When:** Friday 23 and Saturday 24 April 2027
- **Short date:** 23–24.04.27
- **Where:** Pier Hall, New York
- **Web:** looseends.example
- **Day one, Friday:** Rules
- **Day two, Saturday:** Accidents

## Rooms

- **Main Hall:** the talks
- **River Room:** the smaller talks
- **Foyer:** doors, coffee, badges
- **Terrace:** drinks on the pier

## Speakers

| Day | Time | Room | Speaker | From | Talk |
|---|---|---|---|---|---|
| Friday 23 April | 10:00 | Main Hall | Ines Navarro | Studio Navarro, Madrid | The grid is a promise |
| Friday 23 April | 11:30 | River Room | Theo Akande | Field Office, Lagos | Writing rules for someone else |
| Friday 23 April | 14:30 | Main Hall | Mara Lindqvist | Lindqvist & Ko, Stockholm | Ten rules I broke on purpose |
| Saturday 24 April | 10:00 | Main Hall | Kenji Okada | Okada Print, Osaka | Misregistration as a method |
| Saturday 24 April | 11:30 | River Room | Priya Raman | Raman Type, Bangalore | Let the machine wobble |
| Saturday 24 April | 14:30 | Main Hall | Sol Herrera | Herrera Herrera, Mexico City | Leaving the loose ends in |

## Each day

| Time | What | Room |
|---|---|---|
| 09:00 | Doors and coffee | Foyer |
| 09:30 | Welcome | Main Hall |
| 10:00 | First talk | Main Hall |
| 11:30 | Second talk | River Room |
| 13:00 | Lunch | Foyer |
| 14:30 | Third talk | Main Hall |
| 16:00 | Questions, all three speakers | Main Hall |
| 17:30 | Drinks on the pier | Terrace |

## The set

Make these four, in this order. Use the sizes and file names as written, so every wall in the class lines up.

| Piece | Size (px) | Layout file | What it says |
|---|---|---|---|
| Name badge | 600 × 900 | `layouts/badge.html` | Ines Navarro, Studio Navarro, Madrid, Speaker. The conference name, the dates. |
| Session title slide | 1920 × 1080 | `layouts/slide.html` | The grid is a promise, Ines Navarro, Friday 10:00, Main Hall. The conference name. Shown on the big screen before the talk starts. |
| Speaker card, social | 1080 × 1080 | `layouts/speaker-card.html` | Kenji Okada, Misregistration as a method, Saturday 24 April, 10:00, Main Hall. The conference name and place. |
| Schedule screen | 1080 × 1920 | `layouts/schedule.html` | Friday 23 April, Day one: Rules. The whole day from the table above, with the talk titles and speakers in place of "First talk" and so on. A tall screen in the foyer. |

Extras, if there is time:

| Piece | Size (px) | Layout file | What it says |
|---|---|---|---|
| Room sign | 1200 × 1800 | `layouts/room-sign.html` | Main Hall, Friday 23 April, and what happens there that day, with times. On an easel by the door. |
| Email header | 1200 × 400 | `layouts/email-header.html` | Loose Ends, 23–24 April 2027, Pier Hall, New York. Tickets now. |

More versions are welcome once the four agree: a badge for every speaker, a card for every talk, Saturday's schedule. They come from data files, not new layouts.
