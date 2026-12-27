# 🗄️ Home Backup Steroid

**Know your backup size and restore time before the disk dies.**

Built for photographers, families and home offices: twelve calculators that answer in seconds, plus a local **Devices & backup jobs** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Home Backup Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/home-backup-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Devices & backup jobs board (for example: NAS full backup / Sunday).

## The 12 tools

- **Total data to back up** (GB) — fields: Photos (GB), Videos (GB), Documents (GB)
- **Upload time** (hours) — fields: Data (GB), Upload speed (Mbps)
- **Restore download time** (hours) — fields: Data (GB), Download speed (Mbps)
- **Storage for all copies** (TB) — fields: Data (TB), Copies kept
- **Cloud storage cost** (€/year) — fields: Stored (GB), Price (€/GB/month)
- **Incremental backup window** (minutes) — fields: Changed data (GB), Speed (Mbps)
- **Versioned storage estimate** (GB) — fields: Base data (GB), Daily change (%), Days kept
- **Photo library size** (GB) — fields: Photos, Average size (MB)
- **Video archive size** (GB) — fields: Video hours, GB per hour
- **Chance a drive fails this year** (% at least one) — fields: Drives, Annual failure rate each (%)
- **Recovery point gap** (hours max data loss) — fields: Backups per day
- **Checksum verification time** (minutes) — fields: Data (GB), Read speed (MB/s)

## Honest limits

- A backup you have never restored is a hope, not a backup — test restores, keep an offline/off-site copy, and encrypt sensitive data.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
