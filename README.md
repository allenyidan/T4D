# T4D: Comprehending the Dynamic World with MLLMs

**T4D** studies how multimodal large language models (MLLMs) understand dynamic 3D scenes over time. This upload-ready project folder contains the paper, its main figures, and machine-readable result tables.

[Paper PDF](paper.pdf)

<p align="center">
  <img src="assets/teaser.png" alt="T4D overview" width="100%">
</p>

## Authors

Yidan Zhang¹˒², Zeyu Jin¹˒²*, Ruiyang Wu¹˒²*, Mutian Xu¹˒², Anran Lin¹˒³, Xu Yan⁴, Dave Zhenyu Chen⁴, Xiaoguang Han²˒¹†

¹ SSE, CUHKSZ · ² FNii-Shenzhen · ³ SLAI · ⁴ Huawei Noah's Ark Lab

*Equal contribution. †Corresponding author.*

## What is T4D?

Understanding a changing scene requires reasoning jointly about space and time. T4D organizes dynamic spatial intelligence into six dimensions and introduces **T4D-Bench**, a benchmark with **10 tasks** and **3,250 expert-reviewed question-answer pairs**.

The benchmark tasks cover:

- **Metric scale:** absolute distance and camera displacement
- **Object kinematics:** absolute speed, relative speed, and object counting
- **Relational dynamics:** distance trends and egocentric contact
- **Observer decoupling:** camera motion and world-frame reasoning
- **Perspective transfer:** matching information across egocentric and exocentric views
- **Spatiotemporal memory:** maintaining object identity and relations over time

The accompanying **T4D network** combines Qwen3-VL-4B with frozen SpatialTrackerV2 3D trajectories. **Position-Addressed 4D Fusion (PAF)** links trajectory tokens to image locations, and **Trajectory-Aligned Training (TAP)** trains the model to use trajectory information for spatial answers.

## Results

| Benchmark | T4D | Reference |
| --- | ---: | ---: |
| T4D-Bench overall | **61.0** | 49.1, strongest same-data fine-tuned specialist |
| VSI-Bench average | **69.38** | 60.9, VLM-3R published result |

VSI-Bench baseline results are from the cited publication and were not rerun under the T4D evaluation setup. Full scores are provided in [tables/vsi_bench_results.csv](tables/vsi_bench_results.csv).

### T4D-Bench ablations

| Variant | Overall |
| --- | ---: |
| T4D | **61.0** |
| Without PAF | 58.7 |
| Without TrajDQA | 57.4 |
| Without Stage A | 57.0 |
| Without Stage B | 55.3 |
| Without Stage A and B | 52.5 |

Download the complete per-task results: [T4D-Bench model results](tables/t4d_bench_results.csv) · [Ablations](tables/t4d_ablation_results.csv).

## T4D-Bench task overview

<p align="center">
  <img src="assets/benchmark_overview.png" alt="Examples of the ten T4D-Bench tasks" width="88%">
</p>

Full task-level counts and clip statistics are available in [tables/benchmark_task_stats.csv](tables/benchmark_task_stats.csv).

## Paper and release links

The arXiv link, code, model weights, and dataset links can be added here when they are publicly available.

## Citation

BibTeX information will be added after the arXiv preprint is posted.
