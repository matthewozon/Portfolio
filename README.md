# Portfolio
Selection of repositories and papers

showcasing optimization and inverse problem applications, record of application of Neural Networks

Some applications are published in peer reviewed papers, some are standalone GitHub repositories

Data representation?

convex optimization, stochastic optimization


# Published work

## BAYROSOL

BAYROSOL is a suite of packages that allow for parameter estimation (along with associated uncertainties) of the general dynamic equation for aerosol particles (particulate matter in suspension in the atmosphere). The Julia code is published on Zenodo (and of GitHub [BAYROSOL.jl](https://github.com/matthewozon/BAYROSOL.jl/tree/master)).

The paper lying the mathematical grounds and tests on simulated data is available in the journal [GMD](https://gmd.copernicus.org/articles/14/3715/2021/), and an application to experimental data can be found in the journal [ACP](https://acp.copernicus.org/articles/21/12595/2021/acp-21-12595-2021.html) (it is an application to non-trivial atmospheric chemistry experiment). This framework has also been used for inverting/combining data from multiple sources (i.e. coming from non-homogeneous independent type of measurement devices) in the [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930)

## AeroInverter

Still applied to aerosol physics, the package [AeroInverter](https://version.helsinki.fi/atm-public/aeroinverter) is showcased in the [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930); there we designed multiple methods for combining data from multiple sources and estimate the quantity of interest. 

## Classification

An application of Convolutional Neural Network to classification of images in published in [ACP](https://acp.copernicus.org/articles/18/9597/2018/). This project arose from a simple problem, classifying 20 years worth of atmospheric data is a consistent way; we chose to train a few layers from the pretrained AlexNet model and specialize it to specific representation of our data (in the form of 2D heat maps)

