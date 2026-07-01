# Justin Garringer

Independent AI researcher. I build and stress-test novel machine-learning
architectures end-to-end — usually on a single consumer GPU — and I try to kill my
own ideas before I believe them. A lot of what I do is negative results, reported
honestly.

### Selected work

- **[architecture-kill-tests](https://github.com/CarlSR9001/architecture-kill-tests)**
  — Five novel architectures taken from promising 2D toys to realistic scale and
  subjected to their hardest fair test. Four died; one (a strictly-subtractive
  refinement rule) survived, but only reframed as a generative masked-token decoder.
  Every claim has a baseline and a number.

- **[bytemix](https://github.com/CarlSR9001/bytemix)** — A lossless neural byte
  compressor (pretrained prior + test-time training + arithmetic coding). Beats zlib
  ~45% in-distribution, ties classic context-mixing out-of-distribution, with the
  win honestly amortized over the model size. Losslessness verified by round-trip.

- **[continual-learning-under-contradiction](https://github.com/CarlSR9001/continual-learning-under-contradiction)**
  — Continual learning when tasks *contradict*. A selective fork + rejoin + replay
  strategy matches a fork-everything model's retention at ~40% of the capacity,
  where a monolith and EWC catastrophically forget — and infers which task it's in
  from ~20 examples.

The through-line: real experiments, strong baselines, and conclusions that match
the evidence rather than the hope.
