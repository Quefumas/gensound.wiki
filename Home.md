Welcome to the Gensound wiki!

I'll try using this wiki to list potential features, and for discussion (with myself most likely) about the best ways to implement these.

The [Readme](https://github.com/Quefumas/gensound) should be a pretty good starting point for users, though it still does not cover some more advanced features (TODO here). Also check out the [reference](https://github.com/Quefumas/gensound/blob/master/REFERENCE.md) and [some technical information](https://github.com/Quefumas/gensound/blob/master/TECHNICAL.md) (relevant for developers). This wiki will also serve as a reference for existing features, as well as listing various potential features for the future, and associated implementation brainstorms.

### Core topics:
* [Syntax Reference](Syntax-Reference)
* [Signals Guide](Signals-Guide)
* [I/O Guide](IO-Guide)
* [Transforms Guide](Transforms-Guide)

### Specialized topics:
* [Melodic Shorthand Notation](Melodic-Shorthand-Notation) - how to type melodies into Gensound
* [Handling channels and panning](Channels-and-panning)
* Parametrization
* Cross-fades
* [How to create your own Signals](Creating-Signals)
* [How to create your own Transform](Creating-Transforms)
* [Using Gensound as a synthesizer](Making-a-Synth)

## Future Development

### Next Major Goals:
* I/O support for more file formats. Ideally this should not add any hard requirements, but rather adapt itself to whichever combination of packages the user already has.
* Add functioning Filters and EQs. This is challenging due to several reasons: 1. maths, 2. deciding on a good user interface (which filter designs should be included by default? how customizable should they be? how do we name the classes?), 3. efficiency of implementation, 4. enabling parametrization.
* Extend parametrization to facilitate FM synthesis - we have all the necessary ingredients implemented, but currently this is only partially possible because they haven't all been linked together. This may require merging `Signal` with `Curve`.
* Add and extend musical input methods.
* Audio analysis and visualisation options.

### More specific future features/fixes:
* [Fades](fades)
* [Improved playback interface](playback_issues)
* Merge `Signal` and `Curve`
* [Phase/duration inference](inference)
* `Curve*Signal` for changing amplitude
* File format support
* Actually useful [filters](filters)
* Expand [shorthand pitch notation](Frequency-Shorthand-Notation) to support chords and/or melodies
* Make `Curve` more robust
* Check up on what happens when transforms extend affected signals, especially in conjunction with assignment to slice
* Compute signal duration?
* SweepSine Signal?
* Full fledged EQ
* Compressor
* Flanger, Chorus
* Reverbs, Delays
* Functions for analysis (DC, rms, FFT etc.)
* Pitch Shift
* Pitch-preserving stretch
* config reference pitch (to be other than 440Hz)
* wavetables
