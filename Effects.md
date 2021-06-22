This is a collection of Transforms available under `gensound.effects` and which provide various effects, whereas the [Transforms Guide](Transforms-Guide) is dedicated to the most essential Transforms.

## `Vibrato`

This effect creates periodic pitch shifts in the audio by varying the speed at which it is played.
The speed changes according to a periodic function, also known as an [LFO](https://en.wikipedia.org/wiki/Low-frequency_oscillation).
Currently only the Sine-shaped LFO is available.

`Vibrato` receives two arguments:
* `frequency` - this is the frequency at which the LFO operates in Hz. Typical values lie within the range of 4-10, but go ahead and try other positive numbers as well!
* `width` - this measures how 'extreme' the pitch shift is. More specifically, it measures how much the pitch rises and drops, and is measured in semitones. Typical values are within the range of 0 to 1 (0 providing no effect at all), but larger values will yield hilarious results.

Example:
```python
from gensound import test_wav, WAV, Vibrato

w = WAV(test_wav)[10e3:30e3]
w *= Vibrato(frequency=4, width=0.2)

w.play()
```

The arguments in the example result in a Vibrato effect which raises the pitch to be `0.2` of a semitone higher than the original, then dropping to `0.2` lower than the original, four times every second.








