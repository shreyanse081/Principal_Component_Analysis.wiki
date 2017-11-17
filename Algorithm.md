The Algorithm Contains 5 main steps, and they are as follows:
### **1. Preprocessing:**
The preprocessing part can make the diﬀerence between a useful model and no model at all. One term for preprocessing is called autoscaling, which is the combination of mean centering and standardization. Standardization is one type of scaling where each value is scaled by 1/STD. In our data set we know that all the scores lies between 1 and 9, so scaling will not be necessary. In other cases attributes/variables can have scores where there is natural to have other values than just 1-9 (i.e. any other type: age, length, volume, time, newton, etc.), in these cases we probably need to do a standardization. 

We mean center each attribute vector _X<sub>i</sub>_ by this formula: 

> ### _X<sub>ij</sub>=X<sub>ij</sub>-X'<sub>ij</sub>_

### **2. PC Model:**
The method involves decomposing a data matrix _X_ into a structure part and a noise part. The PC model is the matrix product _TP<sup>T</sup>_ (the Structure):

> ### _X = TP<sup>T</sup> + E = Structure + Noise_

In ﬁgure 1 (on next page) we can see how scores and loadings form the _TP_ (Structure) part of the equation. This summation will get us back to _X_, but what we are interested in is each of the scores and loadings which are collected in _(TP<sup>T</sup>)_. We assume that _X_ can be split into the sum of the matrix product _TP<sup>T</sup>_ and the residual matrix _E_. And wish to use _T_ and _P_ instead of _X_. 

About the number of PCs, there is a maximum, and that is the least of _n or p (min(n,p))_ of the data matrix. We have 336 objects and 17 variables in our cheese data set _(n=336, p=17)_, so that means there can be a maximum of 17 PCs. If we use all 17 we will have a full model, but then we have only replaced the variable space with a new coordinate system, the PC-space. And there has been no separation, so _E_ will be equal to 0. The separation of the structure part and the noise part is one the strengths of a PCA. That is why we are typically most interested in the ﬁrst few PCs (usually PC<sub>1</sub> and PC<sub>2</sub>), where there should be most explained variance, and if not _min(n,p)=2_ should yield separation of structure and noise.

We want the structure part to have a high percentage of explained variance and the noise to be collected in _E_. For this to happen, as best as possible, we need to ﬁnd an optimum number of PCs. This can be a non-trivial task. Because we don’t want to be removing information about our data set, but still there is great advantage in the separation of the structure and the noise. To search for the optimum number of PCs, we use the E-matrix.

![](https://github.com/shreyanse081/Principal_Component_Analysis/blob/master/resources/Collection%20of%20scores%20and%20Loading.png)

### **3. Scores: T**

The Scores, structure part of the PCA. Summary of the original variables in X that describe how the different rows in X (observations) relate to each other. In the T-matrix column 1 _(t<sub>1</sub>)_ is the scores of the first PC. The second column contains the scores of the second PC, and so on. The term scores can be ambiguous, what we mean are the elements in the T-matrix. Without any further specification. 

The scores give us one of the most powerful tools that Principal-Component-based methods can offer us. The Score plot. It is simply scores plotted against each other. The most usual score plot has scores of PC1 plotted against the scores of PC2. It could also be called a map of samples. 

### **4. Loading: P**

The Loadings, structure part of the PCA. The weights (influence) of the variables in X on the scores T. Of the loadings we can see which variables that are responsible for patterns found in scores, T, using the Loadings plot. This plot is simply the loadings of a PC plotted against the loadings of another PC. We can see how the scores and loadings relate, and that is
very important about this plot. The loadings plot could be called a map of variables.

### **5. Residuals: E**

The Residuals (E-matrix), is the noise part of the PCA, a n x p large Matrix. E is not part of the model. It will be the part of X which is not explained by the model _TP<sup>T</sup>_ . That is why it should generally not be "large", that would mean we have removed much information. Which, furthermore, will give us a poor PC model. Hopefully, it should be no more than noise of some sort (i.e. differences, on a score on same sample and variable, between assessors).

The evaluation of E is always relative to the average object of X (in variable space), which is the origo in the PC-space. This average object can also be thought of as the first approximation to X, or the 0th PC _(PC<sub>0</sub>)_.

As we calculate more PCs, the residual variance will change. We start off with a E<sub>0</sub> with a residual variance of 100% and an explained variance of 0% (in the model). Actually, at this stage we don't have the TP<sup>T</sup> term, yet. TP<sup>T</sup> equals to 0. The other way around, when we have a full model, E equals to 0 and we have 100% explained variance (but also with all the noise). Throughout the calculation of PCs:

> ### _ExplainedVariance + ResidualVariance = 100%_

This is what we use to find the optimum number of PCs. We can plot the change in residual variance, as the number of PCs increase. And, by human interpretation, select the best number.

The size of E is expressed in terms of squared variance. This is by proper statistical fashion, because E is an error term. So, there will be summation of squares of the elements in the E-matrix. This can be done either along the rows of the E-matrix, which will give us object residuals, or down along columns, which will give us variable residuals. Let us take a look at object residuals. For each row we will get a sum e<sup>2</sup><sub>i</sub> for object i. We will be looking at the total residual variance, for all the objects simultaneously. Though we could have been looking at the residual variance for each object or variable, but this we would only do in special cases (i.e. with outliers. Note: The PCA module must be modified to return such results). We get a measure of the distance between the objects in variable space and the representation of the objects in PC-space by this formula:

 > ### _e<sup>2</sup><sub>tot</sub> = &#8721;<sup><sup>n</sup></sup><sub><sub>i=1<> /sub></sub>(e<sup>2</sup><sub>i</sub>)_

The smaller these distances are, the closer the PC model representation of the objects is to the original objects. This sum will be decreasing as the number of PCs increase (e<sup>2</sup><sub>tot0</sub> > e<sup>2</sup><sub>tot1</sub>).