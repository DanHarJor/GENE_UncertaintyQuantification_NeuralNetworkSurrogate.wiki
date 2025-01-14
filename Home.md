# GENE UQ

GENE is treated as a black box function and the uncertainty of the output given the input uncertainties is determined by running the code and observing the output.

The uncertainty information includes sensitivity information, the output distribution and its mean/variance.

GENE is assumed to be perfect and not affected by numerical uncertainties or missing physics.

# Computing the UQ information 

## Expectation and Variance:

Where $f(\vec x)$ is GENE or a GENE surrogate model made via interpolation. $\vec x$ represents the uncertain inputs. $P(\vec{x})$ is the joint probability distribution for the uncertain inputs; this is determined experimentally. $d\vec x$ is the range of validity for the uncertain inputs; for example if $P(\vec x)$ is made of uniform distributions then $d\vec x$ covers the uniform distribution bounds. For Gaussian input uncertainties $d\vec x$ would cover the 95% confidence interval. 

$$
E(f(\vec{x})) = \int P(\vec x) f(\vec x) \ d\vec{x}
$$
$$
Var(f(\vec{x})) = E(f(\vec x)^2) - E(f(\vec x))^2
$$

## Sensitivity Information ie sobol indices
The sobol indices are a measure of how much the output varies as an input varies using their relative variances. First order sobol indices isolate a single $x_i$ and compute how much its ability to vary will affect the output. 

$$S_i = \frac{Var\left[E[f(\vec x)|x_i]\right]}{Var[f(\vec x)]} $$

