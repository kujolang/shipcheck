# README scan performance

ShipCheck reads and lowercases the README once for both documentation checks in a scan. Each check retains its own wording and result. Callers that invoke either check directly retain the same interface.

Four alternating samples each evaluated both checks 15 times against the same 877 KB synthetic README, using Kujo 1.10.0 on Intel macOS. Against baseline 417a94fd2869e56947c45963f27ac5c9e7b9e49b, median time for that stage fell from 59.33 ms to 37.27 ms, a 37.2% reduction. Results matched byte-for-byte. A separate end-to-end scan benchmark produced matching JSON for small and 900 KB READMEs. Total scan timing ranges overlapped.

Source checks, CLI and hardening contracts, published-runtime Git portability under both engines, and the self-gate passed.
