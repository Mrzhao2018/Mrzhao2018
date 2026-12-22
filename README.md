# Jiannan Zhao

I studied aerospace engineering at UESTC. I work on **robotics and GPU computing**, with a particular interest in how timing affects real systems. On a drone swarm, a late position update can interrupt a formation. On a GPU, fetching data early only helps if there’s enough work to overlap with the transfer.

## [Flying ten Crazyflies in formation](https://github.com/Mrzhao2018/crazyflie_re)

For my undergraduate thesis, I built and tested a system that keeps ten drones in a rotating 3D formation. Four leaders define a tetrahedron. Six followers track its edges using Lighthouse position feedback.

<p align="center"><a href="https://github.com/Mrzhao2018/crazyflie_re"><img src="https://raw.githubusercontent.com/Mrzhao2018/crazyflie_re/main/media/flight.gif" width="49%" alt="Ten Crazyflies rotating together during an indoor flight"></a> <a href="https://github.com/Mrzhao2018/crazyflie_re/blob/main/README.zh-CN.md"><img src="https://raw.githubusercontent.com/Mrzhao2018/crazyflie_re/main/media/formation.svg" width="49%" alt="Top view of the nominal formation with four leaders and six followers"></a></p>

Across six flights with the revised controller, **no control cycle was skipped because of an invalid formation frame**. The median per-flight mean tracking error was 11.31 cm, up slightly from 10.96 cm in the first five flights.

[Flight data](https://github.com/Mrzhao2018/crazyflie_re/blob/main/results/flights.csv) · [中文项目介绍](https://github.com/Mrzhao2018/crazyflie_re/blob/main/README.zh-CN.md)

## [Optimizing GPU kernels on the MTT S5000](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/docs/EN.md)

For the Moore Threads S3 challenge, I used TileLang-MUSA to narrow TopK selection to the boundary bucket and tune MoE weight prefetching to the number of tokens routed to each expert. Each kernel passed all 12 evaluation cases.

| Kernel | First passing version | Best version | Speedup |
|:--|--:|--:|--:|
| Indexer TopK Transform | 1.1402 ms | 0.1703 ms | **6.70×** |
| Fused MoE | 2.1176 ms | 0.9466 ms | **2.24×** |

Weighted geometric mean latency from the challenge evaluator. Speedups compare my own submissions.

[Source](https://github.com/Mrzhao2018/musa-s3-kernels/tree/main/kernels) · [Benchmark data](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/benchmarks/s5000.csv) · [中文优化复盘](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/docs/design.md)
