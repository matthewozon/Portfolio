# Portfolio
Selection of repositories and papers

showcasing optimization and inverse problem applications, record of application of Neural Networks

Some applications are published in peer reviewed papers, some are standalone GitHub repositories

Data representation?

convex optimization, stochastic optimization

the projects are implemented


# Published work

## BAYROSOL

BAYROSOL is a suite of packages that allow for parameter estimation (along with associated uncertainties) of the general dynamic equation for aerosol particles (particulate matter in suspension in the atmosphere). The Julia code is published on Zenodo (and of GitHub [BAYROSOL.jl](https://github.com/matthewozon/BAYROSOL.jl/tree/master)).

The paper lying the mathematical grounds and tests on simulated data is available in the journal [GMD](https://gmd.copernicus.org/articles/14/3715/2021/), and an application to experimental data can be found in the journal [ACP](https://acp.copernicus.org/articles/21/12595/2021/acp-21-12595-2021.html) (it is an application to non-trivial atmospheric chemistry experiment). This framework has also been used for inverting/combining data from multiple sources (i.e. coming from non-homogeneous independent type of measurement devices) in the [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930)

## AeroInverter

Still applied to aerosol physics, the package [AeroInverter](https://version.helsinki.fi/atm-public/aeroinverter) is showcased in the [Journal of Aerosol Science](https://www.sciencedirect.com/science/article/pii/S0021850221005930); there we designed multiple methods for combining data from multiple sources and estimate the quantity of interest. 

## Classification

An application of Convolutional Neural Network to classification of images in published in [ACP](https://acp.copernicus.org/articles/18/9597/2018/). This project arose from a simple problem, classifying 20 years worth of atmospheric data is a consistent way; we chose to train a few layers from the pretrained AlexNet model and specialize it to specific representation of our data (in the form of 2D heat maps)



# GitHub repository

This is  selection of repository of interest, not necessarily from a coding point of view, but to show what I am able to create and bring as a person that can reason (for the rest, an AI agent can do most of it)

Note that not all repository are public yet, but will soon become once they are ready enough for sharing... some projects are still on going. If you show any interest in knowing more about specific repositories, I'd be happy to talk about it.

## PINN-for-Segmentation-and-Classification

The repository [PINN-for-Segmentation-and-Classification](https://github.com/matthewozon/PINN-for-Segmentation-and-Classification) shows an application of Physics Informed Neural Network applied to segmentation and classification of stochastic time series. The purpose is to detect significant changes in a signal that would suggest that the observed system flipped from one state to another.

Implemented in python, using PyTorch.

## StateOilIceberg (On going)

[StateOilIceberg](https://github.com/matthewozon/StateOilIceberg) is a Julia repository that shows an application of the framework [Flux.jl](https://fluxml.ai/Flux.jl/stable/) for training a CNN, but this in not the main point of the repository; it is the attempt to estimate uncertainty on the classification (ship vs iceberg). 

(Will be a late entry to the Kaggle competition [Kaggle Statoil/C-CORE Iceberg Classifier Challenge](https://www.kaggle.com/c/statoil-iceberg-classifier-challenge))


## CASMI26 (On going)

[CASMI26](https://github.com/matthewozon/casmi26) is a Python repository built for predicting the 2D chemical structure of small (unknown) molecules from mass spectra. The model relies on library matching and transformers for creating on output that is an array of multiple plausible ranked candidate molecules.

Implemented in python, using PyTorch.

(Aimed at becoming an entry to the Kaggle competition [Kaggle Statoil/C-CORE Iceberg Classifier Challenge](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) if I can dedicate enough time before the deadline)

## BioReason (On going)

A biological hypothesis reasoning agent combining fine-tuned language models, retrieval-augmented generation, and Bayesian uncertainty quantification.

[BioReason](https://github.com/matthewozon/bioreason)

Implemented in python, using PyTorch.


## Stochastic optimization

An important piece on my PhD work is about stochastic optimization (simulated annealing) on graphs and applied to specific Magnetic Resonance Images (MRI). The tools were developed in C/C++ [Tractoraphy tools](https://github.com/matthewozon/OptimalCardiacTractography/tree/master/algorithm/tractography). This is not as well organized as some other repository, but it captures the essence of my work. 



