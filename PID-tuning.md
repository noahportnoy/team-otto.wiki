## PID tuning guides

[Wikipedia](http://en.wikipedia.org/wiki/PID_controller#Loop_tuning)  
[UMichigan Engineering](https://controls.engin.umich.edu/wiki/index.php/PIDTuningClassical)

## Altitude hold PID tuning

Kp | Ki | Imax | Kd | Kd type | Stability | Recovery | Convergence | Altitude tendency | Battery level | Date
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
0.6 | 0.1 | 100 | 0 | | good | very poor | pretty good | | good | 2/14/15
0.6 | 0.4 | 100 | 0 | | pretty good | very poor | pretty good | | good | 2/14/15
0.6 | 0.8 | 100 | 0 | | pretty good | somewhat poor | fair | mid-high | fair | 2/14/15
0.6 | 1.2 | 100 | 0 | | fair | fair | poor | | poor | 2/14/15
6 | 0.4 | 20 | 0 | | | | poor | too high | good | 2/24/15
6 | 0.8 | 20 | 0.8 | climb_rate | poor | good | fair | low-high | good | 2/24/15
6 | 0.8 | 20 | 1.6 | climb_rate | poor | somewhat poor | poor | 0.1-0.7m | fair | 2/24/15
6 | 0.8 | 20 | 0.8 | built_in | pretty good | good | very poor | low | fair | 2/24/15
6 | 0.8 | 20 | 0.8 | built_in | pretty good | good | very poor | low | poor | 2/24/15
6 | 1.2 | 20 | 0.8 | built_in | somewhat poor | poor | poor | low | good | 2/25/15
0.75 | 1.5 | 5 | 6 | built_in | poor | somewhat poor | somewhat poor | low | good | 2/25/15
0.75 | 1.5 | 5 | 9 | built_in | poor | poor | poor | low | good | 2/25/15
8 | 1.5 | 20 | 1.5 | built_in | poor | very good | very poor | too low-too high | good | 2/25/15
8 | 1.5 | 20 | 3 | built_in | fair | good | somewhat poor | low-high | fair | 2/25/15
8 | 1.5 | 20 | 6 | built_in | good | good | fair | low-high | fair | 2/25/15
**8** | **1.5** | **20** | **9** | **built_in** | **good** | **good** | **good** | **low-high** | **poor** | **2/25/15**
6 | 1.5 | 20 | 9 | built_in | fair | fair | fair | low-high | good | 2/25/15
10 | 1.5 | 20 | 9 | built_in | fair | | | low | fair | 2/25/15
8 | 1.5 | 20 | 12 | built_in | fair | | | | fair | 2/25/15