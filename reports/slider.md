# Can identical stopping points conceal different dynamics?

[Advisor briefing](../STATUS.md) · **Analytic development diagnostic**

## Question and hypothesis

A controller can stop accurately without identifying how fast an object moves along the way. We asked whether the stopping time adds the information needed to hit a line at a specified speed.

## Mechanics, design and controls

For launch gain $g$, command $u$ and constant deceleration $c$, stopping distance is $D=g^2u^2/(2c)$ and stopping time is $T=gu/c$. Equal values of $g^2/(2c)$ give identical endpoint histories under coupled noise. Speed at a line $x$ satisfies $v^2=2c(D-x)$ when the slide reaches the line. A timing observation can distinguish matched endpoints.

With two equally likely friction regimes and disjoint admissible command intervals, one endpoint-only command succeeds for at most one twin. The resulting 50% bound requires this coupling and no correction during a launch. It does not extend to Finger.

The evaluation used 32 independent groups of four sliders and 48 starts per slider. Each condition contains 6,144 trials. Comparators include cold start, a strong endpoint-only prior, swapped states from a twin or an independent object, classical identification, permuted labels and direct target calibration. Intervals use 5,000 whole-group draws.

## Evidence

| Target condition | Success |
|---|---:|
| Cold start | 20.72% |
| Five source trials including timing | 99.97% |
| Strong endpoint-only prior | 49.38% |
| Twin state | 0.00% |
| Independent donor | 3.48% |
| Permuted labels or classical identification | 99.97% |
| Five direct target trials | 99.79% |

The same-device advantage was 79.25 percentage points [74.04, 84.23] over cold and 0.179 [0.049, 0.326] over direct calibration. Three direct trials were the first measured budget within five points of reuse. Two trials were never measured.

## Costs, failures and limits

The reproduction and checks used about 3.7 CPU seconds and $0 paid API or cloud charges. Both label conditions selected the same distance and time powers. Only the distance pooling statistic changed. Saturated success and strong prior structure make the teacher contribution unidentifiable in this comparison.

## Next experiment and review question

Use continuous speed error and different passive collection behaviors. Does a timing advantage persist when launch noise is independent across objects?
