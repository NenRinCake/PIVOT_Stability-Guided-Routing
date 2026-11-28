# When to Vote, When to Rewrite: Answer Stability Guides Test-Time Scaling

🔘 Stability-Guided Routing  |  🔀 Vote or Rewrite  |  ⏱️ Test-Time Scaling

> *When should test-time compute exploit the current solution distribution, and when should it reshape it?*  
> **PIVOT** uses answer stability to guide this choice, achieving **higher accuracy with roughly half the token cost** of six-sample majority voting and surpassing the **empirical pass@6 oracle** over the original candidates.

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![arXiv](https://img.shields.io/badge/arXiv-preprint-b31b1b.svg)](https://arxiv.org/abs/2604.26644)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🧭 Overview

<div align="center">
<img src="assets/motivation.png" width="90%" alt="Accuracy on stable and unstable subsets, alongside an illustration of voting and rewriting">
</div>

**Answer stability guides the choice between candidate aggregation and problem reformulation.** We observe a stability-dependent complementarity: majority voting is more effective on answer-stable instances, whereas rewriting is more effective on answer-unstable instances.

Four observations motivate this design:

- **The relative advantage reverses with answer stability.** In the motivation analysis, an instance is stable if at least five of six independently sampled answers agree, and unstable otherwise. Voting outperforms rewriting on stable subsets, while rewriting outperforms voting on unstable subsets across Math500, Gaokao En, and OlympiadBench.
- **Voting and rewriting act on different parts of inference.** Voting exploits repeated support among existing candidates. Rewriting changes the problem representation and may induce a solution distribution with more stable answer support; it can also disrupt support that is already concentrated.
- **Persistent disagreement provides a lightweight routing signal.** Sequential checks track whether additional sampling recovers agreement. Each check returns agreement or disagreement using only generated answers. This is evidence of answer stability, not a guarantee of correctness.
- **The same answers support routing and final answering.** PIVOT stops sampling upon agreement and votes over collected answers. Only instances with disagreement across all permitted checks undergo one rewrite and one subsequent solve, avoiding a separate stability-estimation stage.

---

## 🧩 Framework

<div align="center">
<img src="assets/pipeline.png" width="90%" alt="PIVOT sequential agreement checks, majority voting, and conditional problem reformulation">
</div>

The default configuration uses two pairwise checks:

| Observed check sequence | Strategy | Action | Cumulative generations |
|---|---|---|---|
| **Agreement at Check 1** | Candidate aggregation | Return the shared answer from the first pair | **2** |
| **Disagreement, then agreement** | Candidate aggregation | Apply majority voting to all four collected answers | **4** |
| **Persistent disagreement** | Problem reformulation | Rewrite the problem once, then solve the rewritten problem once | **6** |

Generation counts include both solving and rewriting. A single model performs all original-problem solves, rewriting, and re-solving; original and rewritten problems use the same reasoning prompt. No additional sampling or voting is performed after rewriting. The check budget is configurable; the paper evaluates one-, two-, and three-check configurations with maximum budgets of four, six, and eight generations.

This is a **training-free** policy with no external reward model or correctness verifier. For mathematics, agreement uses normalized answer matching. For code generation in the paper, agreement means matching program outputs on the example inputs provided in the problem statement, with final accuracy evaluated separately using EvalPlus.

---

## 🎯 How Much Headroom Does Stability-Guided Routing Offer?

We compare against **empirical original-formulation pass@6**: an oracle that counts an instance as correct if any of the **same six original-formulation candidates used by Majority** is correct. It is the oracle-selection ceiling for that fixed candidate set.

<div align="center">
<img src="assets/more_with_less.png" width="52%" alt="On OlympiadBench, PIVOT reaches 61.9 percent accuracy with 40 percent fewer generations, exceeding original-formulation pass at six of 59.5 percent">
</div>

| Method | Math500 | Gaokao En | Olympiad |
|---|---|---|---|
| Majority Voting | 87.6 | 79.7 | 50.7 |
| Pass@6 (empirical oracle) | 91.6 | 82.6 | 59.5 |
| **PIVOT (Ours)** | **92.8** | **82.9** | **61.9** |

PIVOT exceeds this empirical oracle by **1.2, 0.3, and 2.4 percentage points**, respectively. On OlympiadBench, it also uses approximately **40% fewer base-model generations** than six-sample majority voting. These results highlight the value of changing the problem formulation beyond selecting among the original six candidates.

---

## 📊 Key Results

Evaluated on **7 mathematical reasoning benchmarks** across **3 LRMs**, and on **HumanEval, MBPP, and their EvalPlus variants** across **3 models**. The main comparisons share a maximum of **six base-model generations per instance**, counting both solving and rewriting. DV and PIVOT may terminate early; BoN additionally incurs reward-model scoring cost.

### Mathematical Reasoning (8K-token generation limit per call)

<table style="text-align:center">
<thead>
<tr><th>Model</th><th>Method</th><th>Math500</th><th>Gaokao En</th><th>Olympiad</th><th>GSM8K</th><th>AMC23</th><th>AIME25</th><th>AIME24</th><th>Avg</th></tr>
</thead>
<tbody>
<tr><td rowspan="6">Qwen3-8B</td><td>Baseline</td><td>84.4</td><td>77.7</td><td>46.4</td><td>95.7</td><td>65.0</td><td>23.3</td><td>36.7</td><td>61.3</td></tr>
<tr><td>Majority</td><td>87.6</td><td>79.7</td><td>50.7</td><td><b>95.8</b></td><td>85.0</td><td>33.3</td><td>50.0</td><td>68.9</td></tr>
<tr><td>DV</td><td>87.6</td><td>79.7</td><td>49.5</td><td>95.7</td><td>85.0</td><td>30.0</td><td>43.3</td><td>67.3</td></tr>
<tr><td>SCoP</td><td>88.2</td><td>79.5</td><td>52.6</td><td>95.4</td><td>82.5</td><td>33.3</td><td>40.0</td><td>67.4</td></tr>
<tr><td>BoN</td><td>85.8</td><td>75.6</td><td>49.0</td><td>95.1</td><td>65.0</td><td>33.3</td><td>40.0</td><td>63.4</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>92.8</b></td><td><b>82.9</b></td><td><b>61.9</b></td><td><b>95.8</b></td><td><b>87.5</b></td><td><b>43.3</b></td><td><b>66.7</b></td><td><b>75.8</b></td></tr>
<tr><td rowspan="6">Qwen3-4B</td><td>Baseline</td><td>85.4</td><td>75.6</td><td>49.0</td><td>94.2</td><td>65.0</td><td>23.3</td><td>30.0</td><td>60.4</td></tr>
<tr><td>Majority</td><td>88.6</td><td>79.5</td><td>53.2</td><td><b>95.5</b></td><td>82.5</td><td>26.7</td><td>50.0</td><td>68.0</td></tr>
<tr><td>DV</td><td>88.6</td><td>78.4</td><td>51.3</td><td>95.1</td><td>80.0</td><td>30.0</td><td>46.7</td><td>67.2</td></tr>
<tr><td>SCoP</td><td>87.8</td><td>80.3</td><td>55.6</td><td>93.5</td><td>82.5</td><td>26.7</td><td>40.0</td><td>66.6</td></tr>
<tr><td>BoN</td><td>87.4</td><td>76.4</td><td>50.1</td><td>94.1</td><td>72.5</td><td>26.7</td><td>50.0</td><td>65.3</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>90.6</b></td><td><b>81.8</b></td><td><b>57.9</b></td><td>94.5</td><td><b>87.5</b></td><td><b>43.3</b></td><td><b>56.7</b></td><td><b>73.2</b></td></tr>
<tr><td rowspan="6">DS-Llama-8B</td><td>Baseline</td><td>80.2</td><td>74.0</td><td>46.4</td><td>85.0</td><td>67.5</td><td>30.0</td><td>40.0</td><td>60.4</td></tr>
<tr><td>Majority</td><td>84.6</td><td>79.8</td><td>51.6</td><td>87.5</td><td>80.0</td><td><b>33.3</b></td><td>46.7</td><td>66.2</td></tr>
<tr><td>DV</td><td>85.8</td><td>76.9</td><td>51.0</td><td>87.5</td><td>77.5</td><td><b>33.3</b></td><td>46.7</td><td>65.5</td></tr>
<tr><td>SCoP</td><td>88.2</td><td>78.2</td><td>51.9</td><td>89.0</td><td>85.0</td><td><b>33.3</b></td><td>40.0</td><td>66.5</td></tr>
<tr><td>BoN</td><td>79.0</td><td>78.8</td><td><b>55.3</b></td><td>88.8</td><td>75.0</td><td>30.0</td><td>43.3</td><td>64.3</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>88.4</b></td><td><b>81.3</b></td><td>54.7</td><td><b>91.2</b></td><td><b>87.5</b></td><td><b>33.3</b></td><td><b>50.0</b></td><td><b>69.4</b></td></tr>
</tbody>
</table>

Avg is the unweighted average across benchmarks. The paper reports standard deviations over three random-seed runs. DS-Llama-8B denotes DeepSeek-R1-Distill-Llama-8B.

<details>
<summary><b>Mathematical Reasoning: 16K-token generation limit per call</b></summary>

<table style="text-align:center">
<thead>
<tr><th>Model</th><th>Method</th><th>Math500</th><th>Gaokao En</th><th>Olympiad</th><th>GSM8K</th><th>AMC23</th><th>AIME25</th><th>AIME24</th><th>Avg</th></tr>
</thead>
<tbody>
<tr><td rowspan="6">Qwen3-8B</td><td>Baseline</td><td>91.6</td><td>82.9</td><td>60.7</td><td>94.9</td><td>90.0</td><td>46.7</td><td>66.7</td><td>76.2</td></tr>
<tr><td>Majority</td><td>93.9</td><td>84.2</td><td>64.7</td><td><b>96.4</b></td><td><b>95.0</b></td><td>53.3</td><td>70.0</td><td>79.6</td></tr>
<tr><td>DV</td><td>92.9</td><td>84.4</td><td>64.5</td><td>95.9</td><td>92.5</td><td>50.0</td><td>70.0</td><td>78.6</td></tr>
<tr><td>SCoP</td><td>92.4</td><td>84.5</td><td>65.6</td><td>95.2</td><td><b>95.0</b></td><td>53.3</td><td>63.3</td><td>78.5</td></tr>
<tr><td>BoN</td><td>93.4</td><td>83.6</td><td>64.6</td><td>95.7</td><td>90.0</td><td>53.3</td><td>63.3</td><td>77.7</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>95.2</b></td><td><b>86.0</b></td><td><b>67.3</b></td><td>96.1</td><td><b>95.0</b></td><td><b>66.7</b></td><td><b>80.0</b></td><td><b>83.8</b></td></tr>
<tr><td rowspan="6">Qwen3-4B</td><td>Baseline</td><td>91.8</td><td>83.6</td><td>63.4</td><td>95.0</td><td>92.5</td><td>46.7</td><td>66.7</td><td>77.1</td></tr>
<tr><td>Majority</td><td>95.2</td><td>84.9</td><td>66.5</td><td>95.0</td><td>95.0</td><td>60.0</td><td><b>70.0</b></td><td>81.0</td></tr>
<tr><td>DV</td><td>95.0</td><td>84.7</td><td>66.3</td><td>94.9</td><td>92.5</td><td>55.0</td><td>66.7</td><td>79.3</td></tr>
<tr><td>SCoP</td><td>92.0</td><td>84.7</td><td>64.6</td><td>93.6</td><td>92.5</td><td>46.7</td><td>60.0</td><td>76.3</td></tr>
<tr><td>BoN</td><td>92.8</td><td>82.1</td><td>64.1</td><td>94.8</td><td>90.0</td><td>60.0</td><td>66.7</td><td>78.6</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>95.6</b></td><td><b>85.7</b></td><td><b>67.1</b></td><td><b>95.1</b></td><td><b>97.5</b></td><td><b>70.0</b></td><td><b>70.0</b></td><td><b>83.0</b></td></tr>
<tr><td rowspan="6">DS-Llama-8B</td><td>Baseline</td><td>82.4</td><td>73.8</td><td>54.1</td><td>85.0</td><td>87.5</td><td>33.3</td><td>40.0</td><td>65.2</td></tr>
<tr><td>Majority</td><td>88.8</td><td>80.8</td><td>58.1</td><td>89.0</td><td>87.5</td><td>40.0</td><td>56.7</td><td>71.6</td></tr>
<tr><td>DV</td><td>88.8</td><td>80.8</td><td>57.9</td><td>89.0</td><td>85.0</td><td>36.7</td><td>53.3</td><td>70.2</td></tr>
<tr><td>SCoP</td><td>88.4</td><td>78.2</td><td>55.3</td><td>89.3</td><td>87.5</td><td>33.3</td><td>43.3</td><td>67.9</td></tr>
<tr><td>BoN</td><td>87.2</td><td>79.4</td><td>57.1</td><td>90.5</td><td>85.0</td><td>36.7</td><td>50.0</td><td>69.4</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>91.0</b></td><td><b>81.2</b></td><td><b>58.5</b></td><td><b>90.8</b></td><td><b>92.5</b></td><td><b>43.3</b></td><td><b>60.0</b></td><td><b>73.9</b></td></tr>
</tbody>
</table>

</details>

### Code Generation

<table style="text-align:center">
<thead>
<tr><th>Model</th><th>Method</th><th>HumanEval</th><th>HumanEval+</th><th>MBPP</th><th>MBPP+</th><th>Avg</th></tr>
</thead>
<tbody>
<tr><td rowspan="6">Qwen3-8B</td><td>Baseline</td><td>84.8</td><td>80.5</td><td>70.5</td><td>60.8</td><td>74.2</td></tr>
<tr><td>Majority</td><td>85.5</td><td>79.9</td><td>71.0</td><td>60.5</td><td>74.2</td></tr>
<tr><td>DV</td><td>85.3</td><td>79.5</td><td>71.0</td><td>60.3</td><td>74.0</td></tr>
<tr><td>SCoP</td><td>83.7</td><td>79.0</td><td>69.9</td><td>60.1</td><td>73.2</td></tr>
<tr><td>BoN</td><td>85.4</td><td>80.7</td><td><b>72.0</b></td><td>61.4</td><td>74.9</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>87.8</b></td><td><b>81.1</b></td><td>71.7</td><td><b>61.7</b></td><td><b>75.6</b></td></tr>
<tr><td rowspan="6">DS-Llama-8B</td><td>Baseline</td><td>44.5</td><td>37.8</td><td>31.7</td><td>26.7</td><td>35.2</td></tr>
<tr><td>Majority</td><td>48.2</td><td>42.9</td><td>32.8</td><td>27.1</td><td>37.8</td></tr>
<tr><td>DV</td><td>47.9</td><td>41.7</td><td>32.8</td><td>26.6</td><td>37.3</td></tr>
<tr><td>SCoP</td><td>43.7</td><td>38.3</td><td>31.2</td><td>25.9</td><td>34.8</td></tr>
<tr><td>BoN</td><td>52.8</td><td>44.8</td><td>34.0</td><td>28.1</td><td>40.0</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>54.3</b></td><td><b>47.0</b></td><td><b>38.4</b></td><td><b>31.2</b></td><td><b>42.7</b></td></tr>
<tr><td rowspan="6">Qwen2.5-Coder-7B-Instruct</td><td>Baseline</td><td>86.6</td><td>82.3</td><td>82.5</td><td>70.1</td><td>80.4</td></tr>
<tr><td>Majority</td><td>88.1</td><td>82.6</td><td>83.9</td><td>69.5</td><td>81.0</td></tr>
<tr><td>DV</td><td>88.1</td><td>82.1</td><td>83.6</td><td>69.1</td><td>80.7</td></tr>
<tr><td>SCoP</td><td>87.1</td><td>82.2</td><td>81.7</td><td>68.4</td><td>79.9</td></tr>
<tr><td>BoN</td><td>87.9</td><td>82.8</td><td>85.2</td><td>73.0</td><td>82.2</td></tr>
<tr><td><b>PIVOT (Ours)</b></td><td><b>89.0</b></td><td><b>83.5</b></td><td><b>87.8</b></td><td><b>73.5</b></td><td><b>83.5</b></td></tr>
</tbody>
</table>

- 📈 **+6.9, +5.2, and +2.9 percentage points** in average mathematical reasoning accuracy over the strongest competing method for Qwen3-8B, Qwen3-4B, and DS-Llama-8B, respectively, with an 8K-token generation limit per call.
- ⚡ **Approximately 50% lower token usage** than six-sample majority voting in the Qwen3-8B efficiency evaluation. Across the three models, PIVOT uses **40.5–53.8%** of the maximum generation budget on Math500, **60.2–68.1%** on Olympiad, and **68.9–76.7%** on AIME24.
- 🧪 **Highest average code generation accuracy across all three evaluated models**, using the same decoding parameters and maximum generation budget as in the mathematics evaluation.

<div align="center">
<img src="assets/lower_samplings.png" width="90%" alt="Total base-model generations, including rewriting, across methods and models">
<br><br>
<img src="assets/lower_tokens.png" width="90%" alt="Average token usage and wall-clock time for Qwen3-8B">
</div>

The ablation study retains the same routing rule in OnlyRewrite and OnlyMajority. The full method improves over OnlyRewrite by **2.4, 2.9, and 10.0 percentage points** on Math500, Olympiad, and AIME24. In a separate **seed-42 matched random-routing comparison**, PIVOT achieves **79.3%** average accuracy versus **72.6%**, with the same route proportions and total generation count. These results support both the use of the two strategies and their disagreement-guided allocation.

---

## 🚀 Quick Start

### Installation

```bash
conda create -n pivot python=3.9
conda activate pivot
pip install -r requirements.txt
```

Use a Linux/CUDA environment compatible with the pinned PyTorch, vLLM, and FlashAttention dependencies. The current runner uses parallel workers for pair generation: the launch script selects GPU 0 and the check worker selects GPU 1. Configure these device settings for your machine before running.

### Run

```bash
cd Qwen2.5-Math/evaluation/
bash sh/eval_by_our_method.sh
```


---

## 📖 Citation

If you find this work useful, please cite:

```bibtex
@article{lin2026vote,
  title={When to Vote, When to Rewrite: Answer Stability Guides Test-Time Scaling},
  author={Lin, Zhimin and Ji, Yixin and Li, Jinpeng and Luo, Yu and Li, Dong and Zhang, Min},
  journal={arXiv preprint arXiv:2604.26644},
  year={2026}
}
```

---

## ⭐ Acknowledgement

We use [vLLM](https://github.com/vllm-project/vllm) for inference and build our evaluation pipeline on top of [Qwen2.5-Math](https://github.com/QwenLM/Qwen2.5-Math/tree/main/evaluation).
