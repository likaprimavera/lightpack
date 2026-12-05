# LightPack

A mobile web app that builds a personal packing plan for short, small-bag trips. Pick a place and a month, and you get a visual flat lay of what to pack around your backpack. The bag fills up as you tick items off.

**Live demo:** https://likaprimavera.github.io/lightpack/

Open it on a phone for the full-screen app. On a laptop you see the phone in a frame with a demo console. Add `#app` to the URL to show only the phone.

## Demo flow

Trip setup → style cards → personal needs → flat lay → night-before check

- Five climate profiles (hot and dry, hot and humid, mild, cool and wet, cold) chosen by city and month
- Clickable groups around the bag: Wear, Tech, Care, Docs and money, Extras
- A red "Don't forget" row for essentials
- A bag fill meter with a full-bag warning and a swap suggestion
- Switch the month to see the pack change

## Notes

- Hackathon MVP. Weather comes from mock climate profiles, not a live forecast.
- One self-contained `index.html`. All illustrations are SVGs drawn in code.
