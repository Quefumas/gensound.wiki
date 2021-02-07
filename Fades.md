

## Implementation ideas

* Which curves should be automatically available (linear, exponential, etc)? How are these computed precisely? Which should be the default? Check Reaper for ideas.

* `Fade` class currently uses `is_in` argument to distinguish between FadeIn and FadeOut - this is ugly.

* One possible solution is 2 classes: `FadeIn` and `FadeOut`. This is still somewhat clunky.

* Another option is have the in/out parameter *inferred* from the direction of multiplication.
That is, `Fade()*Sine()` implies fade in, while `Sine()*Fade()` implies fade out.
This is quite intuitive for the user, however, it undermines the current notion of allowing left-multiplication only for amplitudes (number literals), and also undermines commutativity in the future (though, the order of applying transforms is significant, so maybe the notion of commutativity should be thrown out the window in advance). Not quite sure how the proper mechanism for this should work.

