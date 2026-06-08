# Sheaf example coverage reports

Live gallery: **<https://sheaf-data.github.io/examples/>**

Six reproducible Sheaf coverage / fragmentation reports, one per ecosystem we want
represented. Each is a self-contained static HTML page served via GitHub Pages. This
repo is **generated** from [sheaf-data/sheaf](https://github.com/sheaf-data/sheaf);
see *Reproducing* below.

## Reports

| Report | Ecosystem | Surface | What Sheaf surfaces |
|---|---|---|---|
| [gh](gh/) | CLI (cobra) | GitHub CLI, 218 cmds / 945 flags | 100% documented and 82% command-tested, but flag-usage is 29% and 441 commands are "asserted"; usage is the bottleneck. |
| [envoy](envoy/) | Protobuf | `envoy.service.discovery.v3` (xDS ADS) | The 7 covered methods are documented and tested but have 0 worked examples; examples are the bottleneck (54% of the debt). |
| [fuchsia](fuchsia/) | FIDL | `fuchsia.io` + in-tree C++ VFS corpus | Two-tier flagship: 212 elements, 100 documented but only 11 tested, 248 findings. |
| [ffx](ffx/) | CLI | Fuchsia `ffx`, 1,782 elements | Docs near-complete (99–100%) but only 4% of flags tested; 1,429 commands "asserted" (93% of the debt). |
| [pigweed](pigweed/) | C++ | `pw_rpc` embedded RPC | Barely bridged: 5% of functions documented, 6% tested; 125 functions "unclaimed". |
| [sheaf](sheaf/) | CLI | Sheaf self-scan (this repo) | Dogfood / honesty check: 76 elements, 53 "completed" (all three surfaces aligned). |

## Reproducing

Each report is produced by Sheaf from a `*-coverage-config.textproto` against the named
upstream source at its pinned commit. The canonical record of what produced what (sources,
pinned SHAs, configs, the `sheaf` build) is
[`docs/examples/REPRODUCIBILITY.md`](https://github.com/sheaf-data/sheaf/blob/main/docs/examples/REPRODUCIBILITY.md)
in the code repo.

## How this repo is maintained

Reports are rendered in the Sheaf dev repo and published here. Each refresh replaces the
entire tree as a single squashed commit (force-push), so history stays flat and the clone
stays small. Do not open PRs against this repo expecting durable history.

_6 reports · ~20 MB · `.nojekyll` (served byte-for-byte)._
