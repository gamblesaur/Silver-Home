# Joey Silver's Super Solid Home Calculator

A single-file, no-build-step calculator for the big real-estate money decisions — built as one self-contained `index.html` you can open in any browser or host for free on GitHub Pages.

![Buy vs. Rent screenshot](assets/screenshot-buy-vs-rent.png)

## What's inside

Five tools, one address bar:

- **🏠 Buy vs. Rent** — for homebuyers. Weighs mortgage, taxes, insurance, HOA and maintenance against renting and investing the difference. Stamps a verdict with the net-worth gap after however many years you'd stay.
- **🏘️ Sell vs. Rent Out** — for homeowners. Cap rate, cash-on-cash return and landlord cash flow vs. selling now and investing the proceeds.
- **🔨 Turnover vs. Flip** — repair-cost decision before selling. A light cosmetic refresh vs. a full renovation, comparing net dollars *and* ROI% (they often disagree).
- **📦 Stay vs. Move** — for renters. Lease-renewal bump vs. moving costs and a new rent, with a breakeven-months calculation.
- **🌍 Around the World** — just for fun. A sortable table of 24 cities (Bay Area, major US metros, and a spread of cities worldwide) with typical home price, local mortgage rate, estimated monthly cost to own, typical rent, and price-to-rent ratio — plus auto-generated "your money would buy X months of rent in Y" facts.

![Around the World screenshot](assets/screenshot-around-the-world.png)

Type a city, ZIP, or address in the search bar (try `94110` or `Tokyo`) to restage every calculator around local numbers, or tap **Use my location** for browser geolocation matched to the nearest city in the built-in dataset. Every field is editable — the lookup only sets starting defaults.

The search covers **35 cities** (most major US metros plus a spread of cities worldwide) and degrades gracefully instead of going dead on an unrecognized address: it tries an exact/partial match first, then a nearest-by-ZIP guess for unrecognized ZIP codes, then a typo-tolerant fuzzy match (`"Sanfransisco"` still finds San Francisco), then validates the address for real against the **free US Census Bureau geocoder** (no key required) and maps it to the nearest accurate benchmark city, and only after all of that falls back to a one-click "Use National Average" option.

**What this is not:** parcel-specific data. The Census geocoder confirms an address exists and gives coordinates — it does not return an assessed value, a Zestimate, or a listing price. True parcel-level data requires a licensed feed (ATTOM, Estated, Rentcast, or an MLS data agreement), which this tool intentionally does not scrape from Zillow/Redfin/LoopNet — all three prohibit that in their Terms of Service, and CoStar (LoopNet's parent) has a long history of litigating against scrapers. If you have your own key to one of those providers, the calculator's inputs are still just plain HTML fields — you can always type the real number in by hand.

### Suggested comps, on every page

All five tabs have their own **Suggested comps** table under the results — clickable comparable scenarios modeled off the local benchmark, not live listings:

- **Buy vs. Rent** — Studio / 1BR / 2BR / 3BR price-and-rent comps by typical unit-size premium.
- **Sell vs. Rent Out** — conservative / typical / optimistic achievable-rent scenarios.
- **Turnover vs. Flip** — two tables, one per plan: light-refresh tiers (clean+paint → staging) feeding Plan A, and renovation tiers (kitchen+bath → full gut) feeding Plan B.
- **Stay vs. Move** — nearby rental alternatives at different price points to plug in as "if you move."
- **Around the World** — cities closest in estimated monthly cost to your pinned city, with a one-tap **Pin** to compare against any of them instead.

Tap any row's **Use** (or **Pin**, on the World tab) button and it loads straight into the calculator and recalculates.

## Running it

No installs, no build step, no server required.

- **Locally:** double-click `index.html`, or run a tiny static server (`python3 -m http.server`) and open it in a browser.
- **On GitHub Pages (free hosting):**
  1. Push this repo to GitHub (see below).
  2. In the repo, go to **Settings → Pages**.
  3. Under **Build and deployment**, choose **Deploy from a branch** → branch `main` → folder `/ (root)` → **Save**.
  4. GitHub will publish it at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Publishing this folder to your GitHub

This folder is already an initialized git repo with one commit. To push it up:

```bash
# 1. Create a new, empty repo on github.com/new — don't add a README/license there,
#    to avoid a merge conflict with what's already committed here.

# 2. From inside this folder:
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

If you'd rather start fresh, delete the `.git` folder and run `git init` yourself.

## How the numbers work

US figures are built from public indices — the Zillow Home Value Index and Zumper rent data for specific cities, Redfin/NAR for the national median, and Freddie Mac/Bankrate for the mortgage rate — collected in June 2026. International figures use Numbeo's price-per-square-metre and rent data on a flat 75&nbsp;m² (≈810&nbsp;sq&nbsp;ft) city-centre apartment as a common stand-in, so they'll over- or under-state any specific house. National mortgage-rate averages are from Global Property Guide and vary a lot by lender, credit profile, and residency. Property tax, insurance, and local fees outside the US are simplified or omitted in the "Around the World" tab.

**None of this is financial, tax, or legal advice.** It's a sandbox for comparing your own assumptions — every number in the app is editable, so swap in your real situation.

## Tech

Plain HTML, CSS, and vanilla JavaScript in a single file. No frameworks, no build tools, no dependencies. Fonts (Space Grotesk, IBM Plex Sans, IBM Plex Mono) load from Google Fonts via CDN; everything else runs entirely client-side with no network calls and no data leaving your browser.

## License

MIT — see [LICENSE](LICENSE). Update the data, presets, or styling to taste.
