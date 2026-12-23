<img src="./assets/flight-paths.svg" width="100%" alt="Jiannan Zhao · Robotics and GPU computing">

I studied aerospace engineering at UESTC. For my thesis, I flew ten drones in formation. That work led me to build **MoonEvo** so I could see when a formation starts to drift and which drone moves first. I also optimize GPU kernels and build tools for Windows and Steam Deck.

## Flight control & trajectory analysis

### [Crazyflie AFC Swarm](https://github.com/Mrzhao2018/crazyflie_re) · Ten drones in flight

Four leaders define a rotating tetrahedron. Six followers use Lighthouse position estimates to track points along its edges. The footage shows a real flight, and the diagram shows the intended formation from above.

<p align="center"><a href="https://github.com/Mrzhao2018/crazyflie_re"><img src="https://raw.githubusercontent.com/Mrzhao2018/crazyflie_re/main/media/flight.gif" width="49%" alt="Ten Crazyflies rotating together during an indoor flight"></a> <a href="https://github.com/Mrzhao2018/crazyflie_re/blob/main/README.zh-CN.md"><img src="https://raw.githubusercontent.com/Mrzhao2018/crazyflie_re/main/media/formation.svg" width="49%" alt="Top view of the nominal formation with four leaders and six followers"></a></p>

Across six flights, the revised controller **never skipped an update because of an invalid formation frame**. Tracking error rose slightly. The median of the per-flight means went from 10.96 cm to 11.31 cm.

[Flight logs](https://github.com/Mrzhao2018/crazyflie_re/blob/main/results/flights.csv) · [中文项目介绍](https://github.com/Mrzhao2018/crazyflie_re/blob/main/README.zh-CN.md)

### [MoonEvo](https://github.com/Mrzhao2018/MoonEvo) · Trajectory analysis in MoonBit

In the simulated corridor flight below, drone **#9** drifts furthest sideways at **4.60 s**. Select a point on the error curve to inspect the formation at that instant. The browser app runs locally with WasmGC, and the CLI uses the same algorithms for batch analysis.

[![MoonEvo Studio showing drone 9 at its largest lateral deviation in a simulated corridor flight](https://raw.githubusercontent.com/Mrzhao2018/MoonEvo/main/docs/studio-browser.png)](https://github.com/Mrzhao2018/MoonEvo)

[English quick start](https://github.com/Mrzhao2018/MoonEvo#english-quick-start) · [算法与数据格式](https://github.com/Mrzhao2018/MoonEvo/blob/main/docs/methods.md)

## GPU computing

### [MUSA S3 Kernels](https://github.com/Mrzhao2018/musa-s3-kernels) · MTT S5000

I used TileLang-MUSA to refine only the bucket containing the TopK cutoff and to adjust MoE weight prefetching based on expert load. Both kernels passed **12 of 12** challenge cases each.

| Kernel | First pass | Best | Speedup |
|:--|--:|--:|--:|
| Indexer TopK | 1.1402 ms | 0.1703 ms | **6.70×** |
| Fused MoE | 2.1176 ms | 0.9466 ms | **2.24×** |

The evaluator reports weighted geometric mean latency. Each speedup compares my best submission with my first passing one.

[English notes](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/docs/EN.md) · [Benchmarks](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/benchmarks/s5000.csv) · [中文优化复盘](https://github.com/Mrzhao2018/musa-s3-kernels/blob/main/docs/design.md)

## Desktop tools

**[DismNext](https://github.com/Mrzhao2018/DismNext) · Windows 11**  
Find what takes up disk space, preview the files a cleanup rule would remove, and undo recorded settings changes using registry snapshots.

**[RomM ES-DE Bridge](https://github.com/Mrzhao2018/romm-esde-bridge) · Steam Deck & Windows**  
Browse a self-hosted RomM library in ES-DE, download games on launch, and sync RetroArch save states between devices. I tested the launcher with PC-98 games using NP2Kai.
