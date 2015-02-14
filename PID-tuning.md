## PID tuning guides

[Wikipedia](http://en.wikipedia.org/wiki/PID_controller#Loop_tuning)  
[UMichigan Engineering](https://controls.engin.umich.edu/wiki/index.php/PIDTuningClassical)

## Altitude hold PID tuning

Kp | Ki | Kd | Imax | Stability | Recovery | Convergence | Battery level | Comments | Date
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
0.6 | 0.1 | 0 | 100 | good | very poor | pretty good | good | | 2/14/15
0.6 | 0.4 | 0 | 100 | pretty good | very poor | pretty good | good | | 2/14/15
0.6 | 0.8 | 0 | 100 | pretty good | somewhat poor | fair | fair | some initial overshoot of desired altitude | 2/14/15
0.6 | 1.2 | 0 | 100 | fair - some slow oscillations | mediocre | poor | poor | not reliable due to insufficient hover throttle. | 2/14/15