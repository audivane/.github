<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/audivane/abx/main/assets/brand/audivane-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/audivane/abx/main/assets/brand/audivane-logo.svg" alt="Audivane" height="48">
  </picture>
</p>

<h3 align="center">Open-source <em>audio DSP</em>, real-time amp circuits, and blind ABX.</h3>

<p align="center">
  <a href="https://audivane.app">audivane.app</a>
</p>

**[Audivane DSP](https://github.com/audivane/dsp)** processes system audio in 64-bit float on Linux with PipeWire. It includes parametric EQ, FIR convolution, measured SOFA headphone crossfeed, and loudness-matched A/B tests. Inspect upsampling filters up to 8.4M taps and choose output rates up to 3.072 MHz.

- **Harmonics** simulates amplifier circuits as music plays. At the Standard solver rate, the class AB model matched ngspice across four reactive loads within 0.0043 dB of small-signal gain and 0.097° of phase. [Paper data and reproduction scripts](https://doi.org/10.5281/zenodo.24913223)
- **Experimental Windows 11 x64 support** comes in 0.14. Compatible 64-bit players can select Audivane DSP or Audivane Direct without a virtual driver. The same installer adds system-wide outputs and per-app routing when Windows Test Mode is enabled.
- **Room calibration** is in development. The tool measures speakers at multiple listening positions and exports mixed-phase FIR filters for Audivane DSP.

**[Audivane ABX](https://github.com/audivane/abx)** lets you compare 11 codec options using your own music. Time alignment and loudness matching run locally in your browser. Your audio stays on your device. Each test uses a fixed number of trials and reports an exact binomial p-value. [Try ABX](https://audivane.app/abx/)

Free software under AGPL-3.0-only. Maintained by [@Triet1402](https://github.com/Triet1402) ([triet1402.com](https://triet1402.com)).
