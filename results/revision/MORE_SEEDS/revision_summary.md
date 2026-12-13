# Revision experiment MORE_SEEDS

|                             |   mean |   std |   count |   mean_paper |   std_paper |   count_paper |   delta |
|:----------------------------|-------:|------:|--------:|-------------:|------------:|--------------:|--------:|
| ('Features+GBM', 'CWRU L0') |  100   |   0   |       7 |        100   |         0   |             3 |     0   |
| ('Features+GBM', 'CWRU L3') |   63.6 |   0.9 |       7 |         63.2 |         1.4 |             3 |     0.4 |
| ('Features+GBM', 'PU A2R')  |   49.6 |   6.8 |       7 |         43.3 |         1.9 |             3 |     6.3 |
| ('Features+GBM', 'PU L0')   |   99.9 |   0.1 |       7 |         99.9 |         0.1 |             3 |    -0   |
| ('Features+GBM', 'PU L3')   |   46.8 |  10.4 |       7 |         55.7 |        16.2 |             3 |    -8.9 |
| ('Features+GBM', 'PU X')    |   45.2 |   6.2 |       7 |         46.8 |        10.1 |             3 |    -1.6 |
| ('OASIS-Lite', 'CWRU L0')   |   80.7 |   0.6 |       7 |         81.3 |         0.1 |             3 |    -0.6 |
| ('OASIS-Lite', 'CWRU L3')   |   34.1 |   1.4 |       7 |         34.3 |         3.7 |             3 |    -0.2 |
| ('OASIS-Lite', 'PU A2R')    |   54.9 |   2.5 |       7 |         52.1 |         3   |             3 |     2.8 |
| ('OASIS-Lite', 'PU L0')     |   64.7 |   1.5 |       7 |         64.6 |         0.5 |             3 |     0   |
| ('OASIS-Lite', 'PU L3')     |   52.7 |   7.6 |       7 |         55.3 |         1.8 |             3 |    -2.5 |
| ('OASIS-Lite', 'PU X')      |   47.1 |   7.3 |       7 |         51.9 |         1.2 |             3 |    -4.8 |
| ('Raw+WDCNN', 'CWRU L0')    |   99.9 |   0   |       7 |         99.8 |         0.1 |             3 |     0.1 |
| ('Raw+WDCNN', 'CWRU L3')    |   58.5 |   4   |       7 |         56.7 |         2.4 |             3 |     1.8 |
| ('Raw+WDCNN', 'PU A2R')     |   43.1 |   3.1 |       7 |         43.1 |         3.6 |             3 |     0   |
| ('Raw+WDCNN', 'PU L0')      |   91.8 |   1.1 |       7 |         91   |         0.3 |             3 |     0.8 |
| ('Raw+WDCNN', 'PU L3')      |   44.1 |  17.8 |       7 |         51.6 |         6.5 |             3 |    -7.5 |
| ('Raw+WDCNN', 'PU X')       |   41.4 |  12.2 |       7 |         45.4 |         6.2 |             3 |    -4   |

## All 10 seeds
|                             |   mean |   std |   count |
|:----------------------------|-------:|------:|--------:|
| ('Features+GBM', 'CWRU L0') |  100   |   0   |      10 |
| ('Features+GBM', 'CWRU L1') |  100   |   0   |       3 |
| ('Features+GBM', 'CWRU L2') |   98.8 |   0.4 |       3 |
| ('Features+GBM', 'CWRU L3') |   63.5 |   1   |      10 |
| ('Features+GBM', 'PU A2R')  |   47.7 |   6.4 |      10 |
| ('Features+GBM', 'PU L0')   |   99.9 |   0.1 |      10 |
| ('Features+GBM', 'PU L1')   |   99.8 |   0.2 |       3 |
| ('Features+GBM', 'PU L3')   |   49.5 |  12.2 |      10 |
| ('Features+GBM', 'PU X')    |   45.7 |   7   |      10 |
| ('OASIS-Lite', 'CWRU L0')   |   80.9 |   0.6 |      10 |
| ('OASIS-Lite', 'CWRU L1')   |   73.8 |   0.8 |       3 |
| ('OASIS-Lite', 'CWRU L2')   |   72   |   0.4 |       3 |
| ('OASIS-Lite', 'CWRU L3')   |   34.2 |   2.1 |      10 |
| ('OASIS-Lite', 'PU A2R')    |   54.1 |   2.8 |      10 |
| ('OASIS-Lite', 'PU L0')     |   64.6 |   1.3 |      10 |
| ('OASIS-Lite', 'PU L1')     |   62.3 |   0.2 |       3 |
| ('OASIS-Lite', 'PU L3')     |   53.5 |   6.4 |      10 |
| ('OASIS-Lite', 'PU X')      |   48.6 |   6.4 |      10 |
| ('Raw+WDCNN', 'CWRU L0')    |   99.9 |   0.1 |      10 |
| ('Raw+WDCNN', 'CWRU L1')    |   99   |   0.2 |       3 |
| ('Raw+WDCNN', 'CWRU L2')    |   96.1 |   0.5 |       3 |
| ('Raw+WDCNN', 'CWRU L3')    |   58   |   3.5 |      10 |
| ('Raw+WDCNN', 'PU A2R')     |   43.1 |   3.1 |      10 |
| ('Raw+WDCNN', 'PU L0')      |   91.6 |   1   |      10 |
| ('Raw+WDCNN', 'PU L1')      |   78.5 |   2   |       3 |
| ('Raw+WDCNN', 'PU L3')      |   46.4 |  15.3 |      10 |
| ('Raw+WDCNN', 'PU X')       |   42.6 |  10.6 |      10 |

Friedman over 80 seed-level leakage-free blocks (GBM, WDCNN, OASIS-Lite): chi2=5.43, p=0.0664; mean ranks {'gbm': 1.8, 'oasis_noimg': 2.16, 'wdcnn': 2.04}