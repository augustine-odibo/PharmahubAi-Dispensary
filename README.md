# 💊 PharmaHub — AI Dispensary

**A gamified community pharmacy that checks your cart for unsafe medicine combinations before you check out.**

PharmaHub is a pharmacy shopping experience built around medicine safety for Nigerian households. Its **Smart Cart Safety Scanner** catches double paracetamol and missing prescriptions. A keyword-based **AI Pharmacist** gives first-line guidance on fever, malaria, colds, childhood diarrhoea and blood pressure. A **rewards layer** (XP, levels, streaks, daily quests, a quiz, a prize wheel and badges) encourages safe habits.

This repository contains the same app in three forms:

| Folder | What it is | Run it with |
|---|---|---|
| [`web/`](web/) | The original HTML/CSS/JS web app | Any browser |
| [`python/`](python/) | Python port: a reusable engine plus an interactive console app | Python 3.8+ |
| [`scilab/`](scilab/) | Scilab port: the same engine and console app | Scilab 6.1+ / 2023+ |

All three versions share the same catalogue, safety rules, guidance cards, quiz and game rules.

> ⚠️ **Disclaimer:** PharmaHub is an educational demo, not a medical device. Its guidance is general health information, not a diagnosis or a prescription. Always speak to a licensed pharmacist or doctor.

---

## ✨ Features

- **🛒 Dispensary:** 18 products in 7 categories (Pain & Fever, Malaria, Cough & Cold, Stomach, Vitamins, First Aid, Prescription), with search and category filters.
- **🛡️ Smart Cart Safety Scanner**
  - **Double paracetamol alert:** blocks checkout when two items contain paracetamol (for example Paracetamol tablets plus Cold & Flu sachets). A one-step **fix** removes the duplicate.
  - **Prescription check:** Rx-only items (Amoxicillin, Amlodipine, Metformin) need an attached prescription before they can be added or dispatched.
  - **Test before you treat:** buying malaria treatment (ACT) without a rapid test kit triggers a tip to add one.
- **🤖 AI Pharmacist:** matches keywords to guidance cards, each with advice, red-flag warning signs and suggested products.
- **🎯 Daily quests:** check-in, Health IQ quiz, ask the AI 3 times, tick your medicines, read the tip of the day, spin the wheel.
- **🧠 Health IQ quiz:** 5 medicine-safety questions, +20 XP for each correct answer.
- **💊 Medicine tracker:** add your regular medicines and tick them off each day.
- **🎡 Prize wheel and rewards:** one free spin a day; spend PharmaPoints on vouchers (free delivery, ₦500 or ₦1,500 off, a free BP check, a pharmacist consultation).
- **🏅 12 badges, 6 ranks and a leaderboard**
- **💾 Saved progress:** browser `localStorage` (web), a JSON file (Python) or a `.sod` file (Scilab).

---

## 📁 Repository structure

```
pharmahub/
├── README.md
├── LICENSE
├── .gitignore
├── web/                      # Original web app
│   ├── index.html
│   ├── css/styles.css
│   ├── js/data.js            # catalogue, guidance cards, quiz, rewards
│   ├── js/app.js             # app engine and UI
│   ├── js/icons.js
│   └── assets/               # images
├── python/
│   ├── pyproject.toml        # installs the `pharmahub` command
│   ├── requirements-dev.txt
│   ├── pharmahub/
│   │   ├── __init__.py
│   │   ├── __main__.py       # python -m pharmahub
│   │   ├── data.py           # catalogue and game data
│   │   ├── engine.py         # pure logic (no printing), so it can be tested
│   │   └── cli.py            # interactive console app
│   └── tests/test_engine.py  # pytest suite
└── scilab/
    ├── ph_data.sci           # catalogue and game data
    ├── ph_engine.sci         # pure logic functions
    ├── ph_main.sce           # interactive console app
    └── ph_tests.sce          # assert-based tests
```

---

## 🚀 Quick start

### 1. Web app

```bash
cd web
python -m http.server 8000     # or just double-click index.html
# open http://localhost:8000
```

### 2. Python console app

```bash
cd python
python -m pharmahub            # run without installing
# or install the `pharmahub` command:
pip install -e .
pharmahub
pharmahub --reset              # start a fresh profile
pharmahub --save me.json       # choose where progress is saved
```

Run the tests:

```bash
cd python
pip install -r requirements-dev.txt
python -m pytest -q
```

### 3. Scilab console app

From the Scilab console (after `cd` into the `scilab/` folder):

```scilab
exec("ph_main.sce", -1)
```

Or from a terminal:

```bash
cd scilab
scilab-cli -nb -f ph_main.sce
```

Run the tests:

```bash
scilab-cli -nb -quit -f ph_tests.sce     # prints: ALL TESTS PASSED
```

---

## ⌨️ Console commands (Python and Scilab)

