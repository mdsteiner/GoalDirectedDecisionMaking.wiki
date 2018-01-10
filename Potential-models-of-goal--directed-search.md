### Definitions

| Parameter| Definition|
|:------|:----|
| A, B, C, ... | Choice Options |
|     T|    Total number of trials in task|
|     G|    Goal number of points to be achieved by trial T|
|     Tt|    Number of points earned by trial t|


## Sample Extrapolation Model (SampEx)

### Create Recent Distribution (RD)

1. Consider the last N observations from each option. This creates the Recent Distribution (RD) of each option.
    - X RD: {X(t-1), X(t-2), ... X(t-N)}
    - Y RD: {Y(t-1), Y(t-2), ... Y(t-N)}

### Created Recent Extrapolated Distribution (ReD)

2. Let R be T - t, the number of trials remaining in the task. Multiply each observation by R. This creates the Recent Extrapolated Distribution (ReD)
    - X ReD: {X(t-1) \* R, X(t-2) \* R, ... X(t-N) \* R},
    - Y ReD: {Y(t-1) \* R, Y(t-2) \* R, ... Y(t-N) \* R}

### Calculate likelihood of reaching goal from ReD

3. Let For each extrapolated outcome in the ReD, recode as 1 if it is greater than or equal to G - Yt (i.e. will reach the goal), and 0 if it is less than G - Yt (i.e.; will not reach the goal)

    - X ReD: {X(t-1) \* R > (G - Yt), X(t-2) \* R > (G - Yt), ... X(t-N) \* R > (G - Yt)},
    - Y ReD: {Y(t-1) \* R > (G - Yt), Y(t-2) \* R > (G - Yt), ... Y(t-N) \* R > (G - Yt)}

