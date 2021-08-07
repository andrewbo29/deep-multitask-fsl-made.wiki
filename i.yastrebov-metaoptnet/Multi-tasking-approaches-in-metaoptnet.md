Accuracy metrics for few-shot datasets:

## CIFAR-FS 5-way

| Model                 | 1-shot       | 5-shot            |
| --------------------- | ------------ | ----------------- |
| MetaOptNet [1]        | 72.8 ± 0.7   | 85.0 ± 0.5        |
| MetaOptNet (repr.)    | 72.2 ± 0.5   | 84.6 ± 0.5        |

<br/> <br/>

| Model                                             | 1-shot 5-way      | 5-shot 5-way       | 10-shot 5-way      |
| ------------------------------------------------- | ----------------- | ------------------ | ------------------ |
| --pretrain 60                                     | 58.89±0.78%       | 76.43±0.55%        | 80.31±0.52%        |
|                                                   | **59.57±0.75%**   | 76.17±0.57%        | **80.36±0.51%**    |
| --epoch-spsa                                      | **59.69±0.76%**   | **76.64±0.54%**    |                    |
| --tracking                                        | **59.08±0.76%**   | 76.12±0.55%        | **80.54±0.51%**    |
| spsa tracking base decrease both                  | **59.18±0.75%**   | **76.74±0.58%**    | **80.61±0.49%**    |
| --tracking --alpha 0.07 --beta 5                  | **59.82±0.74%**   | **76.51±0.57%**    | **80.33±0.51%**    |
| --tracking --alpha 0.01 --beta 5 --decrease-alpha | **59.20±0.75%**   | **76.65±0.56%**    |                    |
| --coarse --super-coarse                           | **59.10±0.76%**   | 76.21±0.55%        | 79.85±0.52%        |
| --half-spsa                                       | **59.31±0.75%**   | **76.70±0.58%**    | 79.96±0.53%        |
| --train-weights --train-weights-layer             | **59.39±0.76%**   | 76.00±0.54%        | 79.94±0.52%        |
| --train-weights --train-weights-opt               | **59.77±0.77%**   | 76.43±0.54%        | **80.63±0.51%**    |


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
| spsa tracking a=0.07, b=5              | **36.06±0.54%**   | 48.55±0.58%        | 54.01±0.54%        |
| spsa tracking a=0.07, b=5 decrease     | **35.81±0.53%**   | **49.30±0.56%**    | 53.64±0.56%        |
| spsa coarse                            | **35.88±0.55%**   | **49.04±0.57%**    | 53.86±0.56%        |
| spsa half epoch                        | **35.98±0.55%**   | 48.79±0.55%        | **55.08±0.57%**    |
| --train-weights --train-weights-layer  | 35.54±0.54%       | 48.59±0.56%        | 54.07±0.56%        |
| --train-weights --train-weights-opt    |                   | 48.74±0.56%        | **55.60±0.57%**    |

<br/> <br/>

## MetaOptNet


| Dataset (5-way, 5-shot train, 5-shot test) | CIFAR-FS         | FC-100         |
| ------------------------------------------ | ---------------- | -------------- |
| MetaOptNet [1]                             | 84.2 ± 0.5       | - (55.5 ± 0.6) |
| MetaOptNet (reproduced)                    | 84.1 ± 0.5       | 53.9 ± 0.6     |
| MetaOptNet (MTL)                           | 84.6 ± 0.5       | 54.7 ± 0.6     |

<br/> <br/>

## MiniImageNet

| Model                                  | 1-shot 2-way      | 5-shot 2-way       | 1-shot 5-way       | 5-shot 5-way        |
| -------------------------------------- | ----------------- | ------------------ | ------------------ | ------------------- |
| --pretrain 60                          |                   |                    | 50.02±0.66%        | 67.42±0.53%         |
|                                        |                   |                    | 49.79±0.62%        | 67.29±0.53%         |
| --tracking                             |                   |                    | **50.06±0.64%**    | **67.58±0.54%**     |
| --train-weights --train-weights-opt    |                   |                    | **50.17±0.63%**    | **67.96±0.51%**     |


## References
1. Kwonjoon Lee, Subhransu Maji, Avinash Ravichandran, Stefano Soatto. "Meta-Learning with Differentiable Convex Optimization." arXiv preprint arXiv:1904.03758 (2019).
