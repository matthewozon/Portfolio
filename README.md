# Portfolio — Matthew Ozon

**Bayesian inference, inverse problems and uncertainty quantification**, applied to atmospheric physics, medical imaging and biotech.

I build models that estimate hidden quantities from indirect, noisy measurements, and say how much those estimates can be trusted. This page collects peer-reviewed work and code that shows that approach in practice: from physics-based Bayesian inversion to neural networks with uncertainty estimates.

**Core methods:** Bayesian inversion · uncertainty quantification · convex and stochastic optimization · physics-informed ML · deep learning (CNNs, transformers)
**Languages:** Julia · Python (PyTorch) · C/C++

| Project | What it shows | Stack | Status |
|---|---|---|---|
| [BAYROSOL](#bayrosol) | Parameter estimation with uncertainties for a physical dynamic model | Julia | Published (GMD, ACP 2021) |
| [AeroInverter](#aeroinverter) | Combining heterogeneous instruments into one estimate | Julia | Published (J. Aerosol Sci.) |
| [Event classification](#cnn-classification-of-atmospheric-data) | Transfer learning on 20 years of measurements | CNN (AlexNet) | Published (ACP 2018) |
| [Tractography](#stochastic-optimization-for-cardiac-tractography-phd) | Simulated annealing on graphs, MRI | C/C++ | PhD work |
| [PINN segmentation](#physics-informed-segmentation-of-time-series) | Detecting regime changes in stochastic signals | PyTorch | Complete |
| [Iceberg UQ](#iceberg-vs-ship-classification-with-uncertainty-ongoing) | Uncertainty on SAR image classification | Julia / Flux.jl | Ongoing |
| [CASMI26](#casmi26--molecule-identification-from-mass-spectra-ongoing) | Ranked candidate structures from mass spectra | PyTorch, transformers | Ongoing |
| [BioReason](#bioreason-ongoing) | Hypothesis-reasoning agent with Bayesian UQ | PyTorch, LLMs, RAG | Ongoing |

---

## Published work

### BAYROSOL
**Problem:** estimate the parameters of the general dynamic equation for aerosol particles (particulate matter suspended in the atmosphere) from measurements, with their uncertainties.
**Approach:** a suite of Julia packages for Bayesian estimation of the model's parameters.
**Papers:**
- Mathematical framework and validation on simulated data — [Geoscientific Model Development, 2021](https://gmd.copernicus.org/articles/14/3715/2021/)
- Application to a non-trivial atmospheric chemistry experiment — [Atmospheric Chemistry and Physics, 2021](https://acp.copernicus.org/articles/21/12595/2021/acp-21-12595-2021.html)
- Inverting and combining data from independent, heterogeneous instruments — [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930)

**Code:** [BAYROSOL.jl](https://github.com/matthewozon/BAYROSOL.jl) (also archived on Zenodo)

### AeroInverter
**Problem:** different instruments measure the same aerosol population in different, incompatible ways.
**Approach:** several methods for combining data from multiple sources into a single estimate of the quantity of interest.
**Paper:** [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930) · **Code:** [AeroInverter](https://version.helsinki.fi/atm-public/aeroinverter)

### CNN classification of atmospheric data
**Problem:** classify 20 years of atmospheric measurements consistently, a task previously done by eye.
**Approach:** represent the data as 2D heat maps and fine-tune the last layers of a pretrained AlexNet.
**Paper:** [Atmospheric Chemistry and Physics, 2018](https://acp.copernicus.org/articles/18/9597/2018/)

### Stochastic optimization for cardiac tractography (PhD)
**Problem:** reconstruct fibre tracts from cardiac diffusion MRI.
**Approach:** simulated annealing on graphs, implemented in C/C++.
**Code:** [OptimalCardiacTractography](https://github.com/matthewozon/OptimalCardiacTractography/tree/master/algorithm/tractography) (research code, less polished than the other repositories)

---

## Independent projects

### Physics-informed segmentation of time series
**Problem:** detect when an observed system switches from one state to another, from a noisy stochastic signal.
**Approach:** a physics-informed neural network for joint segmentation and classification.
**Code:** [PINN-for-Segmentation-and-Classification](https://github.com/matthewozon/PINN-for-Segmentation-and-Classification) · Python, PyTorch

### Iceberg vs ship classification with uncertainty (ongoing)
**Problem:** classify Sentinel-1 SAR image patches as iceberg or ship, and know when the classifier is unsure.
**Approach:** a CNN in [Flux.jl](https://fluxml.ai/Flux.jl/stable/); the focus is the uncertainty estimate, not the accuracy alone.
**Data:** [Kaggle Statoil/C-CORE Iceberg Classifier Challenge](https://www.kaggle.com/c/statoil-iceberg-classifier-challenge) (late submission)
**Code:** repository private until release, available on request · Julia

### CASMI26 — molecule identification from mass spectra (ongoing)
**Problem:** predict the 2D chemical structure of unknown small molecules from their mass spectra.
**Approach:** library matching combined with transformers; the output is a ranked list of plausible candidate molecules.
**Data:** [Kaggle Enveda CASMI26 challenge](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)
**Code:** repository private until release, available on request · Python, PyTorch

### BioReason (ongoing)
**Problem:** generate and rank biological hypotheses with a measure of confidence.
**Approach:** fine-tuned language models, retrieval-augmented generation and Bayesian uncertainty quantification.
**Code:** repository private until release, available on request · Python, PyTorch

---

Happy to walk through any of these in more detail
