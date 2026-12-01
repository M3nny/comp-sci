The common idea of this chapter is to **replace mathematical formulas with computation**, and strong parametric assumptions with weaker ones.


A **parametric** model assumes the data are i.i.d. from a distribution $P_\theta$, where $\theta$ lives in a finite-dimensional set (for example $\theta=(\mu,\sigma^2)$ for a normal).

A **nonparametric** method does not fix such a family, although _it is not assumption-free_, in fact depending on the method it still relies on independence, exchangeability under the null hypothesis, continuity, symmetry of paired differences, or stability of the algorithm.

The right question is always: _which assumptions make my conclusion valid?_

---
### Monte Carlo approximation and its error
Suppose we want a quantity $\tau = E\{g(Y)\}$, where $Y$ is a random variable with distribution $P$ and $g$ is some function (for example a statistic).

When this expectation has no closed form, we simulate $B$ independent replicates $Y^{(1)},\dots,Y^{(B)} \overset{iid}{\sim} P$ and use:
$$\hat\tau_{MC}=\frac1B\sum_{b=1}^B g\big(Y^{(b)}\big),\qquad \widehat{SE}_{MC}=\frac{s_g}{\sqrt B},$$
where $s_g$ is the sample standard deviation of the values $g(Y^{(b)})$ and $b$ is just the index of the simulation replicate.

The error shrinks only at rate $B^{-1/2}$, so four times more replicates only halve the error.

We have **two kinds of errors**:
- _Statistical error_: is controlled by the sample size $n$ of the real data $(y_1,\dots,y_n)$
- _Monte Carlo error_: is controlled by $B$, increasing $B$ never creates new information about the population

---
### Empirical distribution and the plug-in principle
Most parameters are **functionals** of the distribution function $F$ (i.e. $\theta=T(F)$) (mean, median, quantiles, variance).

The **plug-in estimator** replaces the unknown $F$ with the **empirical distribution function**:
$$\hat F_n(y)=\frac1n\sum_{i=1}^n \mathbf 1\{y_i\le y\},\qquad \hat\theta_n=T(\hat F_n).$$
$\hat F_n(y)$ is the proportion of observations that are $\le y$.

It puts mass $1/n$ on each observation and converges uniformly to $F$.
>This one idea underlies permutation tests, the jackknife and the bootstrap.


### Permutation (randomization) tests
![[Permutation test workflow.png|480]]

#### Two-sample
Under $H_0:F_A=F_B$ (both groups come from the same distribution), the group labels A/B carry no information, so the pooled observations are **exchangeable with respect to the labels**.

The **test** works like this:
1. Compute the statistic $T_{obs}$ on the real labels (e.g. difference in means)
2. Randomly reassign the labels $B$ times and recompute the statistic each time, getting $T^{\pi_1},\dots,T^{\pi_B}$. This is the null distribution
3. The Monte Carlo p-value is the fraction of permuted statistics at least as extreme as the observed one:
$$\hat p=\frac{1+\sum_{b=1}^B \mathbf 1\{|T^{\pi_b}|\ge|T_{obs}|\}}{B+1},\qquad \widehat{SE}_{MC}\approx\sqrt{\frac{\hat p(1-\hat p)}{B}}.$$
>The "+1" counts the observed data, which is itself one of the possible permutations (and prevents a p-value of exactly 0).

There are $\binom{n_A+n_B}{n_A}$ distinct label assignments, if this is small, one can enumerate them all and get an **exact test**.

For **paired data** (or a one-sample test), permuting all observations would destroy the pairing.
The exchangeable operation is instead a **sign flip** of each difference, $D_i\to\pm D_i$, giving $2^n$ equally likely patterns.

The permutation distribution is always generated _under $H_0$_.

#### One-sample (paired case)
Let $D_i=Y_{i,new}-Y_{i,old}$, the sharp null is $H_0:Y_{i,new}=Y_{i,old}$ for every unit $i$ ("sharp" because it says the treatment has _no effect on any unit_).

