# Using Gensound as a synthesizer

Gensound already has a collection of features which enable simulating a synthesizer.
Below is a collection of supported features and example constructions, as well as plans for the future or works in progress.
If there's something you wish to add, or want to have sooner, feel free to open a thread in the [Discussions](https://github.com/Quefumas/gensound/discussions) page.


### Generating Melodies using Oscillators
This is covered mostly in [Melodic Shorthand Notation](Melodic-Shorthand-Notation), and note that you may use any of `Sine, Triangle, Square, Sawtooth` with this feature.

> Note that by default, an Oscillator signal will try to start from the phase where the previous (concatenated directly before it) Oscillator left off (_phase inference_). For more on this, refer to the [Signals guide](Signals-Guide).

### Envelopes
Use `ADSR` transform to apply [ADSR envelopes](https://en.wikipedia.org/wiki/Envelope_(music)) To `Signal` object:
```python
from gensound.transforms import ADSR

s = Sine("D", duration=1e3)*ADSR(attack=0.002e3, decay=0.03e3, sustain=0.8, release=0.2e3)
s.play()
```

The `attack, decay, release` arguments are all provided as milliseconds (TODO ensure this can also support num samples as time duration).
`sustain` should be a non-negative `float`, typically somewhere between 0 and 1, indicating the ratio between the signal peak amplitude and the sustain amplitude. For more details, refer to the Wikipedia page.

Also, it's nicer to write using the following syntax:
```python
env = {"attack":0.002e3, "decay":0.03e3, "sustain":0.2, "release":0.2e3}

s = Sine("D", duration=1e3)*ADSR(**env)
```

Finally, the `hold` argument (accepting milliseconds) is also available. This indicates the time pause between the Attack and Decay phases.

> Using this can raise an error if the total time required for attack, decay, hold and release exceeds the Signal's duration. This behaviour may change in the future.

### Additive Synthesis


### Detuning

There are numerous ways to achieve this. Here are some suggestions.
```python
s = Square("D3", duration=0.5e3) + Square("D3-5", duration=0.5e3) + Square("D3+5", duration=0.5e3)
# mix three copies of D, tuned 5 cents apart
```

If we want the fundamental note to be an argument:
```python
def detuned(pitch, duration):
  return Square(f"{pitch}+5", duration) + Square(f"{pitch}+5", duration) + Square(f"{pitch}-5", duration)

detuned("D4", duration=0.5e3).play()
```





### FM Synthesis



### WIP: Applying Transforms to all individual Signals in a sequence






