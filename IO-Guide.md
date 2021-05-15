Every Signal has the methods `play` and `export` (only supports WAV).
The latter has the positional argument `filename`,
and both have the following keyword arguments:
* `sample_rate` - defaults to 44100. Valid values are `8000, 11025, 16000, 22050, 24000, 32000, 44100, 48000, 96000`.
* `byte_width` - defaults to 2 (16-bit). Supported values are `1,2,4` (TODO I think? there was something about floating points)
* `max_amplitude` - defaults to 1. This means that regardless of the actual volume of the audio, amplitudes will always be shrunk/stretched to fit between -1 and 1. This behaviour isn't really desired and can cause unexpected results, but we're not sure what's the best way to deal with it yet. However, specifying `max_amplitude=None` will keep all amplitudes exactly as they are.

> Gensound signals are theoretical constructs that have no knowledge of the sample rate and byte width they are intended to have. Depending on whether we specify durations as milliseconds or number of samples, we may get very different results when exporting.