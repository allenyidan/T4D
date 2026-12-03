# T4D: Comprehending the Dynamic World with MLLMs

T4D studies how multimodal large language models (MLLMs) understand dynamic 3D scenes over time. It introduces **T4D-Bench**, a benchmark for reasoning about object motion, changing spatial relations, moving observers, and cross-view understanding.

[Paper PDF](paper.pdf)

## Authors

Yidan Zhang¹, Zeyu Jin¹*, Ruiyang Wu¹*, Mutian Xu¹, Anran Lin¹˒², Xu Yan³, Dave Zhenyu Chen³, Xiaoguang Han¹˒²†

¹ SSE, CUHKSZ · ² SLAI · ³ Huawei Noah Research Institute

*Equal contribution. †Corresponding author.*

## T4D at a glance

<p align="center">
  <img src="assets/teaser.png" alt="T4D overview" width="100%">
</p>

## Figure 2. T4D-Bench results

<p align="center">
  <img src="assets/radar_open_models.png" alt="Open-source general models" width="32%">
  <img src="assets/radar_proprietary_models.png" alt="Proprietary general models" width="32%">
  <img src="assets/radar_spatial_models.png" alt="Spatial MLLMs" width="32%">
  <br>
  Open-source general models · Proprietary general models · Spatial MLLMs
</p>

## Benchmark design: six dimensions

T4D-Bench organizes dynamic spatial intelligence into six dimensions and evaluates them with **10 tasks** and **3,250 expert-reviewed question-answer pairs**.

<p align="center">
  <img src="assets/taxonomy.png" alt="Six dimensions of dynamic spatial intelligence" width="82%">
</p>

| Dimension | What it evaluates |
| --- | --- |
| **D1 · Metric scale** | Distances and camera displacement in physical units |
| **D2 · Object kinematics** | Object motion, speed, and counting |
| **D3 · Relational dynamics** | How spatial relations change over time |
| **D4 · Observer decoupling** | Object motion and position under a moving camera |
| **D5 · Perspective transfer** | Matching spatial information across viewpoints |
| **D6 · Spatiotemporal memory** | Tracking identities and relations over time |

### Ten benchmark tasks

The tasks instantiate these six dimensions, with some tasks probing multiple dimensions.

<p align="center">
  <img src="assets/benchmark_overview.png" alt="Examples of the ten T4D-Bench tasks" width="92%">
</p>

Task counts and clip statistics are available in [benchmark_task_stats.csv](tables/benchmark_task_stats.csv).

## Method

The T4D network combines Qwen3-VL-4B with frozen SpatialTrackerV2 3D trajectories. **Position-Addressed 4D Fusion (PAF)** links trajectory tokens to image locations. **Trajectory-Aligned Training (TAP)** trains the model to use trajectory information when answering spatial questions.

## Results

| Benchmark | T4D | Reference |
| --- | ---: | ---: |
| T4D-Bench overall | **61.0** | 49.1, strongest same-data fine-tuned specialist |
| VSI-Bench average | **69.38** | 60.9, VLM-3R published result |

VSI-Bench baseline results are from the cited publication and were not rerun under the T4D evaluation setup. Full results: [T4D-Bench models](tables/t4d_bench_results.csv) · [VSI-Bench](tables/vsi_bench_results.csv).

### Ablations

| Variant | Overall |
| --- | ---: |
| T4D | **61.0** |
| Without PAF | 58.7 |
| Without TrajDQA | 57.4 |
| Without Stage A | 57.0 |
| Without Stage B | 55.3 |
| Without Stage A and B | 52.5 |

Full per-task results: [ablation table](tables/t4d_ablation_results.csv).

## Data and code

The paper describes an automated pipeline that produces T4D-Bench and approximately 600K training QA pairs. Links to code, model weights, and data can be added here when they are publicly available.

## Citation

BibTeX information will be added after the arXiv preprint is posted.
