# GENE UQ

GENE is treated as a black box function and the uncertainty of the output given the input uncertainties is determined by running the code and observing the output.

The uncertainty information includes sensitivity information, the output distribution and its mean/variance.

GENE is assumed to be perfect and not affected by numerical uncertainties or missing physics.

# Formulas for UQ

## Expectation and Variance:

Where $f(\vec x)$ is GENE or a GENE surrogate model made via interpolation. $\vec x$ represents the uncertain inputs. $P(\vec{x})$ is the joint probability distribution for the uncertain inputs; this is determined experimentally. $d\vec x$ is the range of validity for the uncertain inputs; for example if $P(\vec x)$ is made of uniform distributions then $d\vec x$ covers the uniform distribution bounds. For Gaussian input uncertainties $d\vec x$ would cover the 95% confidence interval. 

$$
Exp(f(\vec{x})) = \int P(\vec x) f(\vec x) \ d\vec{x}
$$
$$
Var(f(\vec{x})) = Exp(f(\vec x)^2) - Exp(f(\vec x))^2
$$

Assuming 