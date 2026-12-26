# Potato Trade Game

A browser-based 3D potato farming and trading simulation game from Bangladesh. Grow one potato crop a year, store it in a cold storage, watch the market price, and decide when to sell - to the local market, or to higher-paying company and export orders if your potato quality is good enough.


## Play

Open `index.html` in any modern browser - no build step, no server needed. It works on phone and desktop.

Once GitHub Pages is enabled for this repository, the game will also be playable at:
`https://shabbirhsadhon.github.io/Potato-Trade-Game/`

## How to play

1. The field starts empty. Buy seed potatoes from the cold storage (choose variety, quantity, and quality-checked price).
2. Sow the seed, then care for the crop step by step: irrigation (watch the soil moisture), fertilizer, and pesticide/fungicide spraying when disease risk rises. The plants grow slowly through visible stages - sprout, bushy growth, flowering, yellowing, maturity.
3. Potatoes grow **once a year**: sow around Agrahayan–Poush, harvest around Falgun–Chaitra. After harvest, the field stays fallow until the next year's season.
4. Drag sacks to the cold storage to store your harvest, or drag them to the market to sell. Buttons are available for every action too.
5. Quality (0–100) depends on how well you cared for the crop and decays slowly in cold storage. Good quality unlocks company and export orders that pay more than the local market.
6. When the market price is low, buy quality-checked lots from the market, store them, and sell later when the price rises.
7. The rest of the year is trading: local sales, haat day demand, aratdar commission, and premium orders with deadlines.
8. At year end, farming profit and trading profit are reported separately.

## Features

- 3D scene: potato field, cold storage, and market, connected by roads with moving vehicles (loaded pickups on buy/sell trips)
- Changing weather (sun, cloud, rain, storm, fog, heat, cold), day–night cycle, and seasons
- Side dashboard with market price, price chart, weather details and forecast, cash, stock, and crop health
- Adjustable game speed
- Quality system with quality-checked buying prices and slow storage decay
- Company and export orders with minimum quality, premium prices, deadlines, and partial fulfilment
- Market buying when prices are low, with average buying cost tracking
- Realistic details: haat day, aratdar commission, harvest labour shortage, seed potatoes, irrigation cost, cold-storage load shedding with generator cost
- Lightweight and efficient: instanced rendering, change-only dashboard updates, and automatic quality scaling for weaker phones - without removing any feature
- Full Bangla interface

## Tech

- HTML, CSS, JavaScript
- Three.js for the 3D scene (bundled into the single `index.html`)
- No build tools, no dependencies to install

## Project structure

```text
Potato-Trade-Game/
├── index.html   # the complete game (single self-contained file)
└── README.md
```

## Notes

- All prices, weather, and orders in the game are **simulated** for gameplay. They are not real market prices and should not be used for real trading decisions.
- Farming and cold-storage details are inspired by real potato cultivation and trading practices in northern Bangladesh.

## Author

**Shabbir Hossin Sadhon** - BSc in Data Science, United International University (UIU), from Joypurhat.
GitHub: [@shabbirhsadhon](https://github.com/shabbirhsadhon)
