# Loose Ends

The brief for tonight. Everyone in the class makes the same pieces for the same conference, each with their own tool and their own look and feel, so the walls can be put side by side at the end. The whole job is in "The set" below: the six, more formats, and versions that test whether your rules hold.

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

Everything below is the job, from the start. Use the sizes and file names as written, so every wall in the class lines up.

### The six

Make these first, in this order. `examples/4-conference/` has all thirteen formats working and plain, to start from.

| Piece | Size (px) | Layout file | What it says |
|---|---|---|---|
| Name badge | 600 × 900 | `layouts/badge.html` | Ines Navarro, Studio Navarro, Madrid, Speaker. The conference name, the dates. |
| Session title slide | 1920 × 1080 | `layouts/slide.html` | The grid is a promise, Ines Navarro, Friday 10:00, Main Hall. The conference name. Shown on the big screen before the talk starts. |
| Speaker card, social | 1080 × 1080 | `layouts/speaker-card.html` | Kenji Okada, Misregistration as a method, Saturday 24 April, 10:00, Main Hall. The conference name and place. |
| Schedule screen | 1080 × 1920 | `layouts/schedule.html` | Friday 23 April, Day one: Rules. The whole day from the table above, with the talk titles and speakers in place of "First talk" and so on. A tall screen in the foyer. |
| Room sign | 1200 × 1800 | `layouts/room-sign.html` | Main Hall, Friday 23 April, and what happens there that day, with times. On an easel by the door. |
| Email header | 1200 × 400 | `layouts/email-header.html` | Loose Ends, 23–24 April 2027, Pier Hall, New York. Tickets now. |

### More formats

Then these, from the same rules. These are plain in `examples/4-conference/` too. Each pushes the system somewhere the six didn't: very big, very fast, very wide, very small, or mostly empty.

| Piece | Size (px) | Layout file | What it says |
|---|---|---|---|
| Poster | 2400 × 3600 | `layouts/poster.html` | Loose Ends, the line, the dates, Pier Hall, New York, all six speakers' names, looseends.example. On a wall across the street. |
| Story, social | 1080 × 1920 | `layouts/story.html` | Sol Herrera, Leaving the loose ends in, Saturday 14:30, Main Hall. Seen for three seconds; the app covers the top and bottom edges. |
| Profile banner | 1584 × 396 | `layouts/banner.html` | Loose Ends, 23–24.04.27, Pier Hall, New York. The profile picture covers the bottom-left corner. |
| Ticket | 1600 × 640 | `layouts/ticket.html` | Loose Ends, two-day pass, 23–24 April 2027, Pier Hall, New York, a ticket number (LE-0427) someone at the door has to find fast. |
| Direction sign | 1800 × 600 | `layouts/direction.html` | River Room, with an arrow to the right. Nothing else. Inter has no arrow, so it's drawn. |
| Livestream name strip | 1920 × 1080 | `layouts/lower-third.html` | Priya Raman, Raman Type, Bangalore, across the bottom third; the rest of the frame is plain black, where the video goes. |
| Avatar | 400 × 400 | `layouts/avatar.html` | The conference's mark, or its name, as small as it ever gets. Shown as a circle. |

### Versions that test the rules

Then these. They come from data files, not new layouts. If one breaks, the fix goes in the rules or the layout, not in that one image.

- **A badge for every speaker:** all six, from one badge layout.
- **Saturday's schedule:** Day two, Accidents, from the same schedule layout.
- **The longest title:** Mara Lindqvist's talk is now *Ten rules I broke on purpose, and the four that broke me back*. Her session slide and her speaker card, with the same layouts.
- **In Spanish:** Ines Navarro's slide again, as *La retícula es una promesa*, *Viernes 10:00, Sala Principal*.
- **A sponsor:** "With support from Pier Hall Press" on every one of the six, without a new layout for any of them.

At the end, one wall of everything, and one at 300 px wide (`--width 300`): at thumbnail size, does it still look like one conference?
