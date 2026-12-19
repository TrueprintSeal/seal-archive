# TRUEPRINT seal archive

**Weekly SHA-256 fingerprints of TRUEPRINT signals – published so that later changes to a signal can be detected.**

Our bots send signals when a coin shows a measurable moment (new buyers, smart money, a quiet coin waking up) and passes our safety checks.
We want our results to be checkable, not taken on trust. So every signal gets a fingerprint when it is sent,
and the fingerprints of each finished week (Sunday 18:00 UTC to Sunday 18:00 UTC) are added here. Publication can lag behind the end of the week – the commit date of each file shows when it was actually published (for example, week 2026-12-06 was published on 18 Dec 2026).

**What this archive is – and is not.** A fingerprint published here lets you detect later changes to a signal once it is revealed.
Git commit dates are set by the committer and are **not** an independent time proof; an independent proof of time is planned, not live.
A hash does not prevent changes or deletion, and this archive does not by itself prove that every signal is included.
Completeness checks (expected vs. published counts per week) are part of the weekly process we are building; until they are documented here, do not read the archive as a complete list.

## The files

One file per signal week in [`weeks/`](weeks), named after the week start (Sunday 18:00 UTC):

| Column | Meaning |
|---|---|
| `sealed_utc` | When our system recorded the signal (UTC) |
| `fingerprint` | SHA-256 of the signal |
| `revealed_input` | Empty until the signal is revealed – then the exact text behind the fingerprint |

## How a fingerprint is made

```
sha256( "solana|" + token address in lower case + "|" + unix second of the signal + "|" + market cap in US dollars, rounded )
```

Example of a revealed input (invented): `solana|9xq…pump|1796119205|48211`

**Known limitation of this format (schema v1).** Solana addresses are case-sensitive (Base58). The v1 fingerprints were computed from the *lower-cased* address,
so to reproduce a v1 fingerprint you must lower-case the address exactly as above. This is lossy and not how other tools write addresses.
Published v1 fingerprints are never changed, re-sealed or re-normalised. A case-preserving, explicitly versioned format (v2) is being prepared;
if it is introduced, it will be labelled in the files and documented here, and v1 files stay verifiable as they are.

When a signal is revealed, anyone can recompute its fingerprint and compare it with the one published weeks earlier:

```
python3 -c "import hashlib,sys; print(hashlib.sha256(sys.argv[1].encode()).hexdigest())" "solana|<address>|<unix>|<mcap>"
```

Same result = the revealed input (coin, time and market cap) matches the fingerprint published earlier. It does not show that the weekly file is complete or when it was first published.

## Reveals

- Each signal is revealed **30 days after it was sent** – winners **and** losers, so late runners count too.
- Reveals in this archive start after our public product launch and only for signals at least 30 days old. Until then, only fingerprints are published.
- Results after 1 hour, 24 hours, 7, 14 and 30 days are shown on [trueprint.xyz](https://trueprint.xyz).

A signal is research, not a trade, and not financial advice.

---

TRUEPRINT – The School of Crypto · Proof, not hype. · [trueprint.xyz](https://trueprint.xyz) · [@TruePrintSeal](https://x.com/TruePrintSeal)
Seals for posts on X: [seal-verifier](https://github.com/TrueprintSeal/seal-verifier) · Rules: [methodology](https://github.com/TrueprintSeal/methodology)
