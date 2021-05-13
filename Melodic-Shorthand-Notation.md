Experimental feature in Gensound 0.3. If you plan to make heavy use of it, make sure to keep up with changes in the future, as it's possible that the syntax will change.

This feature allows the user to type an entire melody as input for an oscillator signal (`Sine, Triangle, Square, Sawtooth`).
This is much easier than manually creating a new signal for each combination of pitch + duration,
and with some musical training this becomes an extremely efficient way to input melodies.

## A single note
```python
Sine("A", 1e3) # plays middle A (A4, 440 Hz) for 1 second

Sine("Eb3", 1e3) # now E flat in 3rd octave

Sine("C#-25", 1e3) # C sharp minus 25 cents (1/100th of a semitone)
```

The syntax for a single pitch is:
```
[Pitch name][sharps/flats][octave (default 4)][+- cents]
```
All but the pitch name is optional.

## A note sequence
To notate a melody, separate the individual pitches with whitespace:
```python
Triangle("C3 D E G F# E B D C# A B G# F#", duration=0.5e3) # all notes with same duration
```

When the octave is not specified, Gensound automatically picks the octave closest to the previous note.
This is why the first B in the melody above is in the 2nd octave; that's where it's closest to the E that preceded it.

> Note that Gensound makes this choice according to the step names, not acoustical frequency.
That is, if the B were a B-flat and the E an E-sharp, Gensound would still pick the same octave since that's the closest B as notated on a staff.

To force Gensound to pick a higher octave than the default, use `'`; for lower, use `,`:
```python
Triangle("C3 G' C, G' C, G'", duration=0.5e3)
```

Since the interval C-G is a fifth, Gensound would infer G2 for the second note; the apostrophe indicates we wish to jump to the higher G (G3) instead. Then, when going back down to C, we need to add a comma, since the closest C is the one above.

## Rhythm
Use `r` to indicate a rest:
```python
Triangle("D3 A' D r D, A' D r", duration=0.5e3) # the rests receive the same duration as the notes
```

To control the duration of each note/rest, append `=[num. beats]` to the note, with `num. beats` being in units of the `duration` argument given.
When the number of beats is not explicitly indicated, Gensound uses the same value of the previous note.
```python
Triangle("r C5=0.5 B C=1 G Ab C=0.5 B C=1 D G, C=0.5 B C=1 D F,=0.5 G Ab=2 G=0.5 F Eb=2", duration=0.5e3)
```


***


> TODO repeat feature using `.` (why do we need it actually? due to phase inference the two signals will merge. or maybe you can use it to save specifying durations?)
> TODO maybe use `-` for rests?