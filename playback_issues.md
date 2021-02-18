
Some issues with playback:
* Choppy at times, at least for me. I don't know if this is related to gensound in any way (shouldn't be, as the audio is copied into a fresh contiguous buffer before being passed to simpleAudio). Possibly related to [this issue](https://github.com/hamiltron/py-simple-audio/issues/46).
* CLI while playing is not so great. I'm not even sure anything could be done about it. For example, you may stop playback by typing something, however, when playback finishes on its own, the prompt doesn't go away on its own.