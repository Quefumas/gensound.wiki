# Code sample collection
This is a growing collection of miscellaneous code snippets that were made for fun or for testing purposes, and could perhaps help new users (or just be fun play with).




## Detuned chord progression
```python
from gensound import Sine, Step, Extend, Shift, mix, midC, Reverse, Fade

def chords():
    fades = Fade(duration=0.01e3)*Fade(is_in=False, duration=0.01e3)
    step = 2e3
    s = mix([Sine(f, step)*fades for f in ("G", "C5", "Eb5")])
    s |= mix([Sine(f, step)*fades for f in ("A", "C5", "E5")])
    s |= mix([Sine(f, step)*fades for f in ("Ab", "C5", "F5")])
    s |= mix([Sine(f, step/3)*fades for f in ("G#", "C#5", "E5")])
    s |= mix([Sine(f, step/3)*fades for f in ("G#-33", "C#5-33", "E5-33")])
    s |= mix([Sine(f, step/3)*fades for f in ("G#-66", "C#5-66", "E5-66")])
    s |= mix([Sine(f, step)*fades for f in ("G", "C5", "Eb5")])
    
    s[1] = s*Reverse()
    s.play()
```