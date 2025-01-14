# GENE UQ

GENE is treated as a black box function and the uncertainty of the output given the input uncertainties is determined by running the code and observing the output.

The uncertainty information includes sensitivity information, the output distribution and its mean/variance.

GENE is assumed to be perfect and not affected by numerical uncertainties or missing physics.

# Formulas for UQ

## Expected value, Mean:

$$
E(f(\vec{x})) = \int f(\vec x) \, d\vec{x}
$$

Assuming 