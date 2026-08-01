# When to Vote, When to Rewrite: Disagreement-Guided Strategy Routing for Test-Time Scaling

🔘 Strategy Routing  |  🔀 Disagreement-Guided  |  ⏱️ Test-Time Scaling

> Test-time scaling isn't just about *how much* compute to spend: it's about *which* strategy to spend it on. Routing across strategies reaches headroom that scaling within a single strategy cannot.

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![arXiv](https://img.shields.io/badge/arXiv-preprint-b31b1b.svg)](https://arxiv.org/abs/2604.26644)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🧭 Overview

<div align="center">
<img src="assets/motivation.png" width="90%">
</div>

Test-time scaling usually asks *how much* compute to spend. We ask *which strategy* to spend it on (majority voting or rewriting) and route each instance accordingly, using model disagreement as the signal.

We found the following four phenomena in our experiments, which together motivate this design:

- **Rewriting and voting favor opposite instances.** Rewriting improves accuracy on hard instances but consistently hurts easy ones; majority voting is strong on easy instances but degrades on hard ones. Neither strategy is uniformly better.
- **Disagreement predicts difficulty.** Instances where sampled answers disagree are strongly correlated with harder problems and incorrect predictions, providing a free, binary, model-agnostic signal for routing.
- **Choosing the right strategy beats scaling the same strategy further.** Under an identical 6-sample budget, our routing method exceeds the *oracle* upper bound (pass@6) of majority voting alone, a ceiling no amount of additional voting could reach on its own.
- **Strategy selection and sample-size scaling are orthogonal axes of test-time compute, so their gains stack rather than compete.** Our voting stage already applies a Dynamic-Voting-style progressive 2 → 4 sample schedule internally, and other TTS strategies can be plugged into the same routing framework. This supports the extensibility of this research direction: as better voting, rewriting, or search strategies emerge, they can be incorporated without redesigning the routing logic itself.

---

## 🧩 Framework

<div align="center">
<img src="assets/pipeline.png" width="90%">
</div>

The framework routes each instance through up to three stages:

| Stage | Trigger | Action |
|---|---|---|
| **Disagreement Filter** | Two-sample consistency check | Consistent instances resolved immediately; no further compute |
| **Vote Resolve** | Minor disagreement (1 mismatch) | Additional sampling + majority voting (accumulates to 4 samples) |
| **Rewrite & Rethink** | Severe disagreement (≥2 mismatches) | Problem is reformulated, then re-solved |

By concentrating compute on genuinely ambiguous instances and skipping it on easy ones, the framework improves both **accuracy** and **efficiency** simultaneously, training-free, with no fine-tuning and no external reward/verifier model.

---

## 🎯 How Much Headroom Does Cross-Strategy Routing Offer?

To isolate the potential of routing *across* strategies from simply scaling sample size *within* one, we compare against **pass@6**, an idealized oracle that assumes a correct answer can always be selected among 6 samples. This is the theoretical ceiling of majority voting under a fixed 6-sample budget, unattainable by any real single-strategy method.

| Method | Math500 | Gaokao En | Olympiad |
|---|---|---|---|
| Majority Voting | 87.6 | 79.7 | 50.7 |
| Pass@6 (oracle upper bound) | 91.6 | 82.6 | 59.5 |
| **Ours** | **92.8** | **82.9** | **61.9** |

Under the identical sample budget, our method **exceeds the oracle ceiling for majority voting alone**. This suggests the headroom from routing across strategies can substantially exceed what scaling sample size within a single strategy can ever achieve, the core motivation for treating strategy selection as a first-class design axis in test-time scaling.

---

## 📊 Key Results

Evaluated on **7 math reasoning benchmarks** across **3 LRMs**, and on **4 code generation benchmarks** across **3 models**, all methods constrained to 6 samplings per instance.

### Mathematical Reasoning (8K context)

<table style="text-align:center">
<thead>
<tr><th>Model</th><th>Method</th><th>Math500</th><th>Gaokao En</th><th>Olympiad</th><th>GSM8K</th><th>AMC23</th><th>AIME25</th><th>AIME24</th><th>Avg</th></tr>
</thead>
<tbody>
<tr><td rowspan="6">Qwen3-8B</td><td>Baseline</td><td>84.4</td><td>77.7</td><td>46.4</td><td>95.7</td><td>65.0</td><td>23.3</td><td>36.7</td><td>61.3</td></tr>
<tr><td>Majority</td><td>87.6</td><td>79.7</td><td>50.7</td><td>95.8</td><td>85.0</td><td>33.3</td><td>50.0</td><td>68.9</td></tr>
<tr><td>DV</td><td>87.6</td><td>79.7</td><td>49.5</td><td>95.7</td><td>85.0</td><td>30.0</td><td>43.3</td><td>67.3</td></tr>
<tr><td>SCoP</td><td>88.2</td><td>79.5</td><td>52.6</td><td>95.4</td><td>82.5</td><td>33.3</td><td>40.0</td><td>67.4</td></tr>
<tr><td>BoN</td><td>85.8</td><td>75.6</td><td>49.0</td><td>95.1</td><td>65.0</td><td>33.3</td><td>40.0</td><td>63.4</td></tr>
<tr><td><b>Ours</b></td><td><b>92.8</b></td><td><b>82.9</b></td><td><b>61.9</b></td><td>95.8</td><td><b>87.5</b></td><td><b>43.3</b></td><td><b>66.7</b></td><td><b>75.8</b></td></tr>
<tr><td rowspan="6">Qwen3-4B</td><td>Baseline</td><td>85.4</td><td>75.6</td><td>49.0</td><td>94.2</td><td>65.0</td><td>23.3</td><td>30.0</td><td>60.4</td></tr>
<tr><td>Majority</td><td>88.6</td><td>79.5</td><td>53.2</td><td><b>95.5</b></td><td>82.5</td><td>26.7</td><td>50.0</td><td>68.0</td></tr>
<tr><td>DV</td><td>88.6</td><td>78.4</td><td>51.3</td><td>95.1</td><td>80.0</td><td>30.0</td><td>46.7</td><td>67.2</td></tr>
<tr><td>SCoP</td><td>87.8</td><td>80.3</td><td>55.6</td><td>93.5</td><td>82.5</td><td>26.7</td><td>40.0</td><td>66.6</td></tr>
<tr><td>BoN</td><td>87.4</td><td>76.4</td><td>50.1</td><td>94.1</td><td>72.5</td><td>26.7</td><td>50.0</td><td>65.3</td></tr>
<tr><td><b>Ours</b></td><td><b>90.6</b></td><td><b>81.8</b></td><td><b>57.9</b></td><td>94.5</td><td><b>87.5</b></td><td><b>43.3</b></td><td>56.7</td><td><b>73.2</b></td></tr>
<tr><td rowspan="6">DS-Llama-8B</td><td>Baseline</td><td>80.2</td><td>74.0</td><td>46.4</td><td>85.0</td><td>67.5</td><td>30.0</td><td>40.0</td><td>60.4</td></tr>
<tr><td>Majority</td><td>84.6</td><td><b>79.8</b></td><td>51.6</td><td>87.5</td><td>80.0</td><td>33.3</td><td>46.7</td><td>66.2</td></tr>
<tr><td>DV</td><td>85.8</td><td>76.9</td><td>51.0</td><td>87.5</td><td>77.5</td><td>33.3</td><td>46.7</td><td>65.5</td></tr>
<tr><td>SCoP</td><td><b>88.2</b></td><td>78.2</td><td>51.9</td><td>89.0</td><td><b>85.0</b></td><td>33.3</td><td>40.0</td><td>66.5</td></tr>
<tr><td>BoN</td><td>79.0</td><td>78.8</td><td><b>55.3</b></td><td>88.8</td><td>75.0</td><td>30.0</td><td>43.3</td><td>64.3</td></tr>
<tr><td><b>Ours</b></td><td>88.4</td><td>81.3</td><td>54.7</td><td><b>91.2</b></td><td><b>85.0</b></td><td>33.0</td><td><b>50.0</b></td><td><b>69.4</b></td></tr>
</tbody>
</table>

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
<tr><td>BoN</td><td>85.4</td><td>80.7</td><td>72.0</td><td>61.4</td><td>74.9</td></tr>
<tr><td><b>Ours</b></td><td><b>87.8</b></td><td><b>81.1</b></td><td><b>71.7</b></td><td><b>61.7</b></td><td><b>75.6</b></td></tr>
<tr><td rowspan="6">DS-Llama-8B</td><td>Baseline</td><td>44.5</td><td>37.8</td><td>31.7</td><td>26.7</td><td>35.2</td></tr>
<tr><td>Majority</td><td>48.2</td><td>42.9</td><td>32.8</td><td>27.1</td><td>37.8</td></tr>
<tr><td>DV</td><td>47.9</td><td>41.7</td><td>32.8</td><td>26.6</td><td>37.3</td></tr>
<tr><td>SCoP</td><td>43.7</td><td>38.3</td><td>31.2</td><td>25.9</td><td>34.8</td></tr>
<tr><td>BoN</td><td>52.8</td><td>44.8</td><td>34.0</td><td>28.1</td><td>40.0</td></tr>
<tr><td><b>Ours</b></td><td><b>54.3</b></td><td><b>47.0</b></td><td><b>38.4</b></td><td><b>31.2</b></td><td><b>42.7</b></td></tr>
<tr><td rowspan="6">Qwen2.5-Coder-7B-Instruct</td><td>Baseline</td><td>86.6</td><td>82.3</td><td>82.5</td><td>70.1</td><td>80.4</td></tr>
<tr><td>Majority</td><td>88.1</td><td>82.6</td><td>83.9</td><td>69.5</td><td>81.0</td></tr>
<tr><td>DV</td><td>88.1</td><td>82.1</td><td>83.6</td><td>69.1</td><td>80.7</td></tr>
<tr><td>SCoP</td><td>87.1</td><td>82.2</td><td>81.7</td><td>68.4</td><td>79.9</td></tr>
<tr><td>BoN</td><td>87.9</td><td>82.8</td><td>85.2</td><td>73.0</td><td>82.2</td></tr>
<tr><td><b>Ours</b></td><td><b>89.0</b></td><td><b>83.5</b></td><td><b>87.8</b></td><td><b>73.5</b></td><td><b>83.5</b></td></tr>
</tbody>
</table>

- 📈 **+3–7%** absolute accuracy over Majority Voting, Dynamic Voting, Best-of-N, and SCoP on math reasoning
- ⚡ Uses only **~40–70%** of the maximum sampling budget while matching or exceeding baselines
- 🧪 Generalizes to **code generation** without retuning, using functional/logical equivalence instead of exact-match for disagreement detection

<div align="center">
<img src="assets/lower_samplings.png" width="48%">
<img src="assets/lower_tokens.png" width="48%">
</div>

Ablations confirm both components matter: rewriting alone helps most on hard instances, majority voting alone helps most on easy ones, and combining both yields the best accuracy–efficiency trade-off (see paper §5.1).

---

## 🚀 Quick Start

### Installation

```bash
conda create -n DiSR python==3.9
conda activate DiSR
pip install -r requirements.txt
```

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
  title={When to Vote, When to Rewrite: Disagreement-Guided Strategy Routing for Test-Time Scaling},
  author={Lin, Zhimin and Ji, Yixin and Li, Jinpeng and Luo, Yu and Li, Dong and Fang, Junhua and Li, Juntao and Zhang, Min},
  journal={arXiv preprint arXiv:2604.26644},
  year={2026}
}
```

---

## ⭐ Acknowledgement

We use [vLLM](https://github.com/vllm-project/vllm) for inference and build our evaluation pipeline on top of [Qwen2.5-Math](https://github.com/QwenLM/Qwen2.5-Math/tree/main/evaluation).
