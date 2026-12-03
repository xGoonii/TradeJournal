# The Trading Journal

A small, private-by-default trading journal for recording screenshots, entry and exit reasoning, realized P&L, and lessons learned. It is a static app: no account, server, or database setup is needed.

## Use it

1. Open [`index.html`](./index.html) in a modern browser, or enable GitHub Pages for this repository and open the Pages URL.
2. Record the date, symbol, side, and realized P&L. Add your entry/exit prices, reasoning, lesson, and screenshot when useful.
3. Review net P&L, win rate, best trade, and the journal milestones as your sample grows.
4. Use **Export backup** to download a JSON backup. **Import backup** restores or merges entries from a backup.

## Privacy and backups

The repository contains only the app source. Trade notes and screenshots are saved in IndexedDB in the browser on the device where you use the app; they are not sent to GitHub or a server. If you use the hosted Pages version, the journal still stays in that browser's local storage. The app resizes screenshots before saving. Export backups regularly, and avoid clearing browser data before exporting.

## What it tracks

- Trade date, symbol, long/short side, entry and exit price
- Realized P&L in dollars (enter the net amount after fees if you want fees reflected)
- Entry thesis, exit reason, post-trade lesson, and an optional screenshot
- Summary statistics and a simple journey through first entry, a 10-trade review point, and a positive-net snapshot

The positive-net milestone is only a snapshot of the trades recorded here, not a promise of future results. Use the journal to assess your decisions and risk management over a meaningful sample.

## Files

- `index.html` - complete responsive app (HTML, CSS, and JavaScript)


