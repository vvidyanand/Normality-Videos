# Normality

**Making the new normal easier.**

Normality is a YouTube channel about using Claude for real work, with no coding experience needed. This repository holds the code from the videos.

## Video 1: How I Run DFT Calculations Without Being a Programmer

**[Open the notebook in Google Colab](https://colab.research.google.com/github/vvidyanand/normality-videos/blob/main/water_dft_colab.ipynb)**

The notebook runs a real DFT calculation in your browser. It finds the shape of a water molecule and the energy needed to split it into atoms, so you can compare both with measured values.

1. Open the link above and sign in with a Google account.
2. Run box 1 to install the free tools (RDKit, PySCF and geomeTRIC).
3. Run box 2 to do the calculation. Water takes under a minute.

To try another molecule, change the `smiles` line in box 2. You will then get its energy and best shape. Larger molecules can take 10 minutes or more.

File: [`water_dft_colab.ipynb`](water_dft_colab.ipynb)
