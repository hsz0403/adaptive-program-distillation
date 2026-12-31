# What does an executable controller cost?

The comparison separates one-time motor discovery, additional module discovery, calibration on a new device, runtime, and failures. The first four simulation studies were CPU-only. These figures describe work inside the experiment workers. Queue time, idle reserved capacity, model reasoning and program construction are separate.

| Development study | Trials | Commands | Worker CPU seconds | Elapsed seconds |
|---|---:|---:|---:|---:|
| X01 Spin uncertainty screen | 672 | 672,000 | 10.5 | 3.3 |
| X02 Tongs failure screen | 168 | 136,144 | 403.6 | 52.3 |
| X04 Tongs replay intervention | 396 | 178,245 | 577.5 | 70.0 |
| X05 Height and position crossing | 640 | 280,795 | 803.3 | 69.3 |

Additional paid API and cloud spend is $0. GPU allocation is zero. Institutional computing has opportunity cost. Model tokens, subscription allocation and inference dollars are unknown. The table excludes historical discovery and new coding-agent sessions. Reusing a controller requires reporting its historical acquisition separately.

For methods meeting a common quality threshold, compare total cost for N deployments as discovery cost plus N times per-deployment cost. The latter includes amortized startup time, ordinary control and expected losses per failure. Relative to repeated rediscovery, a break-even volume exists only when the executable saves enough per deployment to cover any extra fixed cost. Repeated changes may trigger additional calibration or new discovery. No numerical payback claim is justified yet. The next analysis should vary both failure penalties and the number of restarts per device.
