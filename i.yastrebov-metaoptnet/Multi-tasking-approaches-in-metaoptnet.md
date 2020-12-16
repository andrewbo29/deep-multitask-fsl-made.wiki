Accuracy metrics for few-shot datasets:

## CIFAR-FS 5-way

| Model                 | 1-shot       | 5-shot            |
| --------------------- | ------------ | ----------------- |
| MetaOptNet [1]        | 72.8 ± 0.7   | 85.0 ± 0.5        |
| MetaOptNet (repr.)    | 72.2 ± 0.5   | 84.6 ± 0.5        |

<br/> <br/>

## FC-100 5-way


| Model                 | 1-shot       | 5-shot            |
| --------------------- | ------------ | ----------------- |
| MetaOptNet [1]        | 47.2 ± 0.6   | 62.5 ± 0.6        |
| MetaOptNet (repr.)    | 41.4 ± 0.5   | 55.4 ± 0.6        |

<br/> <br/>

## MetaOptNet


| Dataset (5-way, 5-shot train, 5-shot test) | CIFAR-FS         | FC-100         |
| ------------------------------------------ | ---------------- | -------------- |
| MetaOptNet [1]                             | 84.2 ± 0.5       | - (55.5 ± 0.6) |
| MetaOptNet (reproduced)                    | 84.1 ± 0.5       | 53.9 ± 0.6     |
| MetaOptNet (MTL)                           | 84.6 ± 0.5       | 54.7 ± 0.6     |

<br/> <br/>

## References
1. Kwonjoon Lee, Subhransu Maji, Avinash Ravichandran, Stefano Soatto. "Meta-Learning with Differentiable Convex Optimization." arXiv preprint arXiv:1904.03758 (2019).
