The preliminary results for the dining philosophers case study are as follows:

| Experiment  | Final Bound | Overall Time  | Refinement Steps |
|:-----------:|:-----------:|--------------:|:---------------- |
|     2       |      5      |      3381ms   |                  |
|     3       |      8      |      8742ms   |                  |
|     4       |     11      |     36020ms   |                  |
|     5       |             |               |                  |
|     10      |             |               |                  |
|     20      |             |               |                  |
|     50      |             |               |                  |
| 2 (Correct) |             |               |                  |
| 3 (Correct) |             |               |                  |

# Faulty Examples
Optimised runs marked with an x.
## 2 Philosophers

The experiment starts with no predicates, yielding the following result:

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 4]   |    1470ms     | Unknown |
|     2      |    [4, 5]   |    1911ms     | True    |

Error path for unknown formula with 0 predicates:
```
<0, 0, >	--- 0 --->
<2, 0, >	--- 1 --->
<2, 2, >	--- 0 --->
<3, 2, >	--- 1 --->
<3, 2, >
```
Error path for unknown formula with 2 predicates:
```
<0, 0, (a = -1)=t, (b = -1)=t>	--- 1 --->
<0, 2, (a = -1)=t, (b = -1)=t>	--- 0 --->
<2, 2, (a = -1)=t, (b = -1)=t>	--- 1 --->
<2, 3, (a = -1)=t, (b = -1)=f>	--- 0 --->
<3, 3, (a = -1)=f, (b = -1)=f>	--- 1 --->
<3, 3, (a = -1)=f, (b = -1)=f>
```
Error path for not unknown formula with 2 predicates:
```
<0, 0, (a = -1)=t, (b = -1)=t>	--- 1 --->
<0, 2, (a = -1)=t, (b = -1)=t>	--- 1 --->
<0, 3, (a = -1)=t, (b = -1)=f>	--- 0 --->
<2, 3, (a = -1)=t, (b = -1)=f>	--- 0 --->
<3, 3, (a = -1)=f, (b = -1)=f>	--- 1 --->
<3, 3, (a = -1)=f, (b = -1)=f>
```

## 3 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 6]   |    3023ms     | Unknown |
|     3      |    [6, 8]   |    5719ms     | True    |

Error path for unknown formula with 0 predicates:
```
<0, 0, 0, >	--- 0 --->
<2, 0, 0, >	--- 2 --->
<2, 0, 2, >	--- 1 --->
<2, 2, 2, >	--- 0 --->
<3, 2, 2, >	--- 2 --->
<3, 2, 2, >	--- 1 --->
<3, 2, 2, >
```
Error path for unknown formula with 3 predicates:
```
<0, 0, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 2 --->
<0, 0, 2, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 2 --->
<0, 0, 3, (a = -1)=t, (b = -1)=t, (c = -1)=f>	--- 1 --->
<0, 2, 3, (a = -1)=t, (b = -1)=t, (c = -1)=f>	--- 0 --->
<2, 2, 3, (a = -1)=t, (b = -1)=t, (c = -1)=f>	--- 1 --->
<2, 3, 3, (a = -1)=t, (b = -1)=f, (c = -1)=f>	--- 0 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>	--- 2 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>	--- 1 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>
```
Error path for not unknown formula with 3 predicates:
```
<0, 0, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 1 --->
<0, 2, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 0 --->
<2, 2, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 2 --->
<2, 2, 2, (a = -1)=t, (b = -1)=t, (c = -1)=t>	--- 1 --->
<2, 3, 2, (a = -1)=t, (b = -1)=f, (c = -1)=t>	--- 2 --->
<2, 3, 3, (a = -1)=t, (b = -1)=f, (c = -1)=f>	--- 0 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>	--- 1 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>	--- 2 --->
<3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f>
```

## 4 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 8]   |    6389ms     | Unknown |
|     4     |    [8, 11]   |    29631ms     | True |

