Accuracy metrics for most common few-shot datasets:

## Omniglot

| Model                 | 1-shot 5-way | 5-shot 5-way      | 1-shot 20-way     | 5-shot 20-way     |
| --------------------- | ------------ | ----------------- | ----------------- | ----------------- |
| MAML (as desc in [1]) | 98.7%        | 99.9%             | 95.8%             | 98.9%             |
| MAML (reproduced)     | 98.4%        | 99.4%<sup>1</sup> | 91.0%<sup>1</sup> | 94.4%<sup>1</sup> |

<br/> <br/>

## CIFAR-FS

| Model                      | 1-shot 2-way      | 5-shot 2-way      | 1-shot 5-way | 5-shot 5-way      |
| -------------------------- | ----------------- | ----------------- | ------------ | ----------------- |
| MAML (as desc in [2])      | 82.8%             | 88.3%             | 58.9%        | 71.5%             |
| MAML (reproduced)          | 75.5%             | 84.8%             | 55.1%        | 70.4%             |
| MAML (spsa-delta)          | 74.9%             | **85.7%**         | 54.2%        | 68.9%             |
| MAML (spsa-from-sin)       | 74.3%             | 84.1%             | 54.8%        | **70.8%**         |
| MAML (spsa-track-from-sin) | 75.3%             | **85.1%**         | 54.1%        | **71.1%**         |
| MAML (sin)                 | 73.6%             | 84.2%             | **55.3%**    | **70.9%**         |
| MAML (sin-rare)            | 75.0%             | **85.2%**         | 54.9%        | 69.4%             |

<br/> <br/>

## FewShot-Cifar100 <sup>3</sup>

| Model                       | 1-shot 5-way      | 5-shot 5-way       | 10-shot 5-way      |
| --------------------------- | ----------------- | ------------------ | ------------------ |
| MAML (reproduced)           | 34.1%             | 46.8%              | 51.5%              |
| MAML (spsa-delta)           | 33.6%             | 45.5%              | 49.2%              |
| MAML (spsa-from-sin)        | **35.5%**         | **47.1%**          | 50.4%              |
| MAML (spsa--track-from-sin) | **35.9**          | **47.8%**          | **51.0%**          |
| MAML (sin)                  | **34.7%**         | **46.9%**          | **51.8%**          |
| MAML (sin-rare)             | **34.7%**         | **46.4%**          | **51.9%**          |

<br/> <br/>

## MiniImageNet


| Model             | 1-shot 2-way      | 5-shot 2-way       | 1-shot 5-way       | 5-shot 5-way        |
| ----------------- | ----------------- | ------------------ | ------------------ | ------------------- |
| MAML              | 74.9% [2]         | 84.4% [2]          | 48.70% [1]         | 63.11% [1]          |
| MAML (reproduced) |                   | 71.12%<sup>2</sup> | 47.12%<sup>2</sup> | 63.15% <sup>2</sup> |

<br/> <br/>

## References
1. Chelsea Finn, Pieter Abbeel, Sergey Levine. "Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks." arXiv preprint arXiv:1703.03400 (2017).
2. Bertinetto, Luca, et al. "Meta-learning with differentiable closed-form solvers." arXiv preprint arXiv:1805.08136 (2018).

## Notes

<sup>1</sup> Batch sizes have been decreased to reduce GPU memory usage. See scripts for exact configuration  
<sup>2</sup> Preliminary results
<sup>3</sup> Original model hasn't been tested previously in literature on FewShot-Cifar100