1. $E(f(\vec x)|x_i)$
Meaning: This is the conditional expectation of the output $f(\vec x$ given the input $x_i$.
Interpretation: It represents the average value of $f(\vec x)$ when $x_i$ is fixed, while all other input variables are allowed to vary. Essentially, it isolates the effect of $x_i$ on $f(\vec x)$.
2. $Var[E(f(\vec x)|x_i)]$
Meaning: This is the variance of the conditional expectation $E(f(\vec x)|x_i)$.
Interpretation: It measures how much the average value of $f(\vec x)$ changes as $x_i$ changes. This part of the equation captures the contribution of $x_i$ to the overall variability in $f(\vec x)$. To compute it $x_i$ can be sampled from its uncertainty distribution.
3. $Var(f(\vec x))$
Meaning: This is the total variance of the output $f(\vec x)$.
Interpretation: It represents the overall variability in $f(\vec x)$ due to all input variables. This serves as the denominator in the Sobol index equation, normalizing the contribution of $x_i$ to the total variance.

Putting It All Together
Sobol Index $S_i$ quantifies the proportion of the total variance in (f(\vec x)) that can be attributed to the variability in $x_i$ alone. A higher $S_i$ value indicates that $x_i$ has a significant impact on $f(\vec x)$, while a lower value suggests a lesser impact.

We can potentially feed a surrogate model into scipy for sobel indices computation.
https://docs.scipy.org/doc/scipy-1.15.0/reference/generated/scipy.stats.sobol_indices.html

There are higher order sobel indices that take into account of more parameters at a time. The higher the order the more accurate of a surrogate model we will need ie more training data. I am not sure what order is necessary.

# Are we doing UQ or making a surrogate model? Both
The difference between these is how you decide where to place the samples and when you have enough samples. 

## Doing UQ
If one only cares about mean and variance one may stop generating samples once the integral of the surrogate model converges. The integral of the function is all that is required to compute the mean and variance, so the surrogate model doesn't need to accurately reproduce the function at every part of the space, it can smooth through some variations and provide an accurate integral. The issue here is that an accurate integral isn't necessarily enough to compute the sobol indicies.

There are sampling methods that aim to efficiently sample for an accurate integral **OR** accurate sobel indices, in terms of both location of samples and when to stop sampling.

## Making a surrogate model
If one were to make an accurate surrogate model and be confident it was accurate then one could also be confident in the UQ information derived from it. Although getting an accurate surrogate model will inevitably require more parent model evaluations. Also determining it is an accurate surrogate model typically involves a test data set (ie even more model evaluations). This is unnecessary if we are only interested in UQ information.

There are sampling methods that aim to create an accurate surrogate model, both in terms of location of the samples and when to stop sampling. 

## Conclusion
To perform black box UQ we need **a surrogate model** but it does not need to be an _accurate_ surrogate model. 

### The question is what sampling strategy do we use?
I propose a hybrid approach. I suppose we select the location of the points that aims to achieve an accurate surrogate model but we stop sampling when the functions integral and Sobel indices have converged. This way we get over the need to select if we want mean/variance or Sobel indices and by prioritising surrogate model accuracy we are prioritising both mean/variance and Sobel indices equally. Yet we do not need an accurate surrogate model so we stop sampling early, when we have convergence on the quantities of interest.

### Alternative Stopping Criteria:
Alternative stopping criteria could derived with the surrogate model uncertainty. Various methods can be used to determine how certain a surrogate model is that it knows the true parent model value for a given input point. These could be used to determine its uncertainty about the integral of the function or its uncertainty of the sobel index value. This could potentially be used to determine when to stop sampling and could potentially require less samples than waiting to convergence.

# Making A GENE surrogate model is easy (once we have chosen the data points)
Because GENE is deterministic and we are ignoring numerical uncertainties, the best surrogate model is one that goes straight though the data points smoothly. This is also known as interpolation or overfitting. So to determine if we have the **best surrogate model given our data points** we simply need to check that it matches the training data and is smooth between them. No test data is needed, (although it would be needed to determine if our surrogate model is accurate between the training data points).

This can be achieved using GPR and setting the length-scale to be equal to or less than the minimum distance between data points. (distance metrics are tricky in high dimensions)

NN are often not smooth and an approach to solve this is to use a Gaussian activation function, also known as an RBF network. (Neural networks work well in high dimensions)

Polynomial interpolation can be used if the samples are in a grid or sparse grid.

# Sampling Strategies
Since making a GENE surrogate model from the samples is _easy_ the main focus of the work should in the sampling strategies deployed.

We will deploy adaptive/active sampling strategies. This is when some samples are taken and analysed to determine where the next samples should be or if we already have enough samples.

## Sparse Grids
Like a full grid but with missing points. Designed for efficient sampling of a function given a goal and assumptions.  
### Static Grid
No adaptivity. It was designed specifically for efficiently sampling points for an accurate integral given a smoothness assumption and that each input is independent and equally important. 
Tools: SG++, SparceSpACE, Ionut Farcas - Dimensionally Adaptive
### Dimensionally Adaptive
The grid has higher resolutions along dimensions that have higher Sobel indices ie sensitivities or importances. Can break the independence and equal importance assumption.
### Locally Adaptive
The grid has higher resolution in spatial regions of local features. Eg a bump in a otherwise flat space would have a higher density of grid points. Can potentially break the smoothness assumption (more difficult).

This method uses the surrogate model made from a low resolution grid and tests it with the points on a high resolution grid and refines the points with the greatest surrogate model error. When a grid point is refined the grid resolution is increased around that point.

### Dimensionally Locally Adaptive
There are many methods trying to combine the two types of adaptivity. SparceSpACE potentially has a good implementation of this. 

## Active Learning and Dimensionality Reduction
### Active Learning
Usually done with random sampling rather than grids although grids can be used. Comparable to locally adaptive sparse grids. It begins with a pool of unlabelled data points. Most methods use some sort of surrogate model relative uncertainty and assess the uncertainty for each point in the pool. The point with the highest uncertainty is selected to be labelled by GENE.

In non-stationary GPR the points with the lowest length-scale can be selected as these have the least smoothness and require more points for an accurate surrogate model.

The points with the highest surrogate model gradient can be selected. High gradient indicates low smoothness and more points required for accuracy.  

tools:
https://scikit-activeml.github.io/scikit-activeml-docs/latest/

### Dimensionally Reduction
PCA, NN auto encoders can reduce the dimensionality of the input space to an intrinsically lower D space. Then the samples can be made in the low D space and mapped back to the original dimensionality for labelling. Since PCA is linear it would achieve something similar to dimensionally adaptive sparse grids that use first order Sobel indices. Non-linear methods such as autoencoders could potentially find lower intrinsic dimensionalities.

# Sampling Strategy Comparison
It is important we use relevant metrics for comparison. If a strategy targets an accurate integral then it would be unfair to measure it's success based on direct model accuracy.
## Dummy Function
The maximum of many multivariate gaussian function can be used as the parent function to test the methods, it somewhat resembles GENE mode transitions.
![image](https://github.com/user-attachments/assets/12c67540-5297-4f7f-99e1-f00562dacbf6)
![image](https://github.com/user-attachments/assets/9ced65bb-5a19-499d-971e-94be3a592482)
![image](https://github.com/user-attachments/assets/5cf63138-5ef0-4a16-b3bb-ca1831548602)
![image](https://github.com/user-attachments/assets/51552a76-8d2b-4188-9954-91009b66b479)
This can be altered for different numbers of dimensions and gaussians. We will stick to 2D for now so that the results are plottable. 

SG++: Has the issue that the target function must smoothly go to 0 at the input boundaries.

## SparceSpACE:
I cannot find the dimension/spatially adaptive procedure Ionuts suspects should be here based on a conversation with the creator. 
There are multiple options expressed in different tutorial files:
### Tutorial.ipynb
https://github.com/obersteiner/sparseSpACE/blob/master/ipynb/Tutorial.ipynb
This file contains dimensionally and spatially adaptive methods but no hybrid methods. All the methods in this file are aiming for an accurate integration. 

Spatially Adaptive Schemes in this tutorial:
 - FixedScheme
 - CellScheme
 - SingleDimension

### Grid_Tutorial.ipynb
https://github.com/obersteiner/sparseSpACE/blob/master/ipynb/Grid_Tutorial.ipynb
An influential hyperparameter seems to be the selection of the base grid. These are grids that are originally defined in the static case to provide various advantages when different assumptions are made. They can all also be used for the adaptive procedure. SparceSpACE allows a different grids for different dimensions. 

### Extend_Split_Strategy_Tutorial.ipynb
https://github.com/obersteiner/sparseSpACE/blob/master/ipynb/Extend_Split_Strategy_Tutorial.ipynb



