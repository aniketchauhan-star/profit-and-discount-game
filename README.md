<div align="center">

# 🛍️ Bookstore Journey

**A voiced profit and discount story game in six Indian languages.**

[![Live demo](https://img.shields.io/badge/▶_Play-live_demo-00C7B7?style=for-the-badge)](https://profit-and-discount-game.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![i18n](https://img.shields.io/badge/i18n-6_languages-6C5CE7?style=flat-square)

<img src="assets/story/start-screen.webp" width="100%" alt="Title screen: a smiling boy in a green T-shirt carries shopping bags through a bright mall, past shop windows with 30%, 40% and 50% OFF signs, under the title The Best Deal">

</div>

## About

Bookstore Journey is an animated story game that teaches **profit and discount** through everyday
shopping. Amit buys a book, finds out what a discount is, works out the real price of a pair of
sneakers, and then gets ₹5,000 to shop for a friend's party. Swifty, a helper bird, explains each
idea as it comes up. Along the way learners meet the **marked price**, **selling price**,
**discount**, **discount percentage** and the price after a percentage discount, and finish by
finding the better deal in real shops.

## Highlights

- **A story told in animated films**, with the characters' lines recorded and synced to their
  lips
- **Swifty the helper bird** explains each idea in speech bubbles that build up as she speaks,
  with bar models, formula cards and worked steps
- **Question cards** at key moments. A wrong answer gets a red glow and a shake, then a hint,
  then the worked answer
- **Party Prep shopping game.** Walk a top-down mall with an on-screen joystick or the arrow keys,
  visit four showrooms, work out each item's selling price and buy the better deal within budget
- **Six languages** via `?lan=`: English, Hindi, Marathi, Telugu, Gujarati and Odia, with recorded
  voice-over packs in English, Hindi, Marathi and Gujarati
- **Plays through on its own.** Each screen moves on when it is done, and it waits only for answers
  and the shopping tasks
- **Light to load.** Under 20 MB in all (AV1 films, Opus audio, WebP images), with the next screens
  preloaded as you play
- **Reduced-motion support**, plus a "turn your device sideways" hint on portrait phones

## How to play

1. Press **Start** and follow Amit from home to the bookstore.
2. Answer the question cards when the story pauses: tap the right amount, and use Swifty's hints
   if you need them.
3. Learn the discount formula (D = MP − SP) and what "30% OFF" really means, then work out what
   the sneakers cost.
4. In **Party Prep**, walk into each shop, find the selling price of both items and buy the better deal.
5. Check your shopping list, see Amit's fit check and dance at the party.

Keyboard: `F` full screen, `M` music, `S` sound effects, arrow keys or `WASD` to walk in the mall.

## Tech stack

- **HTML5, CSS3 and vanilla JavaScript** on a fixed 1920 × 1080 stage that scales to any screen,
  with no framework and no build step
- **Web Animations API** for motion and **Web Audio API** for music and sound effects
- **Recorded voice-over** (Ogg Opus) looked up by key, with the Web Speech API as a fallback
- **MP4 story films** (AV1, one H.264) and **WebP** images
- **Key-based localisation** in `locales/locales.json` (`js/i18n.js`), with a generated
  `locales/locales.js` copy so the game also runs from disk

## Run locally

```bash
git clone https://github.com/aniketchauhan-star/profit-and-discount-game.git
cd profit-and-discount-game
npx serve .
```

Then open the address it prints. Add `?lan=hi` (or `mr`, `te`, `gu`, `od`) to play in another
language. Opening `index.html` straight from the folder also works. The films are AV1, so use an
up-to-date browser.

## Project structure

```
profit-and-discount-game/
├── index.html              # the 16:9 stage; loads the words, then the game scripts
├── css/style.css           # all styling and font faces
├── js/
│   ├── game.js             # screens, story flow, the mall walk and the shops
│   ├── fx.js               # cards, panels, bar models, bubbles, spotlights, effects
│   ├── i18n.js             # text and voice-over lookup by key (?lan=)
│   ├── voice.js            # recorded voice playback, with a device-voice fallback
│   ├── vo_lines.js         # line → voice clip map
│   ├── video_clips.js      # film lengths and when each line starts on the lips
│   ├── audio.js            # music and sound effects
│   └── linelog.js          # optional log of every line shown (?log=1), for language checks
├── locales/                # locales.json (all six languages) and its locales.js copy
└── assets/
    ├── video/              # story films and their first and last frames
    ├── story/ party/ ui/ sprites/   # WebP scenes, showrooms, mall map, Swifty
    ├── VO-EN/ VO-HI/ VO-MR/ VO-GU/  # voice-over packs
    ├── audio/              # background music
    └── fonts/              # Baloo 2, Kalam and a ₹ glyph subset
```

## Credits

- Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
- Localisation, regional voice-over and asset compression:
  [Shresth Kasera](https://github.com/shresth20). He added key-based text, the Hindi, Marathi,
  Telugu, Gujarati and Odia translations, the Hindi, Marathi and Gujarati voice-over packs, and
  smaller films, images and music
- Fonts: Baloo 2, plus Kalam and a Nunito Black ₹ subset (both SIL Open Font License)
