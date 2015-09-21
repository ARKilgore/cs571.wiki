# POS Tagging Approaches
I attempted adagrad and adadelta with mini batch as well as L2 regularization and perceptron. By far the most accurate of these were adagrad (97.11%) and adadelta (97.19%). The other two were below 97%, so we will be focusing on ways to improve adagrad and adadelta.

I tried using extra features for each (looking one farther ahead and behind for word form, word shape, pos tag and ambiguity class features). By this approach adagrad increased to 97.14% and adadelta increased to 97.20%. 

Increasing the bias (had to manually create bias because the function to create bias was not present in .jar file, used 0 for most experiments) made results worse.

Lowering the feature and label cutoffs (5 and 5 were used for most experiments, for this experiment set 4 and 4 were used) increased adadelta accuracy to 97.20%.

Using averaging decreased my results in both adagrad and adadelta approaches.

The best results I was able to achieve was adadelta-mini-batch with bias 0 and no averaging with label/feature cutoffs of 5 OR larger sized windows for feature extraction on 1-gram features: 97.20%

##Full Data
AdaDelta
Training: 0

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 275649
  1: 96.24
  2: 96.86
  3: 97.05
  4: 97.12
  5: 97.14
  6: 97.17
  7: 97.19

Training: 1

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 276253
  1: 97.18
  2: 97.19

Training: 2

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 276288
  1: 97.18
  2: 97.19

Training: 3

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 276324
  1: 97.16
  2: 97.16
  3: 97.17

Final score: 97.19

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 96.92

Training: 1

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188952
  1: 97.10

Training: 2

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189059
  1: 97.11

Training: 3

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189105
  1: 97.01

Final score: 97.11

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

Perceptron: average = false, learning rate = 0.01, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 95.69

Training: 1

Perceptron: average = false, learning rate = 0.01, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189487
  1: 95.64

Final score: 95.69


------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

Liblinear L2-SVC: loss = 1, cost = 0.1, tolerance = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
- label =  1, epochs = 1000
- label =  0, epochs = 1000
- label =  2, epochs = 1000
- label =  3, epochs = 1000
- label =  4, epochs = 1000
- label =  5, epochs = 1000
- label =  6, epochs = 1000
- label =  7, epochs = 1000
- label =  9, epochs = 1000
- label = 10, epochs = 1000
- label =  8, epochs = 1000
- label = 11, epochs = 1000
- label = 13, epochs = 1000
- label = 14, epochs = 1000
- label = 12, epochs = 1000
- label = 16, epochs = 1000
- label = 17, epochs = 1000
- label = 15, epochs = 1000
- label = 19, epochs = 1000
- label = 20, epochs = 1000
- label = 21, epochs = 1000
- label = 18, epochs = 1000
- label = 22, epochs = 1000
- label = 23, epochs = 1000
- label = 24, epochs = 1000
- label = 26, epochs = 1000
- label = 25, epochs = 1000
- label = 27, epochs = 1000
- label = 28, epochs = 1000
- label = 30, epochs = 1000
- label = 29, epochs = 1000
- label = 32, epochs = 1000
- label = 33, epochs = 1000
- label = 34, epochs = 1000
- label = 31, epochs = 1000
- label = 35, epochs = 1000
- label = 36, epochs = 1000
- label = 38, epochs = 1000
- label = 37, epochs = 1000
- label = 39, epochs = 1000
- label = 40, epochs = 1000
- label = 42, epochs = 1000
- label = 43, epochs = 1000
- label = 41, epochs = 1000
- label = 44, epochs = 1000
- score = 96.96

Training: 1

