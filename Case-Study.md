The preliminary results for the dining philosophers case study are as follows:

| Experiment  | Final Bound | Overall Time  | Refinement Steps |
|:-----------:|:-----------:|--------------:|:---------------- |
|     2       |      3      |     1128ms    |                  |
|     3       |      5      |     2117ms    |                  |
|     4       |      7      |     4688ms    |                  |
|     5       |      9      |    12396ms    |                  |
|     6       |      11     |    38122ms    |                  |
|     7       |      13     |   379944ms    |                  |
|     8       |      15     |  4498248ms    |                  |
|     9       |      17     |        |                  |
|     10      |      19     |               |                  |
|     20      |             |               |                  |
|     50      |             |               |                  |
| 2 (Correct) |       64    |   2361344ms        |                  |
| 3 (Correct) |             |               |                  |

# Faulty Examples

## 2 Philosophers

The experiment starts with no predicates, yielding the following result:

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 2]   |     419ms     | Unknown |
|     2      |    [2, 3]   |     709ms     | True    |

## 3 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 3]   |     654ms     | Unknown |
|     3      |    [3, 5]   |     1463ms    | True    |

## 4 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 4]   |    1030ms     | Unknown |
|     4      |    [4, 7]   |    3658ms     | True    |

## 5 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 5]   |    1798ms     | Unknown |
|     5     |    [5, 9]   |    10598ms     | True    |

## 6 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 6]   |    2766ms     | Unknown |
|     6     |    [6, 11]   |    35356ms     | True    |

## 7 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 7]   |    3916ms     | Unknown |
|     7     |    [7, 13]   |    376028ms     | True    |

## 8 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 8]   |    6438ms     | Unknown |
|     8     |    [8, 15]   |    4491810ms     | True    |

## 9 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 9]   |    14169ms     | Unknown |
|     9     |    [9, 17]   |    ms     | True    |

## 10 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 10]   |   60326ms    | Unknown |
|     10     |    [10, 19]   |    ---ms     | True |

# Correct Examples

## 2 Philosophers (Correct)
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, 2]   |    712ms     | Unknown |
|     2      |   [2, 64]   |    2360632ms       | False   |

## 3 Philosophers (Correct)

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [1, ]   |         | Unknown |
|     3      |   [, ]   |    --ms       | -- |
