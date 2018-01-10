### Definitions

| Parameter| Definition|
|:------|:----|
| A, B, C, ... | Choice Options |
|     T|    Total number of trials in task|
|     G|    Goal number of points to be achieved by trial T|
|     $T_{t}$|    Number of points earned by trial t|
|     64|    6|
|     76|    8|
|     93|   10|


### Sample Extrapolation Model (SampEx)

1. Consider the last N observations from each option. This creates the Recent Distribution (RD) of each option.
    - X Recent Distribution: {X(t-1), X(t-2), ... X(t-N)}
    - Y Recent Distribution: {Y(t-1), Y(t-2), ... Y(t-N)}

2. Let R be T - t, the number of trials remaining in the task. Multiply each observation by R. This creates the Recent Extrapolated Distribution (ReD)
    - X Recent Extrapolated Distribution: {X(t-1) \* R, X(t-2) \* R, ... X(t-N) \* R},
    - Y Recent Extrapolated Distribution: {Y(t-1) \* R, Y(t-2) \* R, ... Y(t-N) \* R}