Liblinear L2-SVC: loss = 1, cost = 0.1, tolerance = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188515
- label =  1, epochs = 1000
- label =  0, epochs = 1000
- label =  2, epochs = 1000
- label =  4, epochs = 1000
- label =  3, epochs = 1000
- label =  5, epochs = 1000
- label =  6, epochs = 1000
- label =  7, epochs = 1000
- label =  9, epochs = 1000
- label = 10, epochs = 1000
- label = 11, epochs = 1000
- label =  8, epochs = 1000
- label = 13, epochs = 1000
- label = 14, epochs = 1000
- label = 12, epochs = 1000
- label = 16, epochs = 1000
- label = 17, epochs = 1000
- label = 15, epochs = 1000
- label = 19, epochs = 1000
- label = 20, epochs = 1000
- label = 21, epochs = 1000
- label = 18, epochs = 1000
- label = 22, epochs = 1000
- label = 23, epochs = 1000
- label = 24, epochs = 1000
- label = 25, epochs = 1000
- label = 26, epochs = 1000
- label = 27, epochs = 1000
- label = 28, epochs = 1000
- label = 30, epochs = 1000
- label = 29, epochs = 1000
- label = 32, epochs = 1000
- label = 33, epochs = 1000
- label = 34, epochs = 1000
- label = 31, epochs = 1000
- label = 35, epochs = 1000
- label = 36, epochs = 1000
- label = 37, epochs = 1000
- label = 38, epochs = 1000
- label = 39, epochs = 1000
- label = 40, epochs = 1000
- label = 42, epochs = 1000
- label = 43, epochs = 1000
- label = 44, epochs = 1000
- label = 41, epochs = 1000
- score = 96.86

Final score: 96.96


------------------------------------------------------------------------------
Lower Feature Cutoff

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 222360
  1: 96.19
  2: 96.89
  3: 97.05
  4: 97.13
  5: 97.16
  6: 97.18

Training: 1

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 222891
  1: 97.18

Training: 2

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 222947
  1: 97.20

Training: 3

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 223000
  1: 97.18

Final score: 97.20


------------------------------------------------------------------------------
Multiple Features

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 242934
  1: 96.40
  2: 96.85
  3: 97.07
  4: 97.10
  5: 97.16
  6: 97.20

Training: 1

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 243392
  1: 97.19

Training: 2

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.01, decaying rate = 0.4, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 243490
  1: 97.17

Final score: 97.20

------------------------------------------------------------------------------


Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 299763
  1: 96.76

Training: 1

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 300520
  1: 97.09

Training: 2

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 300688
  1: 97.14

Training: 3

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 300742
  1: 97.04

Final score: 97.14

------------------------------------------------------------------------------
High Feature Cutoff (5), Averaged

------------------------------------------------------------------------------
Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaGrad: batch ratio = 0.1, average = true, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 95.99
  2: 96.96
  3: 97.04
  4: 97.08
  5: 97.09

Training: 1

AdaGrad: batch ratio = 0.1, average = true, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188669
  1: 97.04
  2: 97.08
  3: 97.09

Training: 2

AdaGrad: batch ratio = 0.1, average = true, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188704
  1: 96.99

Final score: 97.09

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaDelta: batch ratio = 0.1, average = true, learning rate = 0.1, decaying rate = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 96.69
  2: 96.95
  3: 96.97
  4: 96.98
  5: 97.00

Training: 1

AdaDelta: batch ratio = 0.1, average = true, learning rate = 0.1, decaying rate = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188727
  1: 96.93

Final score: 97.00

------------------------------------------------------------------------------
Learning Rate: 0.1

------------------------------------------------------------------------------
Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.1, decaying rate = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 94.63
  2: 95.82
  3: 96.18

Training: 1

AdaDelta: batch ratio = 0.1, average = false, learning rate = 0.1, decaying rate = 0.0, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189194
  1: 96.12
  2: 96.15

Final score: 96.18

------------------------------------------------------------------------------

Collecting lexicons:
- # of ambiguity classes: 38207

Training: 0

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188376
  1: 96.92

Training: 1

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 188952
  1: 97.10

Training: 2

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189059
  1: 97.11

Training: 3

AdaGrad: batch ratio = 0.1, average = false, learning rate = 0.1, bias = 0.0
- # of instances: 912344
- # of labels   : 45
- # of features : 189105
  1: 97.01

Final score: 97.11


