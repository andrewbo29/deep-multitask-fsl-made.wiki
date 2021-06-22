# Top Results

## Overall

### CIFAR-FS

| Description                | 1-shot 2-way              | 5-shot 2-way                 | 1-shot 5-way                 | 5-shot 5-way           |
| -------------------------- | ------------------------- | ---------------------------- | ---------------------------- | ---------------------- |
| reproduced                 | 74.8%                     | 87.4%                        | 54.5%                        | 71.1%                  |
| spsa-best                  | 76.4%                     | 88.0%                        | 55.5%                        | 72.6%                  |
| improvement                | +1.6%                     | +0.6%                        | +1.0%                        | +1.5%                  |
| which run                  | 67-08+weight-norm-100     | 18+weight-norm-100           | 22-spsa-per-coarse-skip-base | 11-spsa-per-class-base |

### FewShot-Cifar100

| Description                | 1-shot 5-way              | 5-shot 5-way                 | 10-shot 5-way         |
| -------------------------- | ------------------------- | ---------------------------- | --------------------- |
| reproduced                 | 36.4%                     | 49.8%                        | 54.7%                 |
| spsa-best                  | 38.3%                     | 50.8%                        | 56.3%                 |
| improvement                | +1.9%                     | +1.0%                        | +1.6%                 |
| which run                  | 25-09+alpha=0.07,beta=5.0 | 22-spsa-per-coarse-skip-base | 70-67+step=7,mult=0.3 |


## Omniglot

| Model                 | 1-shot 5-way | 5-shot 5-way      | 1-shot 20-way     | 5-shot 20-way     |
| --------------------- | ------------ | ----------------- | ----------------- | ----------------- |
| MAML (as desc in [1]) | 98.7%        | 99.9%             | 95.8%             | 98.9%             |
| MAML (reproduced)     | 98.4%        | 99.4%<sup>1</sup> | 91.0%<sup>1</sup> | 94.4%<sup>1</sup> |

<br/> <br/>


## CIFAR-FS

|  #  | Model                      | 1-shot 2-way      | 5-shot 2-way      | 1-shot 5-way | 5-shot 5-way      |
| --- | -------------------------- | ----------------- | ----------------- | ------------ | ----------------- |
|     | as desc in [2]             | 82.8%             | 88.3%             | 58.9%        | 71.5%             |
| 01  | reproduced                 | 74.8%             | 87.4%             | 54.5%        | 71.1%             |
| 02  | spsa-delta                 | **75.0%**         | 85.4%             | **55.0%**    | 69.5%             |
| 03  | sin                        | **75.7%**         | 86.0%             | **55.4%**    | 68.6%             |
| 04  | rare-sin                   | 74.2%             | 84.2%             | 53.1%        | 70.3%             |
| 05  | spsa-from-sin              | 74.7%             | 85.3%             | 54.3%        | 70.2%             |
| 06  | spsa-track-from-sin        | 73.9%             | 84.4%             | **54.8%**    | 70.0%             |
| 07  | spsa-track                 | **75.1%**         | 85.7%             | 54.3%        | 69.5%             |
| 08  | spsa-from-base             | 74.5%             | 86.6%             | **54.6%**    | 70.9%             |
| 09  | spsa-track-base            | 72.6%             | 86.7%             | 54.3%        | 70.0%             |
| 10  | sin-from-base              | 74.6%             | 85.8%             | 54.3%        | **72.3%**         |
| 11  | spsa-per-class-base        | 74.1%             | 87.2%             | 54.4%        | **72.6%**         |
| 12  | coarse-sampling-from-base  | 73.8%             | 85.3%             | 54.1%        | 70.1%             |
| 13  | coarse-spsa-from-base      | 74.3%             | 84.1%             | **54.6%**    | 71.1%             |
| 14  | coarse-sin-from-base       | 73.9%             | 84.2%             | 53.6%        | **71.2%**         |
| 15  | coarse-spsa-tr-gl-base     | 74.0%             | 83.8%             | **54.6%**    | 69.9%             |
| 16  | coarse-spsa                | 73.9%             | 83.3%             | 53.3%        | 69.0%             |
| 17  | spsa-per-class             | **76.1%**         | 87.4%             | 54.1%        | 70.1%             |
| 18  | spsa-per-coarse-base       | 73.2%             | **87.6%**         | **54.8%**    | **71.5%**         |
| 19  | spsa-coarse-mt8-base       | 74.8%             | 86.6%             | **54.6%**    | **71.2%**         |
| 20  | spsa-coarse-mt10-base      | **75.3%**         | 87.1%             | **54.9%**    | **71.5%**         |
| 21  | spsa-per-coarse-class      | **75.3%**         | 85.0%             | 50.7%        | 69.0%             |
| 22  | spsa-per-coarse-skip-base  | 74.6%             | 87.2%             | **55.5%**    | **71.2%**         |
| 23  | 18+alpha=0.07, beta=5.0    | 74.7%             | 86.6%             | **54.8%**    | 69.2%             |
| 24  | 08+alpha=0.07, beta=5.0    | **75.2%**         | 86.7%             | 53.4%        | **72.0%**         |
| 25  | 09+alpha=0.07, beta=5.0    | 73.4%             | 86.9%             | 52.8%        | **71.4%**         |
| 26  | spsa-per-coarse-skip       | **75.9%**         | 85.4%             | 53.3%        | 69.3%             |
| 60  | 25+weight-norm-100         | 74.5%             | 87.2%             | 54.0%        | **71.3%**         |
| 66  | 18+weight-norm-100         | 74.4%             | **88.0%**         | 54.3%        | **71.7%**         |
| 67  | 08+weight-norm-100         | **76.4%**         | **87.9%**         | **54.7%**    | **71.4%**         |
| 68  | 09+weight-norm-100         | 72.3%             | 86.5%             | 53.7%        | 71.0%             |
| 69  | 66+step=7,mult=0.3         | **75.1%**         | 86.4%             | 53.7%        | 70.6%             |
| 70  | 67+step=7,mult=0.3         | 74.5%             | 87.2%             | **54.7%**    | **71.5%**         |
| 71  | 68+step=7,mult=0.3         | **75.5%**         | 86.5%             | **54.9%**    | **72.2%**         |