Under it, swapping "new" and "old" inside pair $i$ turns $D_i$ into $-D_i$.
So the randomization step is an independent sign flip:
$$D_i^{*(r)}=S_i^{(r)}D_i,\qquad P(S_i^{(r)}=1)=P(S_i^{(r)}=-1)=\tfrac12 .$$
All $2^n$ sign patterns are equally likely, so the exact conditional null distribution of a statistic $T$ is:
$$P_0\big(T^*=t\mid |D_1|,\dots,|D_n|\big)=\frac{\#\{s\in\{-1,1\}^n:\ T(s_1D_1,\dots,s_nD_n)=t\}}{2^n}.$$
It is valid without assuming normal differences, because it follows only from the sign-flip symmetry.

The same idea tests a median: under $H_0:\mathrm{Med}(X)=med_0$ the observations can be flipped around $med_0$.

### Sign, rank and distribution-free tests
A **rank** is the position of an observation in the ordered list of values (smallest = 1). 

Rank-based tests use ranks instead of raw values, so their null distribution does not depend on the (continuous) underlying distribution.

Each test has a different null hypothesis:

|Design|Test|Null hypothesis|R function|
|---|---|---|---|
|Paired / one-sample|Wilcoxon signed-rank|$D_i$ symmetric about 0|`wilcox.test(paired=TRUE)`|
|2 independent groups|Wilcoxon rank-sum (Mann–Whitney)|$F_A=F_B$; effect $P(Y_A>Y_B)$|`wilcox.test()`|
|$k$ independent groups|Kruskal–Wallis|$F_1=\dots=F_k$|`kruskal.test()`|
|Any statistic|Permutation|exchangeability under $H_0$|`coin`|

#### Wilcoxon signed-rank test (paired)
**Compute $D_i$ for each pair, drop zeros, rank the absolute values** $|D_i|$ from smallest to largest, and sum the ranks $R_i$ of the _positive_ differences:
$$W^+=\sum_{i:D_i>0}R_i .$$
If the effect is null, positive and negative differences are equally likely, so each rank enters $W^+$ with probability $1/2$.

With $n$ nonzero differences and no ties:
$$E_0(W^+)=\frac{n(n+1)}4,\qquad \mathrm{Var}_0(W^+)=\frac{n(n+1)(2n+1)}{24}.$$
The usual interpretation assumes the differences are symmetric around their center.

#### Wilcoxon rank-sum test (two independent groups)
**Pool all $n=n_A+n_B$ observations**, rank them, and sum the ranks belonging to group A:
$$W_A=\sum_{i\in A}R_i,\qquad E_0(W_A)=\frac{n_A(n+1)}2,\qquad \mathrm{Var}_0(W_A)=\frac{n_An_B(n+1)}{12}.$$
The expectation is $n_A$ times the average rank $(n+1)/2$, if group A tends to have larger values, $W_A$ is large.

#### Kruskal–Wallis test (three or more groups)
**Rank all $N$ observations together**, let $R_j$ be the sum of ranks in group $j$, which has $n_j$ observations, then:
$$H=\frac{12}{N(N+1)}\sum_{j=1}^k\frac{R_j^2}{n_j}-3(N+1).$$
Under $H_0$ all groups have the same distribution and, for large enough samples, $H\approx\chi^2_{k-1}$.

Intuitively, $H$ is large when the groups' average ranks differ from each other.

A significant result says _at least one group differs_, not _which_.

Follow-up pairwise tests must be corrected for multiple comparisons (e.g. **Holm's correction**).

#### Two-sample Kolmogorov–Smirnov (KS) test
It **compares the entire distributions**, so it can detect differences in location, spread or shape.

With $\hat F_{n_A}$ and $\hat G_{n_B}$ the two ECDFs:
$$H_0:F_A=F_B,\qquad D=\sup_y\big|\hat F_{n_A}(y)-\hat G_{n_B}(y)\big| .$$
$\sup_y$ means "the largest value over all $y$", so $D$ is the biggest vertical gap between the two ECDF curves.

---
### Jackknife: leave-one-out replications
Having computed $\hat\theta_n=t(d_n)$ from $d_n=(y_1,\dots,y_n)$, we often do not know its bias or variance.

The **jackknife deletes one observation at a time**:
$$\hat\theta_{(-i)}=t(y_1,\dots,y_{i-1},y_{i+1},\dots,y_n),$$
which gives exactly $n$ **deterministic replications**, with mean $\bar\theta_{(-\cdot)}=\frac1n\sum_i\hat\theta_{(-i)}$.

The estimates are:
$$  
\widehat{\mathrm{Var}}_{jack}=\frac{n-1}{n}\sum_{i=1}^n\big(\hat\theta_{(-i)}-\bar\theta_{(-\cdot)}\big)^2,\qquad  
\widehat{\mathrm{Bias}}_{jack}=(n-1)\big(\bar\theta_{(-\cdot)}-\hat\theta_n\big),  
$$
and the bias-corrected estimator is $\hat\theta_n-\widehat{\mathrm{Bias}}_{jack}$ (which may increase the variance). 

The factor $(n-1)/n$ rescales the small spread of leave-one-out values to match the variability of the full-sample statistic.

The jackknife **works well for smooth statistics** (means, regression coefficients, correlations) but is **unreliable for non-smooth ones** (median, quantiles) or extreme order statistics (min, max).

Its replications also serve as an **influence diagnostic**: the deleted observation that moves $\hat\theta$ the most is the most influential.

![[Jackknife.png|496]]

### Bootstrap
A nonparametric bootstrap sample $D_n^{*(b)}=(Y_1^*,\dots,Y_n^*)$ consists of $n$ independent draws from $\hat F_n$, that is: $n$ observations drawn **with replacement** from the data.

For $b=1,\dots,B$ we recompute $\hat\theta^{*(b)}=t(D_n^{*(b)})$ and use the distribution of $\hat\theta^*-\hat\theta$ to mimic the (unknown) sampling distribution of $\hat\theta-\theta$. In other words, the unknown $F$ is replaced by $\hat F_n$.

We have that:
$$  
\bar\theta^*=\frac1B\sum_{b=1}^B\hat\theta^{*(b)},\qquad  
\widehat{SE}_{boot}=\sqrt{\frac1{B-1}\sum_{b=1}^B\big(\hat\theta^{*(b)}-\bar\theta^*\big)^2},  
$$
$$  
\widehat{\mathrm{Bias}}_{boot}=\bar\theta^*-\hat\theta,\qquad  
\hat\theta_{bc}=\hat\theta-\widehat{\mathrm{Bias}}_{boot}=2\hat\theta-\bar\theta^* .  
$$

**Confidence intervals** (with $q^*_\gamma$ the $\gamma$-quantile of the bootstrap replicates):
- _Percentile_: $[q^*_{\alpha/2},\,q^*_{1-\alpha/2}]$
- _Basic_: $[2\hat\theta-q^*_{1-\alpha/2},\,2\hat\theta-q^*_{\alpha/2}]$
- _BCa_: percentile limits adjusted for bias (constant $z_0$ from the bootstrap) and skewness (acceleration constant $a$ from the jackknife influence values)

The bootstrap has **two error components**:
- _Statistical error_: ($\hat F_n\ne F$) is reduced only by a larger $n$
- _Simulation error_: (finite $B$) is reduced by increasing $B$
>A larger $B$ cannot repair a small or unrepresentative sample.

The are two schemes to use **bootstrap for regression**:
- _Pairs bootstrap_: resample whole rows $(Y_i,X_i)$ and refit, it treats predictors as random and is robust to heteroscedasticity (non-constant error variance)
- _Residual bootstrap_: keep $X$ fixed, resample the residuals $\tilde e_i$ and build $Y_i^*=\hat Y_i+e_i^*$, it assumes identically distributed errors with constant variance and a correct mean function

**When the ordinary bootstrap fails**: dependent or non-identically distributed data resampled one by one, parameters on a boundary, extreme order statistics or very non-smooth statistics, and predictions far beyond the observed range.
![[Bootstrap.png]]

---
### Regression trees and recursive binary splitting
A regression tree partitions the predictor space into regions $R_1,\dots,R_J$ and predicts a constant in each:
$$\hat f(x)=\sum_{j=1}^J\hat c_j\mathbf 1\{x\in R_j\},\qquad \hat c_j=\frac1{|R_j|}\sum_{i:x_i\in R_j}y_i,$$
so the prediction is the mean response of the training points in the region ($|R_j|$ is their number).

The regions are built by **greedy recursive binary splitting**.
At a node containing the observations with indices in $A$, consider a predictor $k$ and threshold $s$.

They split the observations into:
$$A_L(k,s)=\{i\in A:x_{ik}<s\},\qquad A_R(k,s)=\{i\in A:x_{ik}\ge s\},$$
and the split is chosen to _minimize the residual sum of squares_:
$$RSS(k,s)=\sum_{i\in A_L}(y_i-\bar y_L)^2+\sum_{i\in A_R}(y_i-\bar y_R)^2,$$
where $\bar y_L,\bar y_R$ are the mean responses in the two groups.
>The same process is then repeated inside each child node.

For a numeric predictor the candidate thresholds are taken between consecutive observed values.
>"Greedy" means the algorithm picks the best split at the current node without looking ahead, rather than searching over all possible trees.

### Classification trees and impurity
When $Y$ is categorical, let $\hat p_k$ be the proportion of observations of class $k$ in node $A$. 

Two impurity measures (both zero for a pure node) are the **Gini index** and **Shannon cross-entropy**:
$$G(A)=\sum_k\hat p_k(1-\hat p_k),\qquad H(A)=-\sum_k\hat p_k\log\hat p_k .$$

A split into $A_L$ and $A_R$ is scored by its weighted decrease in impurity (shown for Gini):
$$\Delta G=G(A)-\frac{|A_L|}{|A|}G(A_L)-\frac{|A_R|}{|A|}G(A_R).$$
The algorithm picks the split with the largest decrease and recurses, the goal is to minimize the classification error.

### Overfitting, pruning, cross-validation
A deep tree fits the training data closely, but its predictions vary a lot when the data change.

**Cost-complexity pruning** trades fit against size, for a regression tree minimize:
$$\sum_{m=1}^{|T|}\sum_{i:x_i\in R_m}(y_i-\hat c_m)^2+\alpha|T|,$$
where $|T|$ is the number of terminal nodes (leaves) and $\alpha\ge0$ is the penalty per leaf: $\alpha=0$ keeps the full tree and larger $\alpha$ gives smaller trees.

For classification trees the classification error plays the role of the RSS.

In `rpart` the **complexity parameter** `cp` controls this trade-off (default 0.01; `cp=0` grows a large tree to prune afterwards).

The `cptable` reports for each tree size the cross-validated error `xerror` and its standard error `xstd`.

The **1-SE rule** selects the tree as follows:
1. Find the row with the minimum `xerror`
2. Set the cutoff to that minimum plus the `xstd` of the same row
3. Among rows with `xerror` below the cutoff, choose the tree with the fewest splits

This favors a simpler tree when its CV error is within one standard error of the minimum, it is a heuristic and does not prove the two trees perform equally.

Trees are easy to interpret, can represent interactions, and need no predictor scaling, but they are **unstable**: a small data change can alter an early split.

---
### Instability of a single tree and bagging
To show the instability,it is possible to check the first split changes from sample to sample (i.e. a single tree has high variance).

Since averaging reduces variance, the remedy is to **average many trees**.
![[Trees workflow.png|463]]

**Bagging (bootstrap aggregating)**
Let $D_n=\{(x_i,y_i)\}_{i=1}^n$ be the training set. For $b=1,\dots,B$:
1. Draw a bootstrap sample $D_n^{*(b)}$ of $n$ rows with replacement
2. Grow a _deep tree_ $\hat f^{*(b)}$ on it (a function returning the tree's prediction at any new point $x$)
3. Combine the $B$ predictions at $x$

For **regression** the combination is the average:
$$\hat f_{bag}(x)=\frac1B\sum_{b=1}^B\hat f^{*(b)}(x).$$

For **classification** with classes $k=1,\dots,K$ there are two rules:
- _Majority vote_: $\hat f_{bag}(x)=\arg\max_k\sum_{b=1}^B\mathbf 1\{\hat f^{*(b)}(x)=k\}$
	The class predicted by most trees ($\arg\max_k$ means "the $k$ that maximizes").
	
- **Averaged probabilities**: average the class proportions of the terminal nodes, $\hat p^{bag}_k(x)=\frac1B\sum_b\hat p_k^{*(b)}(x)$, and predict $\arg\max_k\hat p_k^{bag}(x)$
	This also gives an estimated probability.

$\hat f_{bag}$ is a Monte Carlo approximation of the ideal bootstrap average $E_*\{\hat f^*(x)\}$.
It is no longer a tree (interpretability is lost), but it is much more stable.

Trees are grown deep because _deep trees have low bias and high variance_, and averaging removes variance.

$B$ is not a tuning parameter in the usual sense: more trees never cause overfitting, they only stabilize the average (typically $B=100$–$500$ suffices).

**Why it works, and its limit**
If each tree's prediction at $x$ has variance $\sigma_T^2$ and any two trees have correlation $\rho$, then:
$$\mathrm{Var}\{\hat f_{bag}(x)\}=\rho\,\sigma_T^2+\frac{1-\rho}{B}\sigma_T^2 .$$
Increasing $B$ kills only the second term, so the ensemble variance cannot go below $\rho\sigma_T^2$.

>[!Attention]
>Bagging reduces variance, not bias.

**Out-of-bag (OOB) validation**
An observation is missed by a given bootstrap sample with probability $(1-1/n)^n\approx e^{-1}\approx0.368$, so each tree sees only about 63% of the distinct observations. 

Predicting each observation using only the trees that did not see it gives an internal error estimate without a separate test set (OOB classification error, or OOB relative error for regression).

**Variable importance** is computed from the decrease in error or impurity produced by the splits on each variable.

### Random forests
Since the variance is limited by $\rho$, and $\rho$ is large when a few strong predictors are chosen at the top of almost every tree, a random forest **decorrelates the trees*:
1. Draw a bootstrap sample
2. Grow a deep tree, but at each split consider only a random subset of `mtry` of the $p$ predictors and choose the best split among them
3. Aggregate exactly as in bagging

Restricting the candidates makes trees more different (smaller $\rho$) at the cost of slightly more biased individual trees.

Bagging is the special case `mtry`$=p$.
>Typical defaults are $\sqrt p$ for classification and $p/3$ for regression.
>Other tuning parameters are `ntree` ($B$) and `nodesize`.

**Useful tools**:
- _OOB error_: as above
- _Permutation importance_: the increase in OOB error after randomly permuting one predictor, correlated predictors share importance
- _Impurity importance_: sum of loss decreases over splits
- _Partial dependence_: averaging the fitted prediction over the other predictors to show the marginal effect of one variable

### Boosting (brief introduction)
Boosting builds the model **sequentially** instead of averaging independent trees:

$$\hat f_M(x)=\bar y+\nu\sum_{m=1}^M\hat h_m(x),$$
![[Boosting.png]]


Start from the mean $\bar y$.

Each $\hat h_m$ is a _small_ tree fitted to the current residuals (for squared error, in general, to the negative gradient of the loss function), and it is added with a small weight $\nu$.
>Here $0<\nu\le1$ is the **learning rate** (shrinkage).

The tuning parameters are the number of trees $M$, $\nu$ (a small $\nu$ needs a larger $M$), tree depth, and the subsampling fraction (stochastic gradient boosting).
>$M$ must be chosen on validation data, because the training loss always decreases.

 - **Random forests**: mainly _reduce variance_ by averaging decorrelated deep trees and are fairly robust to tuning
 - **Boosting** _reduces bias_ with shallow trees fitted sequentially and is more sensitive to $(M,\nu)$
