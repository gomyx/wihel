# wihel design notes

These design notes explain why wihel keeps its ipv6 host report sorted, small and free of runtime dependencies.

Covers ipv6 host for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
