# Automated discovery of dimensional reductions in coupled oscillators
 
This code supplements the research article **"Automated discovery of dimensional reductions in coupled oscillators"** (Link to be inserted later).
 
## Overview
We train autoencoders on trajectories of coupled-oscillator systems and show that it recovers both the intrinsic low dimensionality and the underlying group structure given by the Watanabe–Strogatz framework. 
 
## Contents of the notebooks

### `a) Kuramoto.ipynb`
Autoencoder trained on identical Kuramoto oscillators. This notebook:
- Sweeps the latent dimensions to identify the analytically predicted reduced dimensions and checks robustness across random seeds;
- evaluates how the trained autoencoder generalises to unseen initial conditions and different coupling strengths;
- computes the corresponding Watanabe–Strogatz (WS) variables;
- computes the R² score of a regression between the latent variables and the WS variables, to show that the latent space encodes the WS variables;
- compares the latent dimension with PCA and Isomap estimates.

### `b) Josephson.ipynb`
Autoencoder trained on identical Josephson junctions. This notebook:
- Sweeps the latent dimensions to identify the analytically predicted reduced dimensions and checks robustness across random seeds;
- evaluates how the trained autoencoder generalises to unseen initial conditions and different coupling strengths;
- computes the corresponding WS variables;
- computes the R² score of a regression between the latent variables and the WS variables, to show that the latent space encodes the WS variables;
- compares the latent dimension with PCA and Isomap estimates;
- perturbs each latent variable and measures the change in the decoder output, to uncover the Möbius structure of the latent space.

### `c) Kuram_Lorentzian.ipynb`
Autoencoder trained on non-identical Kuramoto oscillators with Lorentzian-distributed frequencies. This notebook sweeps the latent dimensions for each distribution width Γ. It serves as a control experiment, since the WS reduction no longer applies in this case.

## Requirements

These [Jupyter](https://jupyter.org/) notebooks require the following Python packages:

- [NumPy](https://numpy.org/)
- [SciPy](https://scipy.org/)
- [Matplotlib](https://matplotlib.org/)
- [scikit-learn](https://scikit-learn.org/)
- [PyTorch](https://pytorch.org/)
