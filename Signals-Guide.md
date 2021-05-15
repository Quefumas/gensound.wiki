Here we cover the most basic Signals that are available in Gensound. [Read here](Creating-Signals) how to define your own Signals.

## Oscillators

Mathematically-produced waveforms that have a distinct fundamental frequency.
These are the main building blocks of much of audio synthesis,
and their implementations share several features.

The four main kinds are `Sine, Triangle, Square, Sawtooth`.
[This chart from Wikipedia](https://en.wikipedia.org/wiki/Square_wave#/media/File:Waveforms.svg) gives a visual demonstration of these four kinds.

They all have the same arguments:
* `frequency` - a number, representing Hz; or a string indicating a note name or even [entire melodic sequence](Melodic-Shorthand-Notation)
* `duration` - behaves differently according to type (`int`\`float`; see [syntax guide](Syntax-Reference))
* `phase` - starting phase of the oscillator; any real number (by convention between 0 and `2*Pi`), or `None` (see below)

Typically, only the first two arguments are needed, though these have default values (`220 Hz` and `5e3`), mainly for speedy testing.


> The `phase` argument defaults to `None`, which activates [phase inference](Inference), a feature enabling seamless concatenation of `Oscillator`s, such that the ending phase of the first carries into the starting phase of the next. This is automatically activated any time two Oscillators are concatenated directly to one another (though the actual circumstances are slightly more involved), and this also happens whenever we generate a melodic sequence using the shorthand notation.
In the same situation, setting `phase` to a number (instead of `None`) will force each Signal in the sequence to start from the specified initial phase, regardless of the previous Signal.


## Raw Audio

`Raw, WAV`

## Others

`WhiteNoise, Step, Silence`

> `Mix, Sequence` probably don't belong here; user shouldn't touch them.