# fRMI GLM statistics
## contrast between 2 parametric modulators ?
The simpler or more practical solution is to perform the contrast at the subject-level & perform a t-test on the constrast estimate at the the group level.

## normalization of categorical regressors ? 
The normalization will only affect the beta and contrast estimates without influencing the signifcance estimates.
Select a normalization that balance the variance across the experimental conditions. (ex: 1/-1 for balanced design)

## spatial smoothing of contrast map ?
There is non principled reason to smooth after the RFT model, 
except reducing between-subject spatial variability of the contrast map at the group level.

## test for consistent evidence in favor of undirectional contrast ?
* Test for bimodal distributions at the group-level (ex: Gaussian Mixture Models) but requires a big sample size (n~100)
* Bayesian model comparison between an alternative hypothesis (beta ~= 0) and null hypothesis (beta = 0)
* TO CHECK: Chi-2 test on the squared estimate of the constrast

# multiple comparison correction for number of model tested ? 
The correction should apply to independant tests, we usually test parametric effect with multiple models which are consistent between them and the practice is to not apply corrections. 
The ideal theoretical approach would be to estimate the similarity between models and apply a correction depending on the dissimilarity between models. 
If the different models have a common functionnal form, you can perform a bayesian model average across models to test for significance of the posterior parameter estimate.

# glm model for mixed within-subject & between-subject designs ? 
* Apply a contrast within-subject and after, test for significance of your contrast at the group-level.

# Mixed Models
You can use this function "fitglme" for GLM models from the statistical toolbox
or this function "VBA_MFX" for non-linear models from the VBA toolbox.

# family-level model comparison?

# smoothing in the context of Random-Field Theory?
* RFT assumes smoothness of the temporal or spatial field modeled, therefore it will 
apply a less stringent correction than bonferroni for autocorrelated signals
* Artificial smoothing of the signal during preprocessing immposes this assumption but induce a loss 
of the signal (spatial or temporal) precision 
* Matching-filter theorem: the smoothing kernel of your signal can't be below the sampling rate 
* Prior justification of the smoothing kernel length:
 * * for BOLD signal, it is assumed to be ~ 6-8 mm for spatial kernels
 * * for unknow signal smoothness, start with raw signal to estimate prior smoothness of your signal by applying RFT without any effect of interest.