Error path for unknown formula with 0 predicates:
```
<0, 0, 0, 0, >	--- 3 --->
<0, 0, 0, 2, >	--- 1 --->
<0, 2, 0, 2, >	--- 0 --->
<2, 2, 0, 2, >	--- 2 --->
<2, 2, 2, 2, >	--- 0 --->
<3, 2, 2, 2, >	--- 3 --->
<3, 2, 2, 2, >	--- 1 --->
<3, 2, 2, 2, >	--- 2 --->
<3, 2, 2, 2, >
```
Error path for unknown with 4 predicates:
```
<0, 0, 0, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 1 --->
<0, 2, 0, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 3 --->
<0, 2, 0, 2, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 2 --->
<0, 2, 2, 2, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 1 --->
<0, 3, 2, 2, (a = -1)=t, (b = -1)=f, (c = -1)=t, (d = -1)=t>	--- 0 --->
<2, 3, 2, 2, (a = -1)=t, (b = -1)=f, (c = -1)=t, (d = -1)=t>	--- 3 --->
<2, 3, 2, 3, (a = -1)=t, (b = -1)=f, (c = -1)=t, (d = -1)=f>	--- 2 --->
<2, 3, 3, 3, (a = -1)=t, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 0 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 3 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 2 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 1 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>
```
Error path for not unknown with 4 predicates:
```
<0, 0, 0, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 2 --->
<0, 0, 2, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 0 --->
<2, 0, 2, 0, (a = -1)=t, (b = -1)=t, (c = -1)=t, (d = -1)=t>	--- 2 --->
<2, 0, 3, 0, (a = -1)=t, (b = -1)=t, (c = -1)=f, (d = -1)=t>	--- 3 --->
<2, 0, 3, 2, (a = -1)=t, (b = -1)=t, (c = -1)=f, (d = -1)=t>	--- 1 --->
<2, 2, 3, 2, (a = -1)=t, (b = -1)=t, (c = -1)=f, (d = -1)=t>	--- 1 --->
<2, 3, 3, 2, (a = -1)=t, (b = -1)=f, (c = -1)=f, (d = -1)=t>	--- 3 --->
<2, 3, 3, 3, (a = -1)=t, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 0 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 1 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 3 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>	--- 2 --->
<3, 3, 3, 3, (a = -1)=f, (b = -1)=f, (c = -1)=f, (d = -1)=f>
```
## 5 Philosophers
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 9]   |    17791ms    | Unknown |
|     5     |    [9, ]   |        |  |

Error path for unknown formula with 0 predicates:
```
<0, 0, 0, 0, 0, >	--- 2 --->
<0, 0, 2, 0, 0, >	--- 4 --->
<0, 0, 2, 0, 2, >	--- 1 --->
<0, 2, 2, 0, 2, >	--- 3 --->
<0, 2, 2, 2, 2, >	--- 0 --->
<2, 2, 2, 2, 2, >	--- 0 --->
<3, 2, 2, 2, 2, >	--- 3 --->
<3, 2, 2, 2, 2, >	--- 4 --->
<3, 2, 2, 2, 2, >	--- 1 --->
<3, 2, 2, 2, 2, >	--- 2 --->
<3, 2, 2, 2, 2, >
```
Error path for unknown with 5 predicates:
```
```
Error path for not unknown with 5 predicates:
```
```

## 10 Philosophers x
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 10]   |   52862ms    | Unknown |
|     10     |    [10, ]   |    ---ms     | True |

Error path for unknown formula with 0 predicates:
```
<0, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 0 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 7 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 1 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 4 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 6 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 8 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 3 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 5 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 2 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >	--- 9 --->
<1, 0, 0, 0, 0, 0, 0, 0, 0, 0, >
```
Error path for unknown with 10 predicates:
```
```
Error path for not unknown with 10 predicates:
```
```
## 20 Philosophers


## 50 Philosophers


# Correct Examples

## 2 Philosophers (Correct)
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 4]   |    1431ms     | Unknown |
|     2      |   [0, 64]   |    --ms       | False   |

Error path for unknown formula with 0 predicates:
```
<0, 0, >	--- 1 --->
<0, 2, >	--- 0 --->
<2, 2, >	--- 0 --->
<3, 2, >	--- 1 --->
<3, 2, >
```

## 3 Philosophers (Correct)

| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 6]   |    2867ms     | Unknown |
|     2      |   [6, ]   |    --ms       | -- |

Error path for unknown formula with 0 predicates:
```
<0, 0, 0, >	--- 0 --->
<2, 0, 0, >	--- 2 --->
<2, 0, 2, >	--- 1 --->
<2, 2, 2, >	--- 0 --->
<3, 2, 2, >	--- 2 --->
<3, 2, 2, >	--- 1 --->
<3, 2, 2, >
```
