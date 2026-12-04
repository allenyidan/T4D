# T4D: Comprehending the Dynamic World with MLLMs

T4D studies how multimodal large language models understand dynamic 3D scenes over time. **T4D-Bench** evaluates dynamic spatial intelligence across six dimensions, with 10 tasks and 3,250 expert-reviewed question-answer pairs.

🌐 [Homepage](https://allenyidan.github.io/T4D/)

## T4D-Bench at a glance

<p align="center">
  <img src="assets/teaser.png" alt="T4D overview" width="100%">
</p>

## Figure 2 · Benchmark results

<p align="center">
  <img src="assets/radar_open_models.png" alt="Open-source general models" width="32%">
  <img src="assets/radar_proprietary_models.png" alt="Proprietary general models" width="32%">
  <img src="assets/radar_spatial_models.png" alt="Spatial MLLMs" width="32%">
  <br>
  Open-source general models · Proprietary general models · Spatial MLLMs
</p>

## Six dimensions of dynamic spatial intelligence

<p align="center">
  <img src="assets/taxonomy.png" alt="Six dimensions of T4D-Bench" width="90%">
</p>

| Dimension | What it evaluates |
| --- | --- |
| **D1 · Metric scale** | Distances and camera displacement in physical units |
| **D2 · Object kinematics** | Object motion, speed, and counting |
| **D3 · Relational dynamics** | How spatial relations change over time |
| **D4 · Observer decoupling** | Object motion and position under a moving camera |
| **D5 · Perspective transfer** | Matching spatial information across viewpoints |
| **D6 · Spatiotemporal memory** | Tracking identities and relations over time |

The six dimensions are evaluated through 10 tasks. See the [task and benchmark statistics](tables/benchmark_task_stats.csv).

## Figure 3 · Benchmark capability comparison

The matrix compares how existing benchmarks cover the six dimensions of dynamic spatial intelligence.

<p align="center">
  <img src="assets/benchmark_comparison.png" alt="Coverage of six dynamic spatial intelligence dimensions across existing benchmarks and T4D-Bench" width="100%">
</p>

<p align="center"><small>Check: full coverage · Partial check: partial coverage · Cross: not evaluated</small></p>

## TODO

- [ ] Open-source the T4D-Bench benchmark.
- [ ] Open-source the T4D code.

## Authors

Yidan Zhang, Zeyu Jin*, Ruiyang Wu*, Mutian Xu, Anran Lin, Xu Yan, Dave Zhenyu Chen, Xiaoguang Han†

SSE, CUHKSZ · SLAI · Huawei Noah Research Institute

*Equal contribution. †Corresponding author.*
