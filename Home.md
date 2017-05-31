Changes from the CCS-Lab (original) branch:

- In PVL, Included Trial Dependent Choice rather than just Trial Independent Choice for both the Delta and Decay Learning Rules.
- Changed the priors on sigma from Cauchy(0,5) to a InvGamma(5,1) prior on sigma^2 for PVL Delta/Decay learning TD/TI choice models
- An error comes up when I install this package with new .stan files in the /exec folder.  Instead I need to put those .stan files in another folder and point to them (in)directly.  