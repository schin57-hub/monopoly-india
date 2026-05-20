# Monopoly India 🇮🇳

A web-based version of Monopoly with Indian cities instead of US ones. Mumbai and Hyderabad are the most expensive properties (the blue cards).

## Live demo

→ Play it at: https://schin57-hub.github.io/monopoly-india/

## Features

- **Classic Monopoly board** redesigned with Indian cities
- **1–4 players**: pick how many humans, the rest are AI bots
- **Bot opponents** with simple buying logic
- **Indian-themed cards** (IPL bets, Diwali bonuses, Bangalore traffic fines)
- **Tihar Jail** instead of regular jail
- **Indian Railways** as the railroads (Rajdhani, Vande Bharat, Shatabdi, Duronto)
- **₹ Indian Rupees** as the currency
- **Pure vanilla HTML/CSS/JavaScript** — no frameworks, no build step

## How to play

1. Click "Start Game"
2. Choose how many human players (1–4); bots fill the rest
3. Roll dice, move around the board, buy properties
4. Collect rent from opponents who land on your properties
5. Last player not bankrupt wins

## Property tiers (cheapest → most expensive)

| Color | Cities |
|---|---|
| Brown | Patna, Ranchi |
| Light Blue | Bhopal, Indore, Nagpur |
| Pink | Jaipur, Lucknow, Kanpur |
| Orange | Ahmedabad, Pune, Surat |
| Red | Kolkata, Chennai, Bangalore |
| Yellow | Delhi (CP), Gurgaon, Noida |
| Green | Goa, Bandra, Chennai OMR |
| **Blue (most expensive)** | **Hyderabad, Mumbai** ⭐ |

## Game mechanics included

- Dice rolling with doubles (roll again, 3 in a row → jail)
- Buying properties when you land on them
- Paying rent (doubled if owner has full color group)
- Railroads (rent scales with number owned)
- Utilities (rent based on dice roll)
- Income tax & GST squares
- Chance and Treasury cards
- Tihar Jail (pay ₹500 or roll doubles to escape)
- Bankruptcy → properties released, player out

## Not included (kept simple)

- No houses or hotels
- No mortgages
- No trading between players
- No auctions

## Stack

- HTML + CSS + JavaScript only
- No frameworks, no dependencies, no build step
- Single `index.html` file, deployable anywhere

## Local preview

```bash
# Just open the file
open index.html

# Or run a quick local server
python3 -m http.server 8000
# then visit http://localhost:8000
```
