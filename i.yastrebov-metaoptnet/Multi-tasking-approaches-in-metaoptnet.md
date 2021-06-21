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

| Model                                  | 1-shot 5-way      | 5-shot 5-way       | 10-shot 5-way      |
| -------------------------------------- | ----------------- | ------------------ | ------------------ |
| reproduced                             | 35.68±0.54%       | 48.93±0.55%        | 54.95±0.57%        |
| spsa                                   | 35.53±0.55%       | 48.36±0.57%        | **55.43±0.54%**    |
| spsa tracking                          | **35.91±0.55%**   | 48.36±0.57%        | 54.64±0.56%        |
| spsa tracking a=0.07, b=5              | 35.23±0.53%       | 48.76±0.56%        | 55.27±0.57%        |
| spsa tracking a=0.07, b=5 decrease     | 35.81±0.53%       | 49.62±0.55%        | 55.71±0.58%        |
| spsa half epoch                        | 36.02±0.55%       | 49.14±0.56%        |                    |
| gradient weights                       | **35.88±0.55%**   | **49.41±0.54%**    | 54.29±0.53%        |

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
