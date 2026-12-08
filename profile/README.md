<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/audivane/abx/main/assets/brand/audivane-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/audivane/abx/main/assets/brand/audivane-logo.svg" alt="Audivane" height="48">
  </picture>
</p>

<h3 align="center">Open-source <em>audio DSP</em>, amp circuits, and blind ABX.</h3>

<p align="center">
  <a href="https://audivane.app">audivane.app</a>
</p>

Audivane pairs system-wide 64-bit PipeWire DSP for Linux and ngspice-validated amp circuits with local browser ABX tests; Windows support is coming soon and FIR room calibration is in development.

**[Audivane DSP](https://github.com/audivane/dsp)**: System-wide 64-bit float audio DSP for Linux on PipeWire, with Windows support coming soon. Includes inspectable upsampling up to 3.072 MHz with up to 8.4M-tap FIR filters, parametric EQ, FIR convolution, measured SOFA headphone crossfeed, real-time nodal amp circuit harmonics validated against ngspice ([JAES / Zenodo archive](https://doi.org/10.5281/zenodo.24913223)), and loudness-matched A/B testing.

**Room Calibration** (in development): Multi-position acoustic log-sweep measurement and mixed-phase FIR room correction exporting directly into Audivane DSP's convolution stage.

**[Audivane ABX](https://github.com/audivane/abx)**: Blind ABX codec listening tests across 11 codecs in your browser using your own audio files. Decoding, alignment, and loudness matching run locally in WebAssembly with zero uploads, fixed trial counts, and binomial scoring. [Open at audivane.app/abx](https://audivane.app/abx/).

Free software under AGPL-3.0-only. Maintained by [@Triet1402](https://github.com/Triet1402) ([triet1402.com](https://triet1402.com)).
