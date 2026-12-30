### Hi, I'm Gabriel Changamire

CS at Bellevue College, B.S. expected December 2027. Interested in systems, software, and production/site reliability engineering.

I track down performance and reliability issues in systems software and contribute fixes upstream.

**Merged upstream**

| Project | What changed | PRs |
|---|---|---|
| Anza · Mollusk (Solana test harness, Rust) | Simulated transfer from 15 µs to 1.5 µs | [#364](https://github.com/anza-xyz/mollusk/pull/364) [#365](https://github.com/anza-xyz/mollusk/pull/365) [#371](https://github.com/anza-xyz/mollusk/pull/371) [#374](https://github.com/anza-xyz/mollusk/pull/374) [#397](https://github.com/anza-xyz/mollusk/pull/397) |
| Anza · Agave (Solana validator, Rust) | Program log collection 14% faster; per-transaction compute-budget check 9% faster | [#17120](https://github.com/anza-xyz/agave/pull/17120) [#16932](https://github.com/anza-xyz/agave/pull/16932) |
| Meta · mvfst (QUIC, C++) | Restored 313 client tests and recovered 328 more that the open-source build never ran | [#494](https://github.com/meta/mvfst/pull/494) [#497](https://github.com/meta/mvfst/pull/497) |
| Meta · Time (PTP, Go) | Fixed clock selection that could leave a server with no time source | [#613](https://github.com/meta/time/pull/613) |
| Linux kernel (sm750fb, C) | Two patches applied with no revisions; the first shipped in v7.3 | [1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0d0c71cb9cb92cceff582c15a17c1cb8961eb140) [2](https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git/commit/?id=9d8d6a3ac7d8ec8c4fb1fca0f22ef8016b0efd6b) |
| LiteSVM (Rust) | Transaction-history eviction made amortized O(1) | [#504](https://github.com/LiteSVM/litesvm/pull/504) |
| PostHog · posthog-php | Batches over 1 MB were dropped without an error; now split and sent | [#375](https://github.com/PostHog/posthog-php/pull/375) |
| Solana Foundation · data aggregator (Python) | Six PRs: fixed truncated price backfills and wrong historical counts, added RWA metrics | [#70](https://github.com/solana-foundation/solana-data-aggregator/pull/70) [#74](https://github.com/solana-foundation/solana-data-aggregator/pull/74) [#86](https://github.com/solana-foundation/solana-data-aggregator/pull/86) [#92](https://github.com/solana-foundation/solana-data-aggregator/pull/92) [#96](https://github.com/solana-foundation/solana-data-aggregator/pull/96) [#97](https://github.com/solana-foundation/solana-data-aggregator/pull/97) |
| psutil (Python) | Fixed an arm64 crash in `swap_memory()`; merged the same day | [#2865](https://github.com/giampaolo/psutil/pull/2865) |
| Glances (Python) | Two refactors: cyclomatic complexity 27 to 7 and 19 to 1, output unchanged | [#3614](https://github.com/nicolargo/glances/pull/3614) [#3733](https://github.com/nicolargo/glances/pull/3733) |

In review: NVIDIA cuda-rust, Hugging Face xet-core, Vercel Next.js, Sentry, Supabase, comma.ai openpilot. [Open PRs](https://github.com/search?q=author%3Agabrielchangamire-arch+is%3Apr+is%3Aopen&type=pullrequests)

**Projects**

- [solana-order-book](https://github.com/gabrielchangamire-arch/solana-order-book): an on-chain limit order book in Rust (Pinocchio). About 205 compute units per fill.
- [cpp-matching-engine](https://github.com/gabrielchangamire-arch/cpp-matching-engine): a deterministic C++20 matching engine. +25.9% throughput from profiling.
- [fleetpulse](https://github.com/gabrielchangamire-arch/fleetpulse): Linux fleet telemetry with measured failure drills.
- [netopslab](https://github.com/gabrielchangamire-arch/netopslab): a BGP spine-leaf lab that injects failures and measures recovery.
- [community-compass](https://github.com/gabrielchangamire-arch/community-compass): a free directory of local help in Seattle and Bellevue.

**Find me**

[Portfolio](https://gabrielchangamire-arch.github.io) · [LinkedIn](https://www.linkedin.com/in/gabriel-changamire/) · gaberashawn@gmail.com