<br/> <br/>

## FewShot-Cifar100 <sup>3</sup>

|  #  | Model                      | 1-shot 5-way      | 5-shot 5-way       | 10-shot 5-way      |
| --- | -------------------------- | ----------------- | ------------------ | ------------------ |
| 01  | reproduced                 | 36.4%             | 49.8%              | 54.7%              |
| 02  | spsa-delta                 | 34.9%             | 47.5%              | **54.8%**          |
| 03  | sin                        | 34.2%             | **49.9%**          | 52.5%              |
| 04  | rare-sin                   | 34.7%             | 48.2%              | 53.6%              |
| 05  | spsa-from-sin              | 34.3%             | 48.3%              | 54.5%              |
| 06  | spsa-track-from-sin        | 34.5%             | 48.3%              | 54.5%              |
| 07  | spsa-track                 | 35.3%             | 47.6%              | 54.7%              |
| 08  | spsa-from-base             | 36.4%             | 48.9%              | **55.6%**          |
| 09  | spsa-track-base            | 36.0%             | **50.0%**          | **56.0%**          |
| 10  | sin-from-base              | 36.3%             | 49.0%              | 54.3%              |
| 11  | spsa-per-class-base        | 35.9%             | 49.0%              | 54.6%              |
| 12  | coarse-sampling-from-base  | 35.3%             | 50.1%              | **54.8%**          |
| 13  | coarse-spsa-from-base      | **36.6%**         | 49.6%              | **55.7%**          |
| 14  | coarse-sin-from-base       | 35.5%             | 49.1%              | 53.8%              |
| 15  | coarse-spsa-tr-gl-base     | 36.0%             | 49.5%              | 52.9%              |
| 16  | coarse-spsa                | 35.7%             | 48.9%              | 53.7%              |
| 17  | spsa-per-class             | **36.5%**         | 48.8%              | **54.9%**          |
| 18  | spsa-per-coarse-base       | **36.5%**         | 49.4%              | 54.3%              |
| 19  | spsa-coarse-mt8-base       | **36.6%**         | 49.6%              | **55.0%**          |
| 20  | spsa-coarse-mt10-base      | **37.0%**         | 49.8%              | N/A                |
| 21  | spsa-per-coarse-class      | N/A               | N/A                | 53.6%              |
| 22  | spsa-per-coarse-skip-base  | 35.9%             | **50.8%**          | 54.3%              |
| 23  | 18+alpha=0.07,beta=5.0     | 35.9%             | 48.4%              | **55.1%**          |
| 24  | 08+alpha=0.07,beta=5.0     | **36.8%**         | 49.1%              | 54.3%              |
| 25  | 09+alpha=0.07,beta=5.0     | **38.3%**         | 49.5%              | **54.8%**          |
| 26  | spsa-per-coarse-skip       | 34.5%             | 49.4%              | 54.5%              |
| 27  | 26+skip-first              | 36.2%             | 49.2%              | 54.4%              |
| 28  | 09+alpha=0.7,beta=5.0      | 36.3%             | 48.5%              | 53.5%              |
| 29  | 09+alpha=0.01,beta=5.0     | **36.6%**         | 49.1%              | 53.6%              |
| 30  | 09+alpha=0.07,beta=12.0    | **36.7%**         | 48.8%              | **54.9%**          |
| 31  | 09+alpha=0.07,beta=2.0     | **37.0%**         | 48.4%              | 54.2%              |
| 32  | 19+alpha=0.07,beta=5.0     | 36.1%             | 49.3%              | **55.3%**          |
| 33  | 20+alpha=0.07,beta=5.0     | **36.7%**         | **50.1%**          | N/A                |
| 34  | 22+alpha=0.07,beta=5.0     | **36.6%**         | 48.9%              | 54.2%              |
| 35  | 13+alpha=0.07,beta=5.0     | 35.7%             | 49.0%              | **54.8%**          |
| 36  | 18+spsa-iterleaved         | **37.0%**         | 48.5%              | 54.4%              |
| 37  | 08+spsa-iterleaved         | 34.7%             | 47.5%              | **55.0%**          |
| 38  | 09+spsa-iterleaved         | 36.1%             | 48.9%              | 54.6%              |
| 39  | 19+spsa-iterleaved         | **36.8%**         | 49.0%              | **54.9%**          |
| 40  | 20+spsa-iterleaved         | **37.0%**         | 49.0%              | N/A                |
| 41  | 13+spsa-iterleaved         | **36.5%**         | 49.2%              | 54.5%              |
| 42  | spsa-track-100-10          | 35.7%             | 48.5%              | 52.9%              |
| 43  | spsa-track-50-50           | **36.6%**         | 49.2%              | 52.9%              |
| 44  | spsa-track-100-100         | **36.9%**         | 48.7%              | 54.5%              |
| 45  | spsa-track-1000-100        | **36.8%**         | 49.5%              | **54.8%**          |
| 46  | 25+spsa-200-20             | 36.1%             | 49.4%              | **55.5%**          |
| 47  | 17+spsa-500-50             | 36.1%             | 49.3%              | **55.6%**          |
| 48  | 09+alpha=0.07,beta=0.3     | **36.5%**         | **50.0%**          | 51.7%              |
| 49  | 09+alpha=0.07,beta=20      | 36.1%             | 48.6%              | **55.1%**          |
| 50  | 18+alpha=0.007,beta=0.01   | 36.0%             | 49.1%              | **55.0%**          |
| 51  | 18+alpha=exp0.07,beta=5.0  | **36.5%**         | 49.0%              | 53.8%              |
| 52  | 08+alpha=exp0.07,beta=5.0  | 35.5%             | 49.3%              | 53.4%              |
| 53  | 09+alpha=exp0.07,beta=5.0  | 36.0%             | **50.1%**          | 54.0%              |
| 54  | 18+alpha=exp2.0,beta=5.0   | **37.0%**         | 48.4%              | 53.6%              |
| 55  | 08+alpha=exp2.0,beta=5.0   | 35.7%             | 48.6%              | 52.2%              |
| 56  | 09+alpha=exp2.0,beta=5.0   | 36.4%             | 49.0%              | 53.6%              |
| 57  | 18+alpha=0.07,beta=exp5.0  | 35.7%             | **50.2%**          | 54.1%              |
| 58  | 08+alpha=0.07,beta=exp5.0  | 36.2%             | 47.6%              | 54.2%              |
| 59  | 09+alpha=0.07,beta=exp5.0  | 35.4%             | 47.7%              | 54.3%              |
| 60  | 25+weight-norm-100         | **36.7%**         | **49.9%**          | **55.7%**          |
| 61  | 25+weight-norm-50          | **37.4%**         | 49.4%              | **55.2%**          |
| 62  | 25+weight-norm-200         | 36.2%             | 49.5%              | **55.0%**          |
| 63  | 25+weight-norm-15          | **36.6%**         | **50.1%**          | 54.7%              |
| 64  | 25+weight-norm-1           | 35.9%             | **50.4%**          | 54.4%              |
| 65  | 25+weight-norm-1k          | **36.6%**         | 49.4%              | 54.5%              |
| 66  | 18+weight-norm-100         | 36.1%             | 49.5%              | 54.3%              |
| 67  | 08+weight-norm-100         | **36.6%**         | 49.2%              | **54.8%**          |
| 68  | 09+weight-norm-100         | **37.1%**         | 49.4%              | 54.7%              |
| 69  | 66+step=7,mult=0.3         | 36.1%             | 47.8%              | **55.0%**          |
| 70  | 67+step=7,mult=0.3         | 34.8%             | 49.8%              | **56.3%**          |
| 71  | 68+step=7,mult=0.3         | **37.6%**         | **50.4%**          | **55.3%**          |


<br/> <br/>


## MiniImageNet


|  #  | Model             | 1-shot 2-way      | 5-shot 2-way       | 1-shot 5-way       | 5-shot 5-way        |
| --- | ----------------- | ----------------- | ------------------ | ------------------ | ------------------- |
|     | MAML              | 74.9% [2]         | 84.4% [2]          | 48.70% [1]         | 63.11% [1]          |
| 01  | reproduced        | 73.2%             | 83.6%              | 45.9%              | 63.4%               |

<br/> <br/>

## References
1. Chelsea Finn, Pieter Abbeel, Sergey Levine. "Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks." arXiv preprint arXiv:1703.03400 (2017).
2. Bertinetto, Luca, et al. "Meta-learning with differentiable closed-form solvers." arXiv preprint arXiv:1805.08136 (2018).

## Notes

<sup>1</sup> Batch sizes have been decreased to reduce GPU memory usage. See scripts for exact configuration  
<sup>2</sup> Preliminary results
<sup>3</sup> Original model hasn't been tested previously in literature on FewShot-Cifar100