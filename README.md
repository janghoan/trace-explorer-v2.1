# trace explorer v2.1 demo

Static demo of xtrace v2.1. Same as v2 (https://janghoan.github.io/trace-explorer-v2/) plus a **branch mispredicts by PC** tab:
the `topMispredictsByBranch.csv` that XiangShan gem5 writes into every run directory by default is mapped to
function, instruction and source line. It needs no instruction-level trace.

Guide (v2): https://janghoan.github.io/trace-explorer-v2-doc/

| slice | runs | source text |
|---|---|---|
| demo (open MIT-licensed workload) | `default` vs `stride_only` | included (`demo.c`) |
| mcf 2518 (SPEC CPU2006) | `fp_base` vs `fp_icp` | not included (licence) |

Third-party: uPlot 1.6.30 (MIT), loaded from jsDelivr.
