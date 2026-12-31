<p align="center">
  <img src="https://ramansuite.github.io/assets/logo-512.png" alt="RamanSuite" width="120">
</p>

<h1 align="center">RamanSuite</h1>

<p align="center">
  Analyse a series of Raman spectra, from raw files to physics and a draft paper.<br>
  <a href="https://ramansuite.github.io"><b>ramansuite.github.io</b></a>
</p>

<p align="center">
  <a href="https://ramansuite.github.io/download/"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Framansuite.github.io%2Fdownloads.json&query=%24.total&label=downloads&color=2b5fb3&cacheSeconds=3600&v=2" alt="Downloads"></a>
</p>

<p align="center">
  <img src="https://ramansuite.github.io/assets/screens/3_fit.webp" alt="Fitting a series of spectra in RamanSuite" width="820">
</p>

## Get it

| Repository | What | Build | Latest release | Downloads |
|---|---|---|---|---|
| **[RamanSuite-Python](https://github.com/RamanSuite/RamanSuite-Python)** | the program: Windows, macOS, Linux | [![Build](https://github.com/RamanSuite/RamanSuite-Python/actions/workflows/ci.yml/badge.svg)](https://github.com/RamanSuite/RamanSuite-Python/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/RamanSuite/RamanSuite-Python)](https://github.com/RamanSuite/RamanSuite-Python/releases/latest) | [![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Framansuite.github.io%2Fdownloads.json&query=%24.repos.python.total&label=downloads&color=2b5fb3&cacheSeconds=3600&v=2)](https://github.com/RamanSuite/RamanSuite-Python/releases) |
| **[RamanSuite-Matlab](https://github.com/RamanSuite/RamanSuite-Matlab)** | the MATLAB add-on | [![Build](https://github.com/RamanSuite/RamanSuite-Matlab/actions/workflows/ci.yml/badge.svg)](https://github.com/RamanSuite/RamanSuite-Matlab/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/RamanSuite/RamanSuite-Matlab)](https://github.com/RamanSuite/RamanSuite-Matlab/releases/latest) | [![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Framansuite.github.io%2Fdownloads.json&query=%24.repos.matlab.total&label=downloads&color=2b5fb3&cacheSeconds=3600&v=2)](https://github.com/RamanSuite/RamanSuite-Matlab/releases) |
| **[ramansuite.github.io](https://github.com/RamanSuite/ramansuite.github.io)** | the website, help and user guide | [![Website](https://github.com/RamanSuite/ramansuite.github.io/actions/workflows/pages/pages-build-deployment/badge.svg)](https://ramansuite.github.io) | | |

## News

* **31 December 2026: RamanSuite 0.1.1, stable release**, bug fixes and small improvements, for Windows, macOS, Linux and the Microsoft Store.
  [Download](https://github.com/RamanSuite/RamanSuite-Python/releases/latest)
  · [What's new](https://ramansuite.github.io/changelog/#program-notes)
* **31 December 2026: MATLAB add-on 0.1.1, stable release**, for MATLAB R2024b and R2025b.
  [Download](https://github.com/RamanSuite/RamanSuite-Matlab/releases/latest)
  · [What's new](https://ramansuite.github.io/changelog/#matlab-notes)
* **29 December 2026: RamanSuite 0.1.0**, the first release of the program, for Windows, macOS and Linux.
  [Download](https://github.com/RamanSuite/RamanSuite-Python/releases/latest)
  · [Read the post](https://ramansuite.github.io/blog/2026-12-29-ramansuite-0-1-0.html)
  · [What's new](https://ramansuite.github.io/changelog/#program-notes)
* **29 December 2026: MATLAB add-on 0.1.0**, RamanSuite inside MATLAB R2024b.
  [Download](https://github.com/RamanSuite/RamanSuite-Matlab/releases/latest)
  · [What's new](https://ramansuite.github.io/changelog/#matlab-notes)

## What it does

1. **Data**: read a folder of spectra; temperature and other variables from the file names.
2. **Correct**: dark, wavenumber calibration, filter response, baseline, Bose factor.
3. **Fit**: peaks and backgrounds over the whole series, with errors.
4. **Peaks**: each peak followed across the series.
5. **Physics**: phonon decay, spectral weight, your own models.
6. **Figures**: publication figures, saved with their numbers.
7. **Report**: a draft paper as PDF, LaTeX or web page.

Free and open source (MIT). Made in the Q² Lab, Department of Physics, IIT Delhi.
