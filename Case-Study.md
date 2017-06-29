The preliminary results for the dining philosophers case study are as follows:

| Experiment  | Final Bound | Overall Time  | Refinement Steps |
|:-----------:|:-----------:|--------------:|:---------------- |
|     2       |      3      |      1128ms   |                  |
|     3       |      5      |      2117ms   |                  |
|     4       |           |        |                  |
|     5       |             |               |                  |
|     10      |             |               |                  |
|     20      |             |               |                  |
|     50      |             |               |                  |
| 2 (Correct) |             |               |                  |
| 3 (Correct) |             |               |                  |

# Faulty Examples

## 2 Philosophers

The experiment starts with no predicates, yielding the following result:

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 2]   |     419ms     | Unknown |
|     2      |    [2, 3]   |     709ms     | True    |

## 3 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 3]   |     654ms     | Unknown |
|     3      |    [3, 5]   |     1463ms    | True    |

## 4 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 8]   |    6389ms     | Unknown |
|     4     |    [8, 11]   |    29631ms     | True |

## 5 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 9]   |    17791ms    | Unknown |
|     5     |    [9, ]   |        |  |

## 10 Philosophers x
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 10]   |   52862ms    | Unknown |
|     10     |    [10, ]   |    ---ms     | True |

## 20 Philosophers


## 50 Philosophers


# Correct Examples

## 2 Philosophers (Correct)
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, ]   |         | Unknown |
|     2      |   [, ]   |    --ms       | False   |

## 3 Philosophers (Correct)

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, ]   |         | Unknown |
|     3      |   [, ]   |    --ms       | -- |
