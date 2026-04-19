# Companion to *Audio Signal Processing in Faust* by Julius O. Smith III

An interactive, animated companion to Julius O. Smith III's online book
[*Audio Signal Processing in Faust*](https://ccrma.stanford.edu/~jos/aspf/) —
the CCRMA text that uses the functional DSP language
[Faust](https://faust.grame.fr) (Orlarey, Fober &amp; Letz, Grame 2002) as the
notation of choice for every worked algorithm.

**[→ View the Live Guide](https://brendanjameslynskey.github.io/Companion_JOS_Audio_Signal_Processing_in_Faust/)**

---

## What's Inside

Twelve chapters rebuild Faust from its block-diagram algebra upwards, mirroring
the progression of JOS's book. Every Faust listing is copy-pasteable into the
[Faust IDE](https://faustide.grame.fr); every JavaScript demo computes the same
algorithm in-browser via the Web Audio API so you can hear it without compiling
anything.

### 1 · Prologue — Why Faust
What Faust buys you over C or MATLAB: purely functional, statically typed,
block-diagram semantics, sample-accurate, multi-target backend. The canonical
three-token one-pole smoother `process = + ~ *(0.99) : _;`.

### 2 · A history of audio programming languages
Illustrated timeline: Mathews's Music I–V (1957–69), Vercoe's CSound (1986),
Puckette's Max (1988) and Pure Data (1996), McCartney's SuperCollider (1996),
Orlarey–Fober–Letz's Faust (2002), Wang &amp; Cook's ChucK (2003), the WASM
era, and the move to differentiable audio DSP. Biographical cards for Mathews,
Puckette, Dannenberg, Cook, Orlarey, Fober, Letz and Smith.

### 3 · Faust block-diagram algebra
The five operators — sequential `:`, parallel `,`, split `<:`, merge `:>` and
recursive `~` — with type rules, primitive boxes (`_`, `!`, `+`, `*`, `@(d)`,
`mem`), and an **interactive construction kit** that picks two boxes and an
operator, draws the block diagram, prints the Faust expression, and reports
the inferred `(n → m)` signature.

### 4 · The type system
Scalar types (`int`, `float`, `bool`), signal signatures, control- vs
audio-rate, `par`/`seq`/`sum`/`prod` iterators. A minimal complete program.

### 5 · Basic oscillators
Phasor, naive saw, polyBLEP saw, polyBLEP square, wavetable sine, triangle.
Faust listings side-by-side with a JavaScript listening station that plots the
time-domain waveform and the FFT spectrum so you can see aliases fold back.

### 6 · Delay lines and filters
`@(d)`, one-pole lowpass, biquad (direct form II transposed), RBJ-cookbook
coefficients. Interactive biquad: change type/fc/Q/gain, see the pole-zero
plot and log-magnitude response, feed pink noise through it in real time.

### 7 · Recursion — the core of feedback filters
Precise semantics of `~` with its mandatory one-sample feedback delay.
Worked z-transform of `+ ~ *(a)` to $H(z) = 1/(1-a z^{-1})$. Interactive slider
over $a$ shows pole location, exponential impulse response, and magnitude
response. Audio test: impulse train through the filter.

### 8 · Composition patterns for standard filters
Biquad from RBJ scratch, 1st-order allpass, feedback comb, Schroeder allpass
chain, an 8-line 8×8 feedback delay network with Householder mixing matrix.
Interactive miniature FDN: adjust `g` and wet mix, feed an impulse or noise
burst, hear the exponential decay tail; log-envelope plotted in dB.

### 9 · Physical modelling in Faust
Three-line Karplus-Strong pluck, 10-line digital waveguide bowed string with
stick-slip friction curve. Interactive KS listening station. Cross-link to the
sibling [Companion to *Physical Audio Signal Processing*](https://github.com/BrendanJamesLynskey/Companion_JOS_Physical_Audio_Signal_Processing).

### 10 · The `faust2…` toolchain
`faust2webaudio`, `faust2jaqt`, `faust2vst`, `faust2juce`, `faust2pd`,
`faust2android`, `faust2ios`, `faust2sndfile`. The Faust IDE. A library tour
of the fourteen `.lib` files you will actually use (`filters.lib`,
`oscillators.lib`, `reverbs.lib`, `physmodels.lib`, `envelopes.lib`, …) with
the canonical prefix namespace (`fi.`, `os.`, `re.`, `pm.`, `en.`, …).

### 11 · Case studies
Three complete Faust programs. (a) A mono channel strip with gain, three-band
EQ (RBJ shelves + peak), and feed-forward compressor with soft-knee. (b) A
full FreeVerb via `re.mono_freeverb`. (c) A nonlinear envelope-modulated
high-shelf for tube-style brightness. The channel-strip demo is fully
interactive with a synthesised drum loop and live EQ + compressor curves.

### 12 · Legacy and continuing impact
Real-time WASM audio, plug-in generation via `faust2juce`, teaching at CCRMA /
IRCAM / KAIST, differentiable audio-DSP (DDSP, neural Faust), Grame's ongoing
research. Full bibliography and cross-links to the sibling companion guides.

---

## Technical Details

* **Zero dependencies.** No npm, no bundler, no external libraries. Canvas API
  for drawing, Web Audio API for audio, KaTeX via jsdelivr for the only
  third-party asset.
* **All maths computed in real time.** Every FFT, filter response, pole-zero
  plot, FDN tail, KS pluck, compressor curve and channel-strip EQ is
  calculated live with a hand-written radix-2 FFT.
* **Audio playback.** Every demo synthesises its audio algorithmically — no
  pre-recorded samples.
* **Responsive.** Canvases scale with `devicePixelRatio` for sharp rendering.
* **Single file.** Everything lives in `index.html`.

### What's computed where

| Visualisation | Algorithm | Notes |
|---|---|---|
| Hero animation | Self-assembling block diagram of `+ ~ *(0.99) : _` | canvas |
| Block-diagram construction kit | Type inference over the five operators + primitive boxes | reports `(n → m)` and flags channel-count errors |
| Oscillator station | Direct phasor + polyBLEP correction | 1024-point FFT; play through Web Audio |
| Biquad response | RBJ-cookbook coefficients for LP/HP/BP/notch/peak | pole-zero + log-magnitude dB; real-time pink-noise test |
| Single-pole z-plane | $H(z) = 1/(1-az^{-1})$ | pole marker, IR decay, magnitude — all live on `a` |
| Mini 4-delay FDN | Householder mixing, prime delay lengths | exponential envelope plotted in dB |
| Karplus-Strong pluck | 2-tap feedback average with decay gain | fundamental &amp; log-envelope |
| Channel strip | RBJ shelves + peak + feed-forward compressor with soft-knee | live static curve + EQ magnitude |

---

## Key References

1. Orlarey, Y., Fober, D. &amp; Letz, S. (2002). *An Algebra for Block Diagram Languages.* Proc. ICMC 2002, Gothenburg, 542–547.
2. Orlarey, Y., Fober, D. &amp; Letz, S. (2004). *Syntactical and Semantical Aspects of Faust.* Soft Computing 8(9), 623–632.
3. Smith, J. O. (2020). *Audio Signal Processing in Faust.* Online, Stanford CCRMA. <https://ccrma.stanford.edu/~jos/aspf/>
4. Smith, J. O. (2007). *Introduction to Digital Filters with Audio Applications.* W3K Publishing.
5. Smith, J. O. (2010). *Physical Audio Signal Processing.* W3K Publishing.
6. Smith, J. O. (2011). *Spectral Audio Signal Processing.* W3K Publishing.
7. Mathews, M. V. (1969). *The Technology of Computer Music.* MIT Press.
8. Vercoe, B. (1986). *Csound: A Manual for the Audio Processing System.* MIT Media Lab.
9. Puckette, M. (1988). *The Patcher.* Proc. ICMC 1988.
10. Puckette, M. (1996). *Pure Data.* Proc. ICMC 1996.
11. McCartney, J. (1996). *SuperCollider: A New Real Time Synthesis Language.* Proc. ICMC 1996.
12. Wang, G. &amp; Cook, P. R. (2003). *ChucK: A Concurrent, On-the-fly Audio Programming Language.* Proc. ICMC 2003.
13. Karplus, K. &amp; Strong, A. (1983). *Digital Synthesis of Plucked-String and Drum Timbres.* Computer Music Journal 7(2), 43–55.
14. Smith, J. O. (1992). *Physical Modeling Using Digital Waveguides.* Computer Music Journal 16(4), 74–91.
15. Jot, J.-M. &amp; Chaigne, A. (1991). *Digital Delay Networks for Designing Artificial Reverberators.* Proc. 90th AES Convention.
16. Stautner, J. &amp; Puckette, M. (1982). *Designing Multi-Channel Reverberators.* Computer Music Journal 6(1), 52–65.
17. Schroeder, M. R. (1962). *Natural Sounding Artificial Reverberation.* J. Audio Eng. Soc. 10(3), 219–223.
18. Välimäki, V. &amp; Huovilainen, A. (2007). *Antialiasing Oscillators in Subtractive Synthesis.* IEEE SPM 24(2), 116–125.
19. Bristow-Johnson, R. (1994). *Audio EQ Cookbook.* Matrix Engineering.
20. Letz, S., Denoual, S. &amp; Orlarey, Y. (2015). *Faust Audio DSP Language in the Web.* Proc. LAC 2015.
21. Michon, R., Orlarey, Y., Letz, S. &amp; Fober, D. (2020). *Real Time Audio DSP with Faust and the Teensy.* Proc. SMC 2020.
22. Engel, J. et al. (2020). *DDSP: Differentiable Digital Signal Processing.* ICLR 2020.

---

## Related Guides

* [Companion to *Mathematics of the DFT*](https://github.com/BrendanJamesLynskey/Companion_JOS_Mathematics_of_the_DFT)
* [Companion to *Introduction to Digital Filters*](https://github.com/BrendanJamesLynskey/Companion_JOS_Introduction_to_Digital_Filters)
* [Companion to *Physical Audio Signal Processing*](https://github.com/BrendanJamesLynskey/Companion_JOS_Physical_Audio_Signal_Processing)
* [Companion to *Spectral Audio Signal Processing*](https://github.com/BrendanJamesLynskey/Companion_JOS_Spectral_Audio_Signal_Processing)
* [DDSP — Differentiable DSP](https://github.com/BrendanJamesLynskey/DDSP_Differentiable_DSP)
* [Synth — Modular](https://github.com/BrendanJamesLynskey/Synth_Modular)
* [Synth — Physical Modelling](https://github.com/BrendanJamesLynskey/Synth_Physical_Modelling)
* [Vocoder](https://github.com/BrendanJamesLynskey/Vocoder)
* [Room Acoustics &amp; Reverb](https://github.com/BrendanJamesLynskey/Room_Acoustics_Reverb)
* [Minimum / Maximum-Phase Filters](https://github.com/BrendanJamesLynskey/MinimumMaximumPhaseFilters)
* [STFT for Sound](https://github.com/BrendanJamesLynskey/STFT_for_Sound)

---

## License

MIT — use it however you like. Attribution appreciated but not required.
