# Dither (Archived)

This repository houses the original Dither prototype for on-chain memo messaging. It is now
archived; ongoing product work and community collaboration have moved to `dither.chat`
mono-repo.

| Home | Link |
| --- | --- |
| Active codebase & issues | [allinbits/dither.chat](https://github.com/allinbits/dither.chat) |
| Live application | [dither.chat](https://dither.chat) |
| Legacy snapshot | [`9869db3`](https://github.com/allinbits/dither/tree/9869db3933d08a3c74b32828a8fbc1c4f89bd9cd) |

## What Changed Since This Prototype

- **Architecture**: This prototype relied on Firestore memo ingestion; `dither.chat` now runs a
  full chain indexer, real-time feeds, and wallet integrations.
- **Protocol surface**: Simple comment memos evolved into the richer Dither protocol
  (`dither.Post`, `dither.Like`, AuthZ-enabled flows).
- **Operations**: The modern stack ships managed infrastructure, social bridges, and broader tooling
  beyond this prototype.

Dither began under the Virgo initiative as an experiment in fully on-chain social messaging. This
archive preserves that starting point; for current documentation, roadmap, and contribution
guidelines, head to [allinbits/dither.chat](https://github.com/allinbits/dither.chat).