| Command | What it does |
|---|---|
| `shop [category or words]` | List products, e.g. `shop malaria`, `shop Vitamins` |
| `info <id>` | Product details and usage note |
| `add <id> [qty]` / `remove <id>` | Add to or remove from the cart |
| `rx <id> <filename>` | Attach a prescription and add an Rx-only item |
| `cart` | View the cart and run the AI safety scan |
| `fix` | Remove the duplicate when a double paracetamol alert shows |
| `checkout [voucher#]` | Place the order, optionally with a voucher |
| `ask <question>` | Ask the AI pharmacist, e.g. `ask my child is stooling` |
| `quests` / `quiz` | Daily quests and the Health IQ quiz |
| `meds`, `med add <name>`, `med tick <#>`, `med del <#>` | Medicine tracker |
| `tip`, `tip next`, `tip read` | Tip of the day |
| `spin` | Daily prize wheel |
| `rewards` / `redeem <reward_id>` | Rewards shop |
| `badges` / `board` / `name <name>` | Badges, leaderboard, set your display name |
| `status` / `help` / `quit` | Profile summary, help, save and exit |

Example session:

```
pharmahub> add para
  » Added Paracetamol 500mg (Pack) to cart
pharmahub> add flu
  » Added Cold & Flu Day Sachets to cart
pharmahub> cart
  ⚠ CRITICAL SAFETY ALERT: Double paracetamol alert
    Paracetamol 500mg (Pack) + Cold & Flu Day Sachets both contain paracetamol. Taking
    them together can harm your liver. Remove one before checking out.
pharmahub> fix
  » Safety conflict resolved!
  » 🏅 BADGE UNLOCKED: Safety Shield — Fix an AI safety alert
```

---

## 🧩 How it works

### Safety scanner

Each product lists its active ingredients or tags (for example `flu → ["paracetamol", "decongestant"]`). Before checkout the scanner runs these rules:

1. **Two or more cart items contain `paracetamol`** → blocking alert. The fix removes the plain paracetamol pack.
2. **An Rx item has no attached prescription** → blocking alert.
3. **`act` is in the cart without `rdt`** → non-blocking tip to add a test kit.

Checkout is refused while any blocking alert is active.

### AI Pharmacist

The question is lower-cased, and the first guidance card whose keyword appears in it is returned:

| Keywords (sample) | Card |
|---|---|
| fever, body pain, headache | Fever & Body Pain Assessment |
| flu sachet, paracetamol, cold, cough | Cold, Flu & Duplication Check |
| malaria, mosquito, typhoid | Malaria vs Typhoid Guidance |
| stool, diarrhoea, child, vomit | Childhood Diarrhoea & Hydration Care |
| bp, blood pressure, hypertension | High Blood Pressure Management |
| *(no match)* | General Safe-Use Guidance |

This is rule-based keyword matching, not a language model. The engine is separated from the interface, so a real model or API can be added later.

### Game rules

| Action | Reward |
|---|---|
| Daily check-in | +10 XP |
| AI Pharmacist question (first 3 each day) | +8 XP each |
| Correct quiz answer | +20 XP |
| First medicine ticked each day | +15 XP |
| Read the tip of the day | +10 XP |
| Place an order | +40 XP, plus 1 PharmaPoint for every ₦100 spent |
| Level up | +25 PharmaPoints |

XP needed to clear each level: 100 → 150 → 220 → 300 → 420 → 580, then +180 per level after that.
Ranks: Health Rookie → Wellness Starter → Safety Scout → Care Guardian → Health Hero → Bio Champion → Bio Legend.

### Engine design

In both ports, the engine never prints anything:

- **Python:** `PharmaHub` methods change `self.state` (a plain dict that saves to JSON) and return a list of event messages.
- **Scilab:** every function has the form `[st, ev] = ph_action(st, D, ...)`. It takes the state struct and the data struct and returns the new state and a column of messages.

So the logic can be tested on its own, and the console interface can be swapped for a GUI, web API or bot without touching the rules.

```python
from pharmahub import PharmaHub

hub = PharmaHub()
hub.add_to_cart("act")
print(hub.analyze_cart_safety()["tips"][0]["title"])   # Test before you treat
card, events = hub.ask_ai("I have fever and body pain")
print(card["title"], events)
```

---

## 🔄 Differences from the web version

- **Day streak:** the web version stores a streak but never increases it. Both ports now count consecutive daily visits and reset after a missed day, so the *On Fire* (3 days) and *Unstoppable* (7 days) badges can be earned.
- **Test First badge:** in the web version, a first order that included a test kit gave only *First Order*. The ports award both badges.
- **Prices:** the Scilab version shows prices as `NGN 1,500` instead of `₦1,500`, because some Scilab consoles cannot display the ₦ sign.

---

## 🛠️ Publishing this repo on GitHub

```bash
cd pharmahub
git init
git add .
git commit -m "PharmaHub: web app + Python and Scilab ports"
git branch -M main
git remote add origin https://github.com/<your-username>/pharmahub.git
git push -u origin main
```

To publish the web app with **GitHub Pages**, go to *Settings → Pages*, choose *Deploy from a branch* with branch `main`, and set the folder to `/ (root)`. The site will then be at `https://<your-username>.github.io/pharmahub/web/`.

---

## 🗺️ Ideas for next steps

- Swap keyword matching for a real language model behind the same `ask_ai` interface
- A full drug-interaction table (for example NSAIDs plus blood-pressure medicines, or antacid timing)
- Reminder notifications for the medicine tracker
- A web API (Flask or FastAPI) on top of the Python engine

## 📄 License

MIT. See [LICENSE](LICENSE).
