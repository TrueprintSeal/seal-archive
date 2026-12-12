# TRUEPRINT seal archive

**Every TRUEPRINT signal, sealed the week it was sent – before anyone knew how the coin would do.**

Our bots send signals when a coin shows a measurable moment (new buyers, smart money, a quiet coin waking up) and passes our safety checks.
We do not want you to trust our results – we want you to be able to check them. So every signal gets a fingerprint the second it is sent,
and every Sunday the fingerprints of the past week are added here.

Git records the date of every file. A fingerprint that is in this archive since a given Sunday cannot be made up later.

## The files

One file per signal week in [`weeks/`](weeks), named after the week start (Sunday 18:00 UTC):

| Column | Meaning |
|---|---|
| `sealed_utc` | When the signal was sent (UTC) |
| `fingerprint` | SHA-256 of the signal |
| `revealed_input` | Empty until the signal is revealed – then the exact text behind the fingerprint |

## How a fingerprint is made

```
sha256( "solana|" + token address in lower case + "|" + unix second of the signal + "|" + market cap in US dollars, rounded )
```

Example of a revealed input: `solana|9xq…pump|1796119205|48211`

When a signal is revealed, anyone can recompute its fingerprint and compare it with the one published weeks earlier:

```
python3 -c "import hashlib,sys; print(hashlib.sha256(sys.argv[1].encode()).hexdigest())" "solana|<address>|<unix>|<mcap>"
```

Same result = the signal (coin, time and market cap) was exactly what we sealed. Nothing added, nothing removed, nothing changed.

## Reveals

- Each signal is revealed **30 days after it was sent** – winners **and** losers, so late runners count too.
- Reveals in this archive start with our public launch (January 2027). Until then, only fingerprints are published.
- Results after 1 hour, 24 hours, 7, 14 and 30 days are shown on [trueprint.xyz](https://trueprint.xyz).

A signal is research, not a trade, and not financial advice.

---

TRUEPRINT – The School of Crypto · Proof, not hype. · [trueprint.xyz](https://trueprint.xyz) · [@TruePrintSeal](https://x.com/TruePrintSeal)
Seals for posts on X: [seal-verifier](https://github.com/TrueprintSeal/seal-verifier) · Rules: [methodology](https://github.com/TrueprintSeal/methodology)
