## PID tuning guides

[Wikipedia](http://en.wikipedia.org/wiki/PID_controller#Loop_tuning)  
[UMichigan Engineering](https://controls.engin.umich.edu/wiki/index.php/PIDTuningClassical)

## Altitude hold PID tuning

Kp | Ki | Imax | Kd | Kd type | Stability | Recovery | Convergence | Altitude tendency | Battery level | Date
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
0.6 | 0.1 | 100 | 0 | n/a | good | very poor | pretty good | | good | 2/14/15
0.6 | 0.4 | 100 | 0 | n/a | pretty good | very poor | pretty good | | good | 2/14/15
0.6 | 0.8 | 100 | 0 | n/a | pretty good | somewhat poor | fair | mid-high | fair | 2/14/15
0.6 | 1.2 | 100 | 0 | n/a | fair | fair | poor | | poor | 2/14/15
6 | 0.4 | 20 | 0 | n/a | n/a | n/a | poor | too high | good | 2/24/15
6 | 0.8 | 20 | 0.8 | climb_rate | poor | good | fair | low-high | good | 2/24/15
6 | 0.8 | 20 | 1.6 | climb_rate | poor | somewhat poor | poor | 0.1-0.7m | fair | 2/24/15
6 | 0.8 | 20 | 0.8 | built_in | pretty good | good | very poor | low | fair | 2/24/15
6 | 0.8 | 20 | 0.8 | built_in | pretty good | good | very poor | low | poor | 2/24/15