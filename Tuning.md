default fsr parameters should work in most cases, tuning is optional

## Tuning Parameters

See `avg.h`

controller exposes the following algorithm tuning commands:
```
fsr fast NN
fsr slow NN

fsr hi NN
fsr lo NN
```

### `fsr fast NN` and `fsr slow NN` 

controls decay factors `fsr_fast` and `fsr_slow` for the
[exponential moving average](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average)

where `alpha = 1/(2^factor)`,
specifically:
`alpha_fast = 1/(2^fsr_fast)`
and 
`alpha_slow = 1/(2^(fsr_fast + fsr_slow))`  
 
in short, `fsr_fast` controls how many "analog measurement cycles" 
are combined to produce the `fast average`
and `fsr_slow` controls how many "fast averaged cycles"
are combined to produce the `slow average`
 
`slow average` establishes signal baseline, which will `drift` with temperature and time
 
`fast average` when compared to `slow average` is the `delta` basis for signal detection
 
you may develop better intuition about these values by changing them and observing logs
 
 
### `fsr hi NN` and `fsr lo NN` 
 
these parameters control upper and lower hysteresis thresholds
for triggering change in output signal

values too low will make sensor false trigger on noise

values too high will introduce increased systemic detection error

you may develop better intuition about these values by changing them and observing logs
