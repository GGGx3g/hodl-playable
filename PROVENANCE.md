# Provenance & originality record — "Ride the Pump — HODL!"

Purpose: a single, dated record that this YouTube Playables title is an original build — written
from scratch, with zero third-party code, assets, fonts or audio — and how that was verified.
Prepared for the Playables Trust & Safety "Rights and clearances" review (§2.2–2.3, duplicate-content
clause added 2026-08-25). Not legal advice.

## 1. Development history (public, timestamped)

Repository: https://github.com/GGGx3g/hodl-playable (GitHub Pages demo: https://gggx3g.github.io/hodl-playable/)

| Commit | Date | What |
|---|---|---|
| `1796194` | 2026-12-19 | First playable single-file build (Canvas 2D + WebAudio, Playables SDK integration) |
| `993f512` | 2026-12-19 | English default outside YouTube, EN/中文 toggle |
| `aac7960` | 2026-12-19 | 10 technical-analysis hints + TA guide overlay |
| `ff04363` | 2026-12-19 | TA hints redrawn as chalk annotations; win-streak combo with screen-crack effect |
| `82db231` | 2026-12-20 | Rev 2: playtest fixes (label collision system, fairer difficulty, HODL bonus + fee, dump warning, popup lockout) |
| this commit | 2026-12-20 | Title "Ride the Pump — HODL!", this provenance record |

Design spec and decisions: `docs/superpowers/specs/2026-12-19-hodl-playable-design.md` (§9 = Rev 2).
Tests: `tests/ta_harness_test.py`, `tests/chalk_combo_harness_test.py`, `tests/revision2_harness_test.py`
(browser harness, real CDP input), `tests/balance_montecarlo.py` (Python).

## 2. Originality statement

- **Code**: 100 % authored for this project. No game template, no asset-store kit, no copied source.
  One self-contained `index.html` (~55 KB); the only non-code dependency is the YouTube Playables SDK script.
- **Visuals**: every element is drawn procedurally with the Canvas 2D API at run time (candles, chalk
  annotations, HUD, cards, thumbnails/key art). No images, sprites, or icon sets.
- **Audio**: every sound is synthesised at run time with WebAudio oscillators/noise. No samples, no music.
- **Fonts**: the system font stack only (`system-ui, -apple-system, Segoe UI, Roboto, Helvetica Neue, Arial,
  PingFang HK, Microsoft JhengHei, Noto Sans CJK TC/SC`). No web fonts are loaded.
- **Text**: all UI strings original, written in three languages (EN / 繁中 / 简中).
- **Financial terminology** (RSI, MACD, EMA, Bollinger, HH/HL/LH/LL, Resistance/Support, Hammer, Engulfing,
  Golden/Death cross, Head & shoulders) is generic public vocabulary.

## 3. Verification evidence (run on the shipped `index.html`, 2026-12-20)

```
$ grep -o 'https\?://[^"'"'"' )<>]*' index.html | sort | uniq -c
      1 https://www.youtube.com/game_api/v1          ← the only URL in the file (Playables SDK)
$ grep -c -i '<img\|<link\|url(\|base64\|@import\|import(' index.html
0                                                     ← no external asset references
$ grep -n -i -w 'BTC|ETH|XRP|SOL|DOGE|BNB|USDT|bitcoin|ethereum|binance|coinbase|okx|kraken|bybit|robinhood|nasdaq|S&P|tesla|apple|nvidia|microstrategy|TSLA|AAPL|NVDA' index.html
(none)                                                ← no real exchanges, coins, companies or tickers
```

The traded instrument is fictional: a unit-less price series starting at 100.00. No exchange, coin, company,
logo or real price data appears anywhere in the game.

## 4. Genre context — "hold to buy, release to sell" is an established mechanic

The one-button hold/release trading mechanic predates this title and is a genre convention (mechanics are
not ownable; what is protected is code, art, audio and specific expression — all original here). Public
comparables reviewed on 2026-12-20:

| Title | Platform | Mechanic | How this title differs |
|---|---|---|---|
| The Trading Game (Bloomberg, 2015) | web | tap = buy, hold, release = sell | no targets, no lives, real historical data |
| Rainmaker: Ultimate Trading (2016) | iOS/Android | tap-and-hold buy, release sell, real company data | educational, real stock names |
| Bull Run | Google Play | "tap to buy, release to sell" endless runner | runner genre, candle as character |
| The Great Crypto Trading Game (BitBank, 2026-09) | web | $10 k play money, hold/release, 66 s rounds, real market history | no leverage, liquidation, lives, combo or TA hints |
| Buy the Dip: Stock Market Game | App Store | 45 s days, daily target, combo, margin call, tap-to-buy | tap (not hold), fictional tickers, catalyst teasers |

Distinctive features of this title (none of the above has the set): 10 live technical-analysis hints drawn as
chalk annotations on the chart; HODL hold-time bonus + per-trade fee economy; telegraphed dump warning phase;
combo screen-crack; lives + rewarded revive; EN/繁中/简中.

## 5. Playables catalog check (duplicate-content clause)

Searched the full public Playables catalog (3,281 titles, daily re-count, playables.games, 2026-12-19 count)
on 2026-12-20 for `trading`, `stock`, `crypto`, `hodl`, `invest`, `market`: **no trading, stock-market or
crypto trading game exists on the platform** (matches were only substring hits: train games, "Restock",
"Cryptogram" word puzzles, supermarket tycoons). No substantially identical Playable was found.

## 6. Title and trademark note

- "HODL" is generic cryptocurrency slang (from a 2013 forum typo). USPTO registrations/applications for HODL in
  games — Serial 90618087 (card games): **Abandoned**; Reg. 5450440: **Cancelled (§18)**; Serial 99055292
  "Crypto Hold 'Em (HODL)": **Abandoned 2025-12-05**. Canadian application 2079240: **Abandoned**.
- A finance app named "HODL" (crypto tracker, HODL Media Inc.) exists on app stores — different category
  (financial software) and different trade channel; no game use.
- Decision: the store title leads with the original subtitle **"Ride the Pump"**; "HODL!" is kept only as the
  in-game logo word.

## 7. How to re-verify

```
node --check <extracted inline script>          # syntax
grep -o 'https\?://[^"'"'"' )<>]*' index.html    # expect exactly the SDK URL
grep -c -i '<img\|<link\|url(\|base64\|@import' index.html   # expect 0
unzip -p dist/hodl-playable.zip index.html | md5sum           # must equal md5sum index.html
```
