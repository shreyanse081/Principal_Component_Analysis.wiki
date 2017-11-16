The Algorithm Contains 5 main steps, and they are as follows:
### **1. Preprocessing:**
The preprocessing part can make the diﬀerence between a useful model and no model at all. One term for preprocessing is called autoscaling, which is the combination of mean centering and standardization. Standardization is one type of scaling where each value is scaled by 1/STD. In our data set we know that all the scores lies between 1 and 9, so scaling will not be necessary. In other cases attributes/variables can have scores where there is natural to have other values than just 1-9 (i.e. any other type: age, length, volume, time, newton, etc.), in these cases we probably need to do a standardization. 

We mean center each attribute vector _Xi_ by this formula: _Xij=Xij-X'ij_

### **2. PC Model:**
The method involves decomposing a data matrix _X_ into a structure part and a noise part. The PC model is the matrix product _TP^T_ (the Structure):

_X = TP^T + E = Structure + Noise_

In ﬁgure 1 (on next page) we can see how scores and loadings form the _TP_ (Structure) part of the equation. This summation will get us back to _X_, but what we are interested in is each of the scores and loadings which are collected in _(TP^T)_. We assume that _X_ can be split into the sum of the matrix product _TP^T_ and the residual matrix _E_. And wish to use _T_ and _P_ instead of _X_. About the number of PCs, there is a maximum, and that is the least of _n or p (min(n,p))_ of the data matrix. We have 336 objects and 17 variables in our cheese data set _(n=336, p=17)_, so that means there can be a maximum of 17 PCs. If we use all 17 we will have a full model, but then we have only replaced the variable space with a new coordinate system, the PC-space. And there has been no separation, so _E_ will be equal to 0. The separation of the structure part and the noise part is one the strengths of a PCA. That is why we are typically most interested in the ﬁrst few PCs (usually PC1 and PC2), where there should be most explained variance, and if not _min(n,p)=2_ should yield separation of structure and noise.

We want the structure part to have a high percentage of explained variance and the noise to be collected in _E_. For this to happen, as best as possible, we need to ﬁnd an optimum number of PCs. This can be a non-trivial task. Because we don’t want to be removing information about our data set, but still there is great advantage in the separation of the structure and the noise. To search for the optimum number of PCs, we use the E-matrix.

![](https://github.com/shreyanse081/Principal_Component_Analysis/blob/master/Untitled%20Diagram.png)
