# When is persistent adaptation useful?

## A development screen, X01

A stored estimate could help a controller that misreads its joints. Can the same problem be solved within each fresh episode by feedback alone? We screened the frozen A4 controller, the same motor with parameter-aware compensation and all five frozen robust designs. These controls use no previous episode. The rows use 16 matched, independently generated start and device combinations. Score is the fraction of 1,000 actions meeting the Spin velocity criterion. The last column gives the informed minus A4 difference and a pointwise paired 95% percentile interval over starts, using 10,000 resamples. The feedback column averages the five existing programs before aggregation. This treats them as a fixed set.

| Sensor and motor setting | A4 | Informed | Robust mean | Informed gain [95%] |
|---|---:|---:|---:|---:|
| Nominal | .920 | .920 | .882 | .000 [.000, .000] |
| Fixed offsets | .030 | .920 | .871 | .889 [.844, .925] |
| Offsets and measurement noise | .036 | .899 | .766 | .863 [.816, .905] |
| Offsets and restart error | .026 | .804 | .806 | .778 [.645, .882] |
| Combined with motor uncertainty | .048 | .390 | .456 | .342 [.171, .526] |
| Offset extrapolation | .005 | .390 | .388 | .385 [.198, .584] |

The two constant angular errors were sampled independently and uniformly within ±0.35 radians. White noise had standard deviation 0.012 radians. The restart setting used 0.030 radians of episode-specific uncertainty plus 0.010 radians of measurement noise. The combined setting used 0.025 and 0.012 respectively and a common gain uniform from 0.82 to 1.18. Extrapolation pushed the absolute offset of each axis into 0.35 to 0.4725 radians. Noise is Gaussian. These are stress tests. None of the ranges estimates the frequency of hardware faults. The informed version removed the fixed bias and divided commands by the true gain before clipping. It had no foresight of the noise or restart error.

## Interpretation and limitations

One fixed program scored .938 with clean offsets, above the .920 informed mean. Another key observation is that simple gain cancellation did poorly in the combined condition. The corresponding .390 is identical across the two offset ranges by design because informed cancellation removes that difference. The comparison is a warning against treating a parameter-aware correction as a ceiling. Feedback is a strong alternative. No estimate of continued learning follows from these independent episodes.

X01 consumed 672 rollouts, 672,000 commands and 10.5 measured worker CPU seconds. No GPU or paid API was used. Discovery costs of these historical programs are separate. [Full screening table](../tables/x24_screen.csv)

## Next tests and review

A subsequent experiment should compare the same frozen program with updates enabled, reset every episode, frozen after the first support and swapped across devices. New independent start and change sequences should distinguish initial calibration from continued tracking. A robust controller and classical identification are essential controls. Would a reduction in startup loss justify persistent calibration if robust control already matches the full-episode average? Should motor gain uncertainty be retained only if recovery improves with a stronger reference?

## X08A · Can one bad probe outweigh four useful ones?

We tested five successive classical endpoint probes on each of 32 new Spin development devices per condition. Every support took 500 actions and the independent readout took 1,000. We kept matched starts and noise realizations across methods. The fixed column averages all five historical robust controllers. First, mean and median use the same A4 motor with parameter estimates from one or five supports. Informed correction knows the persistent bias and motor effectiveness. The final column is a paired difference between averaging five estimates and using only the first. Pointwise 95% intervals resample the 32 devices 10,000 times.

| Condition | Fixed | Informed | First | Mean of five | Median of five | Mean minus first [95%] |
|---|---:|---:|---:|---:|---:|---:|
| Clean | .888 | .931 | .898 | .850 | .931 | −.049 [−.141, .017] |
| Mild noise | .853 | .940 | .902 | .812 | .923 | −.090 [−.188, −.013] |
| Larger restart error | .785 | .755 | .558 | .687 | .707 | .129 [.001, .261] |
| Mild, gain ±3% | .836 | .936 | .868 | .843 | .902 | −.025 [−.120, .069] |
| Mild, gain ±6% | .790 | .870 | .812 | .840 | .868 | .028 [−.057, .103] |
| Mild, gain ±12% | .689 | .755 | .658 | .567 | .636 | −.091 [−.199, .012] |
| Larger restart error, gain ±6% | .726 | .687 | .564 | .606 | .661 | .042 [−.075, .154] |
| Offset extrapolation, gain ±6% | .641 | .870 | .382 | .384 | .381 | .002 [−.001, .008] |

Mild noise combines standard deviations of .004 radians per measurement and .008 radians per restart. The larger condition uses .010 and .030. Nominal bias magnitudes are bounded by .35 radians. Extrapolation moves each magnitude into .35 to .4725. The classical estimator retains its development bounds there. Motor effectiveness is uniform around one. The environment is stationary across these supports except for independent restart and measurement noise.

Under mild noise, averaging five estimates reduced bias RMSE from .0853 to .0280 radians but reduced reward by .090. Four of 160 probe errors exceeded .05 radians in vector norm. The median achieved .0047 radians RMSE and .923 reward. A few inaccurate starts might spread errors under arithmetic averaging. Trace-level checks and independent confirmation are needed. With larger restart uncertainty even the five-sample median fell below fixed feedback. Giving the reference the otherwise unknown current restart error raised its score from .755 to .922. No amount of history can predict that independent draw. A common motor with a stronger in-episode strategy remains important.

This is a development screen across eight related conditions. Intervals are unadjusted and no claims of statistical discovery are made. A common reference can underperform its own variants because clipped gain compensation is imperfect. X08A used 4,352 rollouts, 3,712,000 commands and 92.6 worker CPU seconds in 10.1 seconds elapsed. No GPU or paid API was used. [All arms and errors](../tables/x24_noise.csv) · [Contrasts](../tables/x24_noise_contrasts.csv)

The next screen should distinguish contact-related probe failures from ordinary sensor noise, then compare updating and freezing at one under changing offsets. Retain mild noise and the moderate gain condition for development. Keep severe extrapolation as a stress diagnostic. A key review question is whether the extra episodes buy useful work when they displace production time.

## X10A · A weak calibration protocol can create an apparent need for repetition

The rare measurement errors in X08A prompted a new test without any sensor noise or hidden offset. We calibrated a constant reference on 160 earlier development starts, then compared four probe designs on 512 fresh nominal starts. The event was a two-joint error norm above .05 radians after 500 commands. The earlier probe had 29 such failures (5.66%). Reversing its order had 31. Two alternative motions had zero each. The paired reduction versus either alternative was .0566 [.0371, .0781], resampling the 512 matched starts. The single-arm Wilson upper 95% limit for zero failures on 512 is .0074. Zero observed failures do not guarantee perfect calibration.

In 24 of the 29 large errors, the simulator detected contact during at least one measurement window. None of the other 483 starts had contact in those windows. In the worst trace one window had contact on all 35 measured steps. The resulting angular error norm was .895 radians. Five large errors lacked contact in the measured windows, so the simple indicator is incomplete. These diagnostics are inaccessible to the deployed programs.

The 2,688 rollouts consumed 1,344,000 commands and 17.6 worker CPU seconds in 2.6 seconds elapsed. There was no additional paid API or GPU cost. This is a mechanism check under nominal physics. The first classical baseline was vulnerable to poor excitation. Subsequent tests will retain it for comparability and add a stronger alternative. Does continued updating still help when one clean observation sequence identifies the device accurately?

[Probe error and contact table](../tables/x24_probes.csv)
