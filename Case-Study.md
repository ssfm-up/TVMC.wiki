The preliminary results for the dining philosophers case study are as follows:

| Experiment | Final Bound | Overall Time  | Refinement Steps |
|:-----------|:-----------:|:-------------:|:---------------- |
|     2      |             |               |                  |
|     3      |             |               |                  |
|     4      |             |               |                  |
|     5      |             |               |                  |
|     10     |             |               |                  |
|     20     |             |               |                  |
|     50     |             |               |                  |
| 2 (Correct) |             |               |                  |
| 3 (Correct) |             |               |                  |

# Faulty Examples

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


## 4 Philosophers


## 5 Philosophers


## 10 Philosophers


## 20 Philosophers


## 50 Philosophers


# Correct Examples

## 2 Philosophers (Correct)
| Predicates |   Bounds    | Overall Time  | Outcome |
|:-----------|:-----------:|:-------------:|:------- |
|     0      |    [0, 4]   |    1431ms     | Unknown |
|     2      |    [4, 64   |    --ms       | False   |

Error path for unknown formula with 0 predicates:
```
<0, 0, >	--- 1 --->
<0, 2, >	--- 0 --->
<2, 2, >	--- 0 --->
<3, 2, >	--- 1 --->
<3, 2, >
```

## 3 Philosophers (Correct)


