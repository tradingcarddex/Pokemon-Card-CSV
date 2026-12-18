# Pokemon Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Pokemon TCG set (**176 sets**, **20,746 cards** across 17 series).

**Browse the full [Pokemon Card Database](https://pokemon.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters — completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)** — Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Pokemon TCG set ever released. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name (e.g., Charizard ex, Pikachu VMAX) |
| `Number` | Collector number within the set (e.g., `6/165`) |
| `Rarity` | Official rarity (Common, Uncommon, Rare, Illustration Rare, Secret Rare, etc.) |
| `URL` | Direct link to the card page on [Trading Card Dex](https://pokemon.tradingcarddex.com/database) (images, text, variants & market prices) |

Sets are organized by series folder. Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Pokemon-Card-CSV/main/Scarlet%20%26%20Violet/Pokemon-151.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Pokemon-Card-CSV/main/Scarlet%20%26%20Violet/Pokemon-151.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Pokemon-Card-CSV/main/Scarlet%20%26%20Violet/Pokemon-151.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Pokemon-Card-CSV/main/Scarlet%20%26%20Violet/Pokemon-151.csv");
const csv = await response.text();
```

---

## Available Sets

This Pokemon card database includes every English-language Pokemon TCG set. A few highlights:

| Era | Example Sets | Status |
|---|---|---|
| Base Era (1999-2003) | Base Set, Jungle, Fossil, Team Rocket, Gym Heroes, Neo Genesis | ✅ Complete |
| EX Era (2003-2007) | Ruby & Sapphire, FireRed & LeafGreen, Delta Species, Dragon Frontiers | ✅ Complete |
| Diamond & Pearl (2007-2010) | Diamond & Pearl, Mysterious Treasures, Legends Awakened, Platinum | ✅ Complete |
| Black & White (2011-2013) | Black & White, Noble Victories, Boundaries Crossed, Plasma Storm | ✅ Complete |
| XY Era (2014-2017) | XY, Flashfire, Phantom Forces, Roaring Skies, Evolutions | ✅ Complete |
| Sun & Moon (2017-2020) | Sun & Moon, Guardians Rising, Burning Shadows, Cosmic Eclipse | ✅ Complete |
| Sword & Shield (2020-2023) | Sword & Shield, Evolving Skies, Brilliant Stars, Crown Zenith | ✅ Complete |
| Scarlet & Violet (2023-2025) | Scarlet & Violet, Paldea Evolved, 151, Prismatic Evolutions, Destined Rivals | ✅ Complete |
| Mega Evolution (2025-present) | Mega Evolution, Phantasmal Flames, Ascended Heroes, 30th Celebration | ✅ Complete |
| Promos & Special | SWSH Promos, SVP Promos, McDonald's Promos, Celebrations | ✅ Complete |

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Pokemon Card Database](https://pokemon.tradingcarddex.com/database) covers every Pokemon TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search.

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🔴 [Pokemon Card Database](https://pokemon.tradingcarddex.com/database)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 🔵 [Reddit](https://www.reddit.com/r/TradingCardDex/)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Pokemon Card CSV Index

## Series Overview

| Series | Sets | Cards |
|---|---:|---:|
| Base | 6 | 494 |
| Gym | 2 | 264 |
| Neo | 4 | 365 |
| Other | 15 | 294 |
| E-Card | 3 | 529 |
| EX | 20 | 1,766 |
| NP | 1 | 40 |
| POP | 9 | 153 |
| Diamond & Pearl | 8 | 900 |
| Platinum | 4 | 517 |
| HeartGold & SoulSilver | 6 | 545 |
| Black & White | 13 | 1,437 |
| XY | 16 | 1,926 |
| Sun & Moon | 18 | 2,973 |
| Sword & Shield | 25 | 3,667 |
| Scarlet & Violet | 18 | 3,595 |
| Mega Evolution | 8 | 1,281 |

**Total: 176 sets (20,746 cards) across 17 series**

---

## Sets by Series

### Base (6 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Base](https://pokemon.tradingcarddex.com/sets/base-card-list) | 102 | [`Base/Pokemon-Base.csv`](Base/Pokemon-Base.csv) |
| [Jungle](https://pokemon.tradingcarddex.com/sets/jungle-card-list) | 64 | [`Base/Pokemon-Jungle.csv`](Base/Pokemon-Jungle.csv) |
| [Wizards Black Star Promos](https://pokemon.tradingcarddex.com/sets/wizards-black-star-promos-card-list) | 53 | [`Base/Pokemon-Wizards-Black-Star-Promos.csv`](Base/Pokemon-Wizards-Black-Star-Promos.csv) |
| [Fossil](https://pokemon.tradingcarddex.com/sets/fossil-card-list) | 62 | [`Base/Pokemon-Fossil.csv`](Base/Pokemon-Fossil.csv) |
| [Base Set 2](https://pokemon.tradingcarddex.com/sets/base-set-2-card-list) | 130 | [`Base/Pokemon-Base-Set-2.csv`](Base/Pokemon-Base-Set-2.csv) |
| [Team Rocket](https://pokemon.tradingcarddex.com/sets/team-rocket-card-list) | 83 | [`Base/Pokemon-Team-Rocket.csv`](Base/Pokemon-Team-Rocket.csv) |

### Gym (2 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Gym Heroes](https://pokemon.tradingcarddex.com/sets/gym-heroes-card-list) | 132 | [`Gym/Pokemon-Gym-Heroes.csv`](Gym/Pokemon-Gym-Heroes.csv) |
| [Gym Challenge](https://pokemon.tradingcarddex.com/sets/gym-challenge-card-list) | 132 | [`Gym/Pokemon-Gym-Challenge.csv`](Gym/Pokemon-Gym-Challenge.csv) |

### Neo (4 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Neo Genesis](https://pokemon.tradingcarddex.com/sets/neo-genesis-card-list) | 111 | [`Neo/Pokemon-Neo-Genesis.csv`](Neo/Pokemon-Neo-Genesis.csv) |
| [Neo Discovery](https://pokemon.tradingcarddex.com/sets/neo-discovery-card-list) | 75 | [`Neo/Pokemon-Neo-Discovery.csv`](Neo/Pokemon-Neo-Discovery.csv) |
| [Neo Revelation](https://pokemon.tradingcarddex.com/sets/neo-revelation-card-list) | 66 | [`Neo/Pokemon-Neo-Revelation.csv`](Neo/Pokemon-Neo-Revelation.csv) |
| [Neo Destiny](https://pokemon.tradingcarddex.com/sets/neo-destiny-card-list) | 113 | [`Neo/Pokemon-Neo-Destiny.csv`](Neo/Pokemon-Neo-Destiny.csv) |

### Other (15 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Southern Islands](https://pokemon.tradingcarddex.com/sets/southern-islands-card-list) | 18 | [`Other/Pokemon-Southern-Islands.csv`](Other/Pokemon-Southern-Islands.csv) |
| [Legendary Collection](https://pokemon.tradingcarddex.com/sets/legendary-collection-card-list) | 110 | [`Other/Pokemon-Legendary-Collection.csv`](Other/Pokemon-Legendary-Collection.csv) |
| [Best of Game](https://pokemon.tradingcarddex.com/sets/best-of-game-card-list) | 9 | [`Other/Pokemon-Best-of-Game.csv`](Other/Pokemon-Best-of-Game.csv) |
| [Pokémon Rumble](https://pokemon.tradingcarddex.com/sets/pokémon-rumble-card-list) | 16 | [`Other/Pokemon-Rumble.csv`](Other/Pokemon-Rumble.csv) |
| [McDonald's Collection 2011](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2011-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2011.csv`](Other/Pokemon-McDonalds-Collection-2011.csv) |
| [McDonald's Collection 2012](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2012-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2012.csv`](Other/Pokemon-McDonalds-Collection-2012.csv) |
| [McDonald's Collection 2014](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2014-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2014.csv`](Other/Pokemon-McDonalds-Collection-2014.csv) |
| [McDonald's Collection 2015](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2015-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2015.csv`](Other/Pokemon-McDonalds-Collection-2015.csv) |
| [McDonald's Collection 2016](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2016-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2016.csv`](Other/Pokemon-McDonalds-Collection-2016.csv) |
| [McDonald's Collection 2017](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2017-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2017.csv`](Other/Pokemon-McDonalds-Collection-2017.csv) |
| [McDonald's Collection 2018](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2018-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2018.csv`](Other/Pokemon-McDonalds-Collection-2018.csv) |
| [McDonald's Collection 2019](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2019-card-list) | 12 | [`Other/Pokemon-McDonalds-Collection-2019.csv`](Other/Pokemon-McDonalds-Collection-2019.csv) |
| [Pokémon Futsal Collection](https://pokemon.tradingcarddex.com/sets/pokémon-futsal-collection-card-list) | 5 | [`Other/Pokemon-Futsal-Collection.csv`](Other/Pokemon-Futsal-Collection.csv) |
| [McDonald's Collection 2021](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2021-card-list) | 25 | [`Other/Pokemon-McDonalds-Collection-2021.csv`](Other/Pokemon-McDonalds-Collection-2021.csv) |
| [McDonald's Collection 2022](https://pokemon.tradingcarddex.com/sets/mcdonald's-collection-2022-card-list) | 15 | [`Other/Pokemon-McDonalds-Collection-2022.csv`](Other/Pokemon-McDonalds-Collection-2022.csv) |

### E-Card (3 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Expedition Base Set](https://pokemon.tradingcarddex.com/sets/expedition-base-set-card-list) | 165 | [`E-Card/Pokemon-Expedition-Base-Set.csv`](E-Card/Pokemon-Expedition-Base-Set.csv) |
| [Aquapolis](https://pokemon.tradingcarddex.com/sets/aquapolis-card-list) | 182 | [`E-Card/Pokemon-Aquapolis.csv`](E-Card/Pokemon-Aquapolis.csv) |
| [Skyridge](https://pokemon.tradingcarddex.com/sets/skyridge-card-list) | 182 | [`E-Card/Pokemon-Skyridge.csv`](E-Card/Pokemon-Skyridge.csv) |

### EX (20 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Ruby & Sapphire](https://pokemon.tradingcarddex.com/sets/ruby-and-sapphire-card-list) | 109 | [`EX/Pokemon-Ruby-and-Sapphire.csv`](EX/Pokemon-Ruby-and-Sapphire.csv) |
| [Sandstorm](https://pokemon.tradingcarddex.com/sets/sandstorm-card-list) | 100 | [`EX/Pokemon-Sandstorm.csv`](EX/Pokemon-Sandstorm.csv) |
| [Dragon](https://pokemon.tradingcarddex.com/sets/dragon-card-list) | 100 | [`EX/Pokemon-Dragon.csv`](EX/Pokemon-Dragon.csv) |
| [Team Magma vs Team Aqua](https://pokemon.tradingcarddex.com/sets/team-magma-vs-team-aqua-card-list) | 97 | [`EX/Pokemon-Team-Magma-vs-Team-Aqua.csv`](EX/Pokemon-Team-Magma-vs-Team-Aqua.csv) |
| [Hidden Legends](https://pokemon.tradingcarddex.com/sets/hidden-legends-card-list) | 102 | [`EX/Pokemon-Hidden-Legends.csv`](EX/Pokemon-Hidden-Legends.csv) |
| [EX Trainer Kit Latias](https://pokemon.tradingcarddex.com/sets/ex-trainer-kit-latias-card-list) | 10 | [`EX/Pokemon-EX-Trainer-Kit-Latias.csv`](EX/Pokemon-EX-Trainer-Kit-Latias.csv) |
| [EX Trainer Kit Latios](https://pokemon.tradingcarddex.com/sets/ex-trainer-kit-latios-card-list) | 10 | [`EX/Pokemon-EX-Trainer-Kit-Latios.csv`](EX/Pokemon-EX-Trainer-Kit-Latios.csv) |
| [FireRed & LeafGreen](https://pokemon.tradingcarddex.com/sets/firered-and-leafgreen-card-list) | 116 | [`EX/Pokemon-FireRed-and-LeafGreen.csv`](EX/Pokemon-FireRed-and-LeafGreen.csv) |
| [Team Rocket Returns](https://pokemon.tradingcarddex.com/sets/team-rocket-returns-card-list) | 111 | [`EX/Pokemon-Team-Rocket-Returns.csv`](EX/Pokemon-Team-Rocket-Returns.csv) |
| [Deoxys](https://pokemon.tradingcarddex.com/sets/deoxys-card-list) | 108 | [`EX/Pokemon-Deoxys.csv`](EX/Pokemon-Deoxys.csv) |
| [Emerald](https://pokemon.tradingcarddex.com/sets/emerald-card-list) | 107 | [`EX/Pokemon-Emerald.csv`](EX/Pokemon-Emerald.csv) |
| [Unseen Forces](https://pokemon.tradingcarddex.com/sets/unseen-forces-card-list) | 145 | [`EX/Pokemon-Unseen-Forces.csv`](EX/Pokemon-Unseen-Forces.csv) |
| [Delta Species](https://pokemon.tradingcarddex.com/sets/delta-species-card-list) | 114 | [`EX/Pokemon-Delta-Species.csv`](EX/Pokemon-Delta-Species.csv) |
| [Legend Maker](https://pokemon.tradingcarddex.com/sets/legend-maker-card-list) | 93 | [`EX/Pokemon-Legend-Maker.csv`](EX/Pokemon-Legend-Maker.csv) |
| [EX Trainer Kit 2 Plusle](https://pokemon.tradingcarddex.com/sets/ex-trainer-kit-2-plusle-card-list) | 12 | [`EX/Pokemon-EX-Trainer-Kit-2-Plusle.csv`](EX/Pokemon-EX-Trainer-Kit-2-Plusle.csv) |
| [EX Trainer Kit 2 Minun](https://pokemon.tradingcarddex.com/sets/ex-trainer-kit-2-minun-card-list) | 12 | [`EX/Pokemon-EX-Trainer-Kit-2-Minun.csv`](EX/Pokemon-EX-Trainer-Kit-2-Minun.csv) |
| [Holon Phantoms](https://pokemon.tradingcarddex.com/sets/holon-phantoms-card-list) | 111 | [`EX/Pokemon-Holon-Phantoms.csv`](EX/Pokemon-Holon-Phantoms.csv) |
| [Crystal Guardians](https://pokemon.tradingcarddex.com/sets/crystal-guardians-card-list) | 100 | [`EX/Pokemon-Crystal-Guardians.csv`](EX/Pokemon-Crystal-Guardians.csv) |
| [Dragon Frontiers](https://pokemon.tradingcarddex.com/sets/dragon-frontiers-card-list) | 101 | [`EX/Pokemon-Dragon-Frontiers.csv`](EX/Pokemon-Dragon-Frontiers.csv) |
| [Power Keepers](https://pokemon.tradingcarddex.com/sets/power-keepers-card-list) | 108 | [`EX/Pokemon-Power-Keepers.csv`](EX/Pokemon-Power-Keepers.csv) |

### NP (1 set)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Nintendo Black Star Promos](https://pokemon.tradingcarddex.com/sets/nintendo-black-star-promos-card-list) | 40 | [`NP/Pokemon-Nintendo-Black-Star-Promos.csv`](NP/Pokemon-Nintendo-Black-Star-Promos.csv) |

### POP (9 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [POP Series 1](https://pokemon.tradingcarddex.com/sets/pop-series-1-card-list) | 17 | [`POP/Pokemon-POP-Series-1.csv`](POP/Pokemon-POP-Series-1.csv) |
| [POP Series 2](https://pokemon.tradingcarddex.com/sets/pop-series-2-card-list) | 17 | [`POP/Pokemon-POP-Series-2.csv`](POP/Pokemon-POP-Series-2.csv) |
| [POP Series 3](https://pokemon.tradingcarddex.com/sets/pop-series-3-card-list) | 17 | [`POP/Pokemon-POP-Series-3.csv`](POP/Pokemon-POP-Series-3.csv) |
| [POP Series 4](https://pokemon.tradingcarddex.com/sets/pop-series-4-card-list) | 17 | [`POP/Pokemon-POP-Series-4.csv`](POP/Pokemon-POP-Series-4.csv) |
| [POP Series 5](https://pokemon.tradingcarddex.com/sets/pop-series-5-card-list) | 17 | [`POP/Pokemon-POP-Series-5.csv`](POP/Pokemon-POP-Series-5.csv) |
| [POP Series 6](https://pokemon.tradingcarddex.com/sets/pop-series-6-card-list) | 17 | [`POP/Pokemon-POP-Series-6.csv`](POP/Pokemon-POP-Series-6.csv) |
| [POP Series 7](https://pokemon.tradingcarddex.com/sets/pop-series-7-card-list) | 17 | [`POP/Pokemon-POP-Series-7.csv`](POP/Pokemon-POP-Series-7.csv) |
| [POP Series 8](https://pokemon.tradingcarddex.com/sets/pop-series-8-card-list) | 17 | [`POP/Pokemon-POP-Series-8.csv`](POP/Pokemon-POP-Series-8.csv) |
| [POP Series 9](https://pokemon.tradingcarddex.com/sets/pop-series-9-card-list) | 17 | [`POP/Pokemon-POP-Series-9.csv`](POP/Pokemon-POP-Series-9.csv) |

### Diamond & Pearl (8 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Diamond & Pearl](https://pokemon.tradingcarddex.com/sets/diamond-and-pearl-card-list) | 130 | [`Diamond & Pearl/Pokemon-Diamond-and-Pearl.csv`](Diamond%20%26%20Pearl/Pokemon-Diamond-and-Pearl.csv) |
| [DP Black Star Promos](https://pokemon.tradingcarddex.com/sets/dp-black-star-promos-card-list) | 56 | [`Diamond & Pearl/Pokemon-DP-Black-Star-Promos.csv`](Diamond%20%26%20Pearl/Pokemon-DP-Black-Star-Promos.csv) |
| [Mysterious Treasures](https://pokemon.tradingcarddex.com/sets/mysterious-treasures-card-list) | 124 | [`Diamond & Pearl/Pokemon-Mysterious-Treasures.csv`](Diamond%20%26%20Pearl/Pokemon-Mysterious-Treasures.csv) |
| [Secret Wonders](https://pokemon.tradingcarddex.com/sets/secret-wonders-card-list) | 132 | [`Diamond & Pearl/Pokemon-Secret-Wonders.csv`](Diamond%20%26%20Pearl/Pokemon-Secret-Wonders.csv) |
| [Great Encounters](https://pokemon.tradingcarddex.com/sets/great-encounters-card-list) | 106 | [`Diamond & Pearl/Pokemon-Great-Encounters.csv`](Diamond%20%26%20Pearl/Pokemon-Great-Encounters.csv) |
| [Majestic Dawn](https://pokemon.tradingcarddex.com/sets/majestic-dawn-card-list) | 100 | [`Diamond & Pearl/Pokemon-Majestic-Dawn.csv`](Diamond%20%26%20Pearl/Pokemon-Majestic-Dawn.csv) |
| [Legends Awakened](https://pokemon.tradingcarddex.com/sets/legends-awakened-card-list) | 146 | [`Diamond & Pearl/Pokemon-Legends-Awakened.csv`](Diamond%20%26%20Pearl/Pokemon-Legends-Awakened.csv) |
| [Stormfront](https://pokemon.tradingcarddex.com/sets/stormfront-card-list) | 106 | [`Diamond & Pearl/Pokemon-Stormfront.csv`](Diamond%20%26%20Pearl/Pokemon-Stormfront.csv) |

### Platinum (4 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Platinum](https://pokemon.tradingcarddex.com/sets/platinum-card-list) | 133 | [`Platinum/Pokemon-Platinum.csv`](Platinum/Pokemon-Platinum.csv) |
| [Rising Rivals](https://pokemon.tradingcarddex.com/sets/rising-rivals-card-list) | 120 | [`Platinum/Pokemon-Rising-Rivals.csv`](Platinum/Pokemon-Rising-Rivals.csv) |
| [Supreme Victors](https://pokemon.tradingcarddex.com/sets/supreme-victors-card-list) | 153 | [`Platinum/Pokemon-Supreme-Victors.csv`](Platinum/Pokemon-Supreme-Victors.csv) |
| [Arceus](https://pokemon.tradingcarddex.com/sets/arceus-card-list) | 111 | [`Platinum/Pokemon-Arceus.csv`](Platinum/Pokemon-Arceus.csv) |

### HeartGold & SoulSilver (6 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [HeartGold & SoulSilver](https://pokemon.tradingcarddex.com/sets/heartgold-and-soulsilver-card-list) | 124 | [`HeartGold & SoulSilver/Pokemon-HeartGold-and-SoulSilver.csv`](HeartGold%20%26%20SoulSilver/Pokemon-HeartGold-and-SoulSilver.csv) |
| [HGSS Black Star Promos](https://pokemon.tradingcarddex.com/sets/hgss-black-star-promos-card-list) | 25 | [`HeartGold & SoulSilver/Pokemon-HGSS-Black-Star-Promos.csv`](HeartGold%20%26%20SoulSilver/Pokemon-HGSS-Black-Star-Promos.csv) |
| [HS—Unleashed](https://pokemon.tradingcarddex.com/sets/hs—unleashed-card-list) | 96 | [`HeartGold & SoulSilver/Pokemon-HSUnleashed.csv`](HeartGold%20%26%20SoulSilver/Pokemon-HSUnleashed.csv) |
| [HS—Undaunted](https://pokemon.tradingcarddex.com/sets/hs—undaunted-card-list) | 91 | [`HeartGold & SoulSilver/Pokemon-HSUndaunted.csv`](HeartGold%20%26%20SoulSilver/Pokemon-HSUndaunted.csv) |
| [HS—Triumphant](https://pokemon.tradingcarddex.com/sets/hs—triumphant-card-list) | 103 | [`HeartGold & SoulSilver/Pokemon-HSTriumphant.csv`](HeartGold%20%26%20SoulSilver/Pokemon-HSTriumphant.csv) |
| [Call of Legends](https://pokemon.tradingcarddex.com/sets/call-of-legends-card-list) | 106 | [`HeartGold & SoulSilver/Pokemon-Call-of-Legends.csv`](HeartGold%20%26%20SoulSilver/Pokemon-Call-of-Legends.csv) |

### Black & White (13 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [BW Black Star Promos](https://pokemon.tradingcarddex.com/sets/bw-black-star-promos-card-list) | 101 | [`Black & White/Pokemon-BW-Black-Star-Promos.csv`](Black%20%26%20White/Pokemon-BW-Black-Star-Promos.csv) |
| [Black & White](https://pokemon.tradingcarddex.com/sets/black-and-white-card-list) | 115 | [`Black & White/Pokemon-Black-and-White.csv`](Black%20%26%20White/Pokemon-Black-and-White.csv) |
| [Emerging Powers](https://pokemon.tradingcarddex.com/sets/emerging-powers-card-list) | 98 | [`Black & White/Pokemon-Emerging-Powers.csv`](Black%20%26%20White/Pokemon-Emerging-Powers.csv) |
| [Noble Victories](https://pokemon.tradingcarddex.com/sets/noble-victories-card-list) | 102 | [`Black & White/Pokemon-Noble-Victories.csv`](Black%20%26%20White/Pokemon-Noble-Victories.csv) |
| [Next Destinies](https://pokemon.tradingcarddex.com/sets/next-destinies-card-list) | 103 | [`Black & White/Pokemon-Next-Destinies.csv`](Black%20%26%20White/Pokemon-Next-Destinies.csv) |
| [Dark Explorers](https://pokemon.tradingcarddex.com/sets/dark-explorers-card-list) | 111 | [`Black & White/Pokemon-Dark-Explorers.csv`](Black%20%26%20White/Pokemon-Dark-Explorers.csv) |
| [Dragons Exalted](https://pokemon.tradingcarddex.com/sets/dragons-exalted-card-list) | 128 | [`Black & White/Pokemon-Dragons-Exalted.csv`](Black%20%26%20White/Pokemon-Dragons-Exalted.csv) |
| [Dragon Vault](https://pokemon.tradingcarddex.com/sets/dragon-vault-card-list) | 21 | [`Black & White/Pokemon-Dragon-Vault.csv`](Black%20%26%20White/Pokemon-Dragon-Vault.csv) |
| [Boundaries Crossed](https://pokemon.tradingcarddex.com/sets/boundaries-crossed-card-list) | 153 | [`Black & White/Pokemon-Boundaries-Crossed.csv`](Black%20%26%20White/Pokemon-Boundaries-Crossed.csv) |
| [Plasma Storm](https://pokemon.tradingcarddex.com/sets/plasma-storm-card-list) | 138 | [`Black & White/Pokemon-Plasma-Storm.csv`](Black%20%26%20White/Pokemon-Plasma-Storm.csv) |
| [Plasma Freeze](https://pokemon.tradingcarddex.com/sets/plasma-freeze-card-list) | 122 | [`Black & White/Pokemon-Plasma-Freeze.csv`](Black%20%26%20White/Pokemon-Plasma-Freeze.csv) |
| [Plasma Blast](https://pokemon.tradingcarddex.com/sets/plasma-blast-card-list) | 105 | [`Black & White/Pokemon-Plasma-Blast.csv`](Black%20%26%20White/Pokemon-Plasma-Blast.csv) |
| [Legendary Treasures](https://pokemon.tradingcarddex.com/sets/legendary-treasures-card-list) | 140 | [`Black & White/Pokemon-Legendary-Treasures.csv`](Black%20%26%20White/Pokemon-Legendary-Treasures.csv) |

### XY (16 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [XY Black Star Promos](https://pokemon.tradingcarddex.com/sets/xy-black-star-promos-card-list) | 216 | [`XY/Pokemon-XY-Black-Star-Promos.csv`](XY/Pokemon-XY-Black-Star-Promos.csv) |
| [Kalos Starter Set](https://pokemon.tradingcarddex.com/sets/kalos-starter-set-card-list) | 39 | [`XY/Pokemon-Kalos-Starter-Set.csv`](XY/Pokemon-Kalos-Starter-Set.csv) |
| [XY](https://pokemon.tradingcarddex.com/sets/xy-card-list) | 146 | [`XY/Pokemon-XY.csv`](XY/Pokemon-XY.csv) |
| [Flashfire](https://pokemon.tradingcarddex.com/sets/flashfire-card-list) | 110 | [`XY/Pokemon-Flashfire.csv`](XY/Pokemon-Flashfire.csv) |
| [Furious Fists](https://pokemon.tradingcarddex.com/sets/furious-fists-card-list) | 114 | [`XY/Pokemon-Furious-Fists.csv`](XY/Pokemon-Furious-Fists.csv) |
| [Phantom Forces](https://pokemon.tradingcarddex.com/sets/phantom-forces-card-list) | 124 | [`XY/Pokemon-Phantom-Forces.csv`](XY/Pokemon-Phantom-Forces.csv) |
| [Primal Clash](https://pokemon.tradingcarddex.com/sets/primal-clash-card-list) | 164 | [`XY/Pokemon-Primal-Clash.csv`](XY/Pokemon-Primal-Clash.csv) |
| [Double Crisis](https://pokemon.tradingcarddex.com/sets/double-crisis-card-list) | 34 | [`XY/Pokemon-Double-Crisis.csv`](XY/Pokemon-Double-Crisis.csv) |
| [Roaring Skies](https://pokemon.tradingcarddex.com/sets/roaring-skies-card-list) | 112 | [`XY/Pokemon-Roaring-Skies.csv`](XY/Pokemon-Roaring-Skies.csv) |
| [Ancient Origins](https://pokemon.tradingcarddex.com/sets/ancient-origins-card-list) | 101 | [`XY/Pokemon-Ancient-Origins.csv`](XY/Pokemon-Ancient-Origins.csv) |
| [BREAKthrough](https://pokemon.tradingcarddex.com/sets/breakthrough-card-list) | 165 | [`XY/Pokemon-BREAKthrough.csv`](XY/Pokemon-BREAKthrough.csv) |
| [BREAKpoint](https://pokemon.tradingcarddex.com/sets/breakpoint-card-list) | 126 | [`XY/Pokemon-BREAKpoint.csv`](XY/Pokemon-BREAKpoint.csv) |
| [Generations](https://pokemon.tradingcarddex.com/sets/generations-card-list) | 117 | [`XY/Pokemon-Generations.csv`](XY/Pokemon-Generations.csv) |
| [Fates Collide](https://pokemon.tradingcarddex.com/sets/fates-collide-card-list) | 129 | [`XY/Pokemon-Fates-Collide.csv`](XY/Pokemon-Fates-Collide.csv) |
| [Steam Siege](https://pokemon.tradingcarddex.com/sets/steam-siege-card-list) | 116 | [`XY/Pokemon-Steam-Siege.csv`](XY/Pokemon-Steam-Siege.csv) |
| [Evolutions](https://pokemon.tradingcarddex.com/sets/evolutions-card-list) | 113 | [`XY/Pokemon-Evolutions.csv`](XY/Pokemon-Evolutions.csv) |

### Sun & Moon (18 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Sun & Moon](https://pokemon.tradingcarddex.com/sets/sun-and-moon-card-list) | 173 | [`Sun & Moon/Pokemon-Sun-and-Moon.csv`](Sun%20%26%20Moon/Pokemon-Sun-and-Moon.csv) |
| [SM Black Star Promos](https://pokemon.tradingcarddex.com/sets/sm-black-star-promos-card-list) | 251 | [`Sun & Moon/Pokemon-SM-Black-Star-Promos.csv`](Sun%20%26%20Moon/Pokemon-SM-Black-Star-Promos.csv) |
| [Guardians Rising](https://pokemon.tradingcarddex.com/sets/guardians-rising-card-list) | 180 | [`Sun & Moon/Pokemon-Guardians-Rising.csv`](Sun%20%26%20Moon/Pokemon-Guardians-Rising.csv) |
| [Burning Shadows](https://pokemon.tradingcarddex.com/sets/burning-shadows-card-list) | 177 | [`Sun & Moon/Pokemon-Burning-Shadows.csv`](Sun%20%26%20Moon/Pokemon-Burning-Shadows.csv) |
| [Shining Legends](https://pokemon.tradingcarddex.com/sets/shining-legends-card-list) | 81 | [`Sun & Moon/Pokemon-Shining-Legends.csv`](Sun%20%26%20Moon/Pokemon-Shining-Legends.csv) |
| [Crimson Invasion](https://pokemon.tradingcarddex.com/sets/crimson-invasion-card-list) | 126 | [`Sun & Moon/Pokemon-Crimson-Invasion.csv`](Sun%20%26%20Moon/Pokemon-Crimson-Invasion.csv) |
| [Ultra Prism](https://pokemon.tradingcarddex.com/sets/ultra-prism-card-list) | 178 | [`Sun & Moon/Pokemon-Ultra-Prism.csv`](Sun%20%26%20Moon/Pokemon-Ultra-Prism.csv) |
| [Forbidden Light](https://pokemon.tradingcarddex.com/sets/forbidden-light-card-list) | 150 | [`Sun & Moon/Pokemon-Forbidden-Light.csv`](Sun%20%26%20Moon/Pokemon-Forbidden-Light.csv) |
| [Celestial Storm](https://pokemon.tradingcarddex.com/sets/celestial-storm-card-list) | 187 | [`Sun & Moon/Pokemon-Celestial-Storm.csv`](Sun%20%26%20Moon/Pokemon-Celestial-Storm.csv) |
| [Dragon Majesty](https://pokemon.tradingcarddex.com/sets/dragon-majesty-card-list) | 80 | [`Sun & Moon/Pokemon-Dragon-Majesty.csv`](Sun%20%26%20Moon/Pokemon-Dragon-Majesty.csv) |
| [Lost Thunder](https://pokemon.tradingcarddex.com/sets/lost-thunder-card-list) | 240 | [`Sun & Moon/Pokemon-Lost-Thunder.csv`](Sun%20%26%20Moon/Pokemon-Lost-Thunder.csv) |
| [Team Up](https://pokemon.tradingcarddex.com/sets/team-up-card-list) | 198 | [`Sun & Moon/Pokemon-Team-Up.csv`](Sun%20%26%20Moon/Pokemon-Team-Up.csv) |
| [Detective Pikachu](https://pokemon.tradingcarddex.com/sets/detective-pikachu-card-list) | 18 | [`Sun & Moon/Pokemon-Detective-Pikachu.csv`](Sun%20%26%20Moon/Pokemon-Detective-Pikachu.csv) |
| [Unbroken Bonds](https://pokemon.tradingcarddex.com/sets/unbroken-bonds-card-list) | 238 | [`Sun & Moon/Pokemon-Unbroken-Bonds.csv`](Sun%20%26%20Moon/Pokemon-Unbroken-Bonds.csv) |
| [Unified Minds](https://pokemon.tradingcarddex.com/sets/unified-minds-card-list) | 261 | [`Sun & Moon/Pokemon-Unified-Minds.csv`](Sun%20%26%20Moon/Pokemon-Unified-Minds.csv) |
| [Hidden Fates](https://pokemon.tradingcarddex.com/sets/hidden-fates-card-list) | 69 | [`Sun & Moon/Pokemon-Hidden-Fates.csv`](Sun%20%26%20Moon/Pokemon-Hidden-Fates.csv) |
| [Hidden Fates Shiny Vault](https://pokemon.tradingcarddex.com/sets/hidden-fates-shiny-vault-card-list) | 94 | [`Sun & Moon/Pokemon-Hidden-Fates-Shiny-Vault.csv`](Sun%20%26%20Moon/Pokemon-Hidden-Fates-Shiny-Vault.csv) |
| [Cosmic Eclipse](https://pokemon.tradingcarddex.com/sets/cosmic-eclipse-card-list) | 272 | [`Sun & Moon/Pokemon-Cosmic-Eclipse.csv`](Sun%20%26%20Moon/Pokemon-Cosmic-Eclipse.csv) |

### Sword & Shield (25 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [SWSH Black Star Promos](https://pokemon.tradingcarddex.com/sets/swsh-black-star-promos-card-list) | 304 | [`Sword & Shield/Pokemon-SWSH-Black-Star-Promos.csv`](Sword%20%26%20Shield/Pokemon-SWSH-Black-Star-Promos.csv) |
| [Sword & Shield](https://pokemon.tradingcarddex.com/sets/sword-and-shield-card-list) | 216 | [`Sword & Shield/Pokemon-Sword-and-Shield.csv`](Sword%20%26%20Shield/Pokemon-Sword-and-Shield.csv) |
| [Rebel Clash](https://pokemon.tradingcarddex.com/sets/rebel-clash-card-list) | 209 | [`Sword & Shield/Pokemon-Rebel-Clash.csv`](Sword%20%26%20Shield/Pokemon-Rebel-Clash.csv) |
| [Darkness Ablaze](https://pokemon.tradingcarddex.com/sets/darkness-ablaze-card-list) | 201 | [`Sword & Shield/Pokemon-Darkness-Ablaze.csv`](Sword%20%26%20Shield/Pokemon-Darkness-Ablaze.csv) |
| [Champion's Path](https://pokemon.tradingcarddex.com/sets/champions-path-card-list) | 80 | [`Sword & Shield/Pokemon-Champions-Path.csv`](Sword%20%26%20Shield/Pokemon-Champions-Path.csv) |
| [Vivid Voltage](https://pokemon.tradingcarddex.com/sets/vivid-voltage-card-list) | 203 | [`Sword & Shield/Pokemon-Vivid-Voltage.csv`](Sword%20%26%20Shield/Pokemon-Vivid-Voltage.csv) |
| [Shining Fates](https://pokemon.tradingcarddex.com/sets/shining-fates-card-list) | 73 | [`Sword & Shield/Pokemon-Shining-Fates.csv`](Sword%20%26%20Shield/Pokemon-Shining-Fates.csv) |
| [Shining Fates Shiny Vault](https://pokemon.tradingcarddex.com/sets/shining-fates-shiny-vault-card-list) | 122 | [`Sword & Shield/Pokemon-Shining-Fates-Shiny-Vault.csv`](Sword%20%26%20Shield/Pokemon-Shining-Fates-Shiny-Vault.csv) |
| [Battle Styles](https://pokemon.tradingcarddex.com/sets/battle-styles-card-list) | 183 | [`Sword & Shield/Pokemon-Battle-Styles.csv`](Sword%20%26%20Shield/Pokemon-Battle-Styles.csv) |
| [Chilling Reign](https://pokemon.tradingcarddex.com/sets/chilling-reign-card-list) | 233 | [`Sword & Shield/Pokemon-Chilling-Reign.csv`](Sword%20%26%20Shield/Pokemon-Chilling-Reign.csv) |
| [Evolving Skies](https://pokemon.tradingcarddex.com/sets/evolving-skies-card-list) | 237 | [`Sword & Shield/Pokemon-Evolving-Skies.csv`](Sword%20%26%20Shield/Pokemon-Evolving-Skies.csv) |
| [Celebrations](https://pokemon.tradingcarddex.com/sets/celebrations-card-list) | 25 | [`Sword & Shield/Pokemon-Celebrations.csv`](Sword%20%26%20Shield/Pokemon-Celebrations.csv) |
| [Celebrations: Classic Collection](https://pokemon.tradingcarddex.com/sets/celebrations-classic-collection-card-list) | 25 | [`Sword & Shield/Pokemon-Celebrations-Classic-Collection.csv`](Sword%20%26%20Shield/Pokemon-Celebrations-Classic-Collection.csv) |
| [Fusion Strike](https://pokemon.tradingcarddex.com/sets/fusion-strike-card-list) | 284 | [`Sword & Shield/Pokemon-Fusion-Strike.csv`](Sword%20%26%20Shield/Pokemon-Fusion-Strike.csv) |
| [Brilliant Stars](https://pokemon.tradingcarddex.com/sets/brilliant-stars-card-list) | 186 | [`Sword & Shield/Pokemon-Brilliant-Stars.csv`](Sword%20%26%20Shield/Pokemon-Brilliant-Stars.csv) |
| [Brilliant Stars Trainer Gallery](https://pokemon.tradingcarddex.com/sets/brilliant-stars-trainer-gallery-card-list) | 30 | [`Sword & Shield/Pokemon-Brilliant-Stars-Trainer-Gallery.csv`](Sword%20%26%20Shield/Pokemon-Brilliant-Stars-Trainer-Gallery.csv) |
| [Astral Radiance](https://pokemon.tradingcarddex.com/sets/astral-radiance-card-list) | 216 | [`Sword & Shield/Pokemon-Astral-Radiance.csv`](Sword%20%26%20Shield/Pokemon-Astral-Radiance.csv) |
| [Astral Radiance Trainer Gallery](https://pokemon.tradingcarddex.com/sets/astral-radiance-trainer-gallery-card-list) | 30 | [`Sword & Shield/Pokemon-Astral-Radiance-Trainer-Gallery.csv`](Sword%20%26%20Shield/Pokemon-Astral-Radiance-Trainer-Gallery.csv) |
| [Pokémon GO](https://pokemon.tradingcarddex.com/sets/pokémon-go-card-list) | 88 | [`Sword & Shield/Pokemon-GO.csv`](Sword%20%26%20Shield/Pokemon-GO.csv) |
| [Lost Origin](https://pokemon.tradingcarddex.com/sets/lost-origin-card-list) | 217 | [`Sword & Shield/Pokemon-Lost-Origin.csv`](Sword%20%26%20Shield/Pokemon-Lost-Origin.csv) |
| [Lost Origin Trainer Gallery](https://pokemon.tradingcarddex.com/sets/lost-origin-trainer-gallery-card-list) | 30 | [`Sword & Shield/Pokemon-Lost-Origin-Trainer-Gallery.csv`](Sword%20%26%20Shield/Pokemon-Lost-Origin-Trainer-Gallery.csv) |
| [Silver Tempest](https://pokemon.tradingcarddex.com/sets/silver-tempest-card-list) | 215 | [`Sword & Shield/Pokemon-Silver-Tempest.csv`](Sword%20%26%20Shield/Pokemon-Silver-Tempest.csv) |
| [Silver Tempest Trainer Gallery](https://pokemon.tradingcarddex.com/sets/silver-tempest-trainer-gallery-card-list) | 30 | [`Sword & Shield/Pokemon-Silver-Tempest-Trainer-Gallery.csv`](Sword%20%26%20Shield/Pokemon-Silver-Tempest-Trainer-Gallery.csv) |
| [Crown Zenith](https://pokemon.tradingcarddex.com/sets/crown-zenith-card-list) | 160 | [`Sword & Shield/Pokemon-Crown-Zenith.csv`](Sword%20%26%20Shield/Pokemon-Crown-Zenith.csv) |
| [Crown Zenith Galarian Gallery](https://pokemon.tradingcarddex.com/sets/crown-zenith-galarian-gallery-card-list) | 70 | [`Sword & Shield/Pokemon-Crown-Zenith-Galarian-Gallery.csv`](Sword%20%26%20Shield/Pokemon-Crown-Zenith-Galarian-Gallery.csv) |

### Scarlet & Violet (18 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Scarlet & Violet Black Star Promos](https://pokemon.tradingcarddex.com/sets/scarlet-and-violet-black-star-promos-card-list) | 165 | [`Scarlet & Violet/Pokemon-Scarlet-and-Violet-Black-Star-Promos.csv`](Scarlet%20%26%20Violet/Pokemon-Scarlet-and-Violet-Black-Star-Promos.csv) |
| [Scarlet & Violet](https://pokemon.tradingcarddex.com/sets/scarlet-and-violet-card-list) | 258 | [`Scarlet & Violet/Pokemon-Scarlet-and-Violet.csv`](Scarlet%20%26%20Violet/Pokemon-Scarlet-and-Violet.csv) |
| [Scarlet & Violet Energies](https://pokemon.tradingcarddex.com/sets/scarlet-and-violet-energies-card-list) | 16 | [`Scarlet & Violet/Pokemon-Scarlet-and-Violet-Energies.csv`](Scarlet%20%26%20Violet/Pokemon-Scarlet-and-Violet-Energies.csv) |
| [Paldea Evolved](https://pokemon.tradingcarddex.com/sets/paldea-evolved-card-list) | 279 | [`Scarlet & Violet/Pokemon-Paldea-Evolved.csv`](Scarlet%20%26%20Violet/Pokemon-Paldea-Evolved.csv) |
| [Obsidian Flames](https://pokemon.tradingcarddex.com/sets/obsidian-flames-card-list) | 230 | [`Scarlet & Violet/Pokemon-Obsidian-Flames.csv`](Scarlet%20%26%20Violet/Pokemon-Obsidian-Flames.csv) |
| [151](https://pokemon.tradingcarddex.com/sets/151-card-list) | 207 | [`Scarlet & Violet/Pokemon-151.csv`](Scarlet%20%26%20Violet/Pokemon-151.csv) |
| [Paradox Rift](https://pokemon.tradingcarddex.com/sets/paradox-rift-card-list) | 266 | [`Scarlet & Violet/Pokemon-Paradox-Rift.csv`](Scarlet%20%26%20Violet/Pokemon-Paradox-Rift.csv) |
| [Paldean Fates](https://pokemon.tradingcarddex.com/sets/paldean-fates-card-list) | 245 | [`Scarlet & Violet/Pokemon-Paldean-Fates.csv`](Scarlet%20%26%20Violet/Pokemon-Paldean-Fates.csv) |
| [Temporal Forces](https://pokemon.tradingcarddex.com/sets/temporal-forces-card-list) | 218 | [`Scarlet & Violet/Pokemon-Temporal-Forces.csv`](Scarlet%20%26%20Violet/Pokemon-Temporal-Forces.csv) |
| [Twilight Masquerade](https://pokemon.tradingcarddex.com/sets/twilight-masquerade-card-list) | 226 | [`Scarlet & Violet/Pokemon-Twilight-Masquerade.csv`](Scarlet%20%26%20Violet/Pokemon-Twilight-Masquerade.csv) |
| [Shrouded Fable](https://pokemon.tradingcarddex.com/sets/shrouded-fable-card-list) | 99 | [`Scarlet & Violet/Pokemon-Shrouded-Fable.csv`](Scarlet%20%26%20Violet/Pokemon-Shrouded-Fable.csv) |
| [Stellar Crown](https://pokemon.tradingcarddex.com/sets/stellar-crown-card-list) | 175 | [`Scarlet & Violet/Pokemon-Stellar-Crown.csv`](Scarlet%20%26%20Violet/Pokemon-Stellar-Crown.csv) |
| [Surging Sparks](https://pokemon.tradingcarddex.com/sets/surging-sparks-card-list) | 252 | [`Scarlet & Violet/Pokemon-Surging-Sparks.csv`](Scarlet%20%26%20Violet/Pokemon-Surging-Sparks.csv) |
| [Prismatic Evolutions](https://pokemon.tradingcarddex.com/sets/prismatic-evolutions-card-list) | 180 | [`Scarlet & Violet/Pokemon-Prismatic-Evolutions.csv`](Scarlet%20%26%20Violet/Pokemon-Prismatic-Evolutions.csv) |
| [Journey Together](https://pokemon.tradingcarddex.com/sets/journey-together-card-list) | 190 | [`Scarlet & Violet/Pokemon-Journey-Together.csv`](Scarlet%20%26%20Violet/Pokemon-Journey-Together.csv) |
| [Destined Rivals](https://pokemon.tradingcarddex.com/sets/destined-rivals-card-list) | 244 | [`Scarlet & Violet/Pokemon-Destined-Rivals.csv`](Scarlet%20%26%20Violet/Pokemon-Destined-Rivals.csv) |
| [White Flare](https://pokemon.tradingcarddex.com/sets/white-flare-card-list) | 173 | [`Scarlet & Violet/Pokemon-White-Flare.csv`](Scarlet%20%26%20Violet/Pokemon-White-Flare.csv) |
| [Black Bolt](https://pokemon.tradingcarddex.com/sets/black-bolt-card-list) | 172 | [`Scarlet & Violet/Pokemon-Black-Bolt.csv`](Scarlet%20%26%20Violet/Pokemon-Black-Bolt.csv) |

### Mega Evolution (8 sets)

| Set Name | Cards | CSV File |
|---|---:|---|
| [Mega Evolution](https://pokemon.tradingcarddex.com/sets/mega-evolution-card-list) | 188 | [`Mega Evolution/Pokemon-Mega-Evolution.csv`](Mega%20Evolution/Pokemon-Mega-Evolution.csv) |
| [Phantasmal Flames](https://pokemon.tradingcarddex.com/sets/phantasmal-flames-card-list) | 130 | [`Mega Evolution/Pokemon-Phantasmal-Flames.csv`](Mega%20Evolution/Pokemon-Phantasmal-Flames.csv) |
| [Ascended Heroes](https://pokemon.tradingcarddex.com/sets/ascended-heroes-card-list) | 295 | [`Mega Evolution/Pokemon-Ascended-Heroes.csv`](Mega%20Evolution/Pokemon-Ascended-Heroes.csv) |
| [Perfect Order](https://pokemon.tradingcarddex.com/sets/perfect-order-card-list) | 124 | [`Mega Evolution/Pokemon-Perfect-Order.csv`](Mega%20Evolution/Pokemon-Perfect-Order.csv) |
| [Chaos Rising](https://pokemon.tradingcarddex.com/sets/chaos-rising-card-list) | 122 | [`Mega Evolution/Pokemon-Chaos-Rising.csv`](Mega%20Evolution/Pokemon-Chaos-Rising.csv) |
| [Pitch Black](https://pokemon.tradingcarddex.com/sets/pitch-black-card-list) | 120 | [`Mega Evolution/Pokemon-Pitch-Black.csv`](Mega%20Evolution/Pokemon-Pitch-Black.csv) |
| [30th Celebration](https://pokemon.tradingcarddex.com/sets/30th-celebration-card-list) | 161 | [`Mega Evolution/Pokemon-30th-Celebration.csv`](Mega%20Evolution/Pokemon-30th-Celebration.csv) |
| [Delta Reign](https://pokemon.tradingcarddex.com/sets/delta-reign-card-list) | 141 | [`Mega Evolution/Pokemon-Delta-Reign.csv`](Mega%20Evolution/Pokemon-Delta-Reign.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
