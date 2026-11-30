# Inequality

## 1. Mean Inequality Chain

### 1.1 General Form

$\forall \ a_i \in \mathbb R_+,$

$$
\boxed{\sqrt{\frac{\sum a_i^2} n} \geq \frac{\sum a_i} n \geq \sqrt[n]{\prod a_i} \geq \frac n {\sum \frac 1{a_i}}}
$$

$\text{i.e., Quadratic Mean } ( \mathbf Q) \geq \text{Arithmetic Mean } ( \mathbf A) \geq \text{Geometric Mean } ( \mathbf G) \geq \text{Harmonic Mean } ( \mathbf H),$
$\text{iff } \forall \ i, j, \ a_i = a_j \text{ takes equality}.$

### 1.2 Mathematical Induction (MI)

$\text{Prove } \forall \ n \in \mathbb N, \ P(n)$

#### 1.2.1 1st MI

1. $\text{Prove } P(1)$

2. $\text{Assume } P(k) \ (k \in \mathbb N_+)$

3. $\text{Prove } P(k) \implies P(k + 1)$

#### 1.2.2 2nd MI

1. $\text{Same as 1.2.1.1}$

2. $\text{Same as 1.2.1.2}$

3. $\text{Prove } P(1), P(2), P(3), \dots , P(k - 1), P(k) \implies P(k+1)$

#### 1.2.3 Reverse MI

1. $\text{Prove } \forall \ n \in S \subset \mathbb N \ \land \ \lvert S \rvert = \aleph_0, \ P(n) \text{ (limitless) or } P(n_{max}) \text{ (limited)}$
2. $\text{Prove } P(k) \implies P(k - 1)$

##### 1.2.3.a Cauchy Induction

1. $\text{Prove } P(2^n)$

2. $\text{Same as 1.2.3.2}$

### 1.3 Spiral Induction

1. $\text{Prove } P(1)$

2. $\text{Prove } P(k) \implies Q(k)$

3. $\text{Prove } Q(k) \implies P(k + 1)$

### 1.4 Proof of AM-GM Inequality

#### 1.4.1 Approach & Homogeneity

$$
\begin{align*}
\text{Apparently,} \\
x - 1 & \geq \ln x \\
\sum (a_i - 1) & \geq \sum \ln a_i \\
\sum a_i - n & \geq \ln \prod a_i \\
\text{Assume } \prod a_i & = 1, \\
\sum a_i - n \prod a_i & \geq \ln 1 \\
\sum a_i & \geq n \prod a_i \\
\frac{\sum a_i} n & \geq \prod a_i \\
\text{i.e., } \mathbf A & \geq \mathbf G, \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \square
\end{align*}
$$

#### 1.4.2 MI

1. $\text{Prove } \mathbf A_{2^n} \geq \mathbf G_{2^n}$

$$
\begin{align*}
\text{Apparently, } \mathbf A_2 & \geq \mathbf G_2. \\
\text{Assume } \mathbf A_{2^k} & \geq \mathbf G_{2^k}, \\
\frac{\sum_{i = 1}^{2^k} a_i} n & \geq \sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} \\
\sum_{i = 1}^{2^{k + 1}} a_i = \sum_{i = 1}^{2^k} a_i + \sum_{i = 2^k + 1}^{2^{k + 1}} a_i & \geq 2^k \sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} + 2^k \sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \\
& = 2^k \left (\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} + \sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \right ) \\
& = 2^{k + 1} \left (\frac{\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i}} 2 + \frac{\sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i}} 2 \right ) \\
& \geq 2^{k + 1} \sqrt{\left (\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} \right ) \left (\sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \right )} \\
& = 2^{k + 1} \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\iff \sum_{i = 1}^{2^{k + 1}} a_i & \geq 2^{k + 1} \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\frac{\sum_{i = 1}^{2^{k + 1}} a_i}{2^{k + 1}} & \geq \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\text{i.e., } \mathbf A_{2^{k + 1}} & \geq \mathbf G_{2^{k + 1}} \text{ (excl. equality condition),} \\
\iff \mathbf A_{2^n} & \geq \mathbf G_{2^n}. \ \square
\end{align*}
$$

2. $\text{Prove } \mathbf A_k \geq \mathbf G_k \implies \mathbf A_{(k - 1)} \geq \mathbf G_{(k - 1)}$

$$
\begin{align*}
\text{Assume } \mathbf A_k & \geq \mathbf G_k, \\
\frac{\sum_{i = 1}^k a_i} k & \geq \sqrt[k]{\prod_{i = 1}^k a_i} \\
\implies \frac{\sum_{i = 1}^{k - 1} a_i + \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} k & \geq \sqrt[k]{\left (\prod_{i = 1}^{k - 1} a_i \right ) \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} \\
& =  \sqrt[k]{\left (\prod_{i = 1}^{k - 1} a_i \right )^{\frac k{k - 1}}} \\
& = \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i} \\
\iff \frac{\sum_{i = 1}^k a_i} k & \geq \frac{(k - 1)\sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} k \\
\frac{\sum_{i = 1}^k a_i}{k - 1} & \geq \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i} \\
\text{i.e., } \mathbf A_{k - 1} & \geq \mathbf G_{k - 1} \text{ (excl. equality condition),} \\
\iff \mathbf A & \geq \mathbf G. \ \square
\end{align*}
$$

### 1.5 Proof of GM-HM Inequality

$$
\begin{align*}
\mathbf A & \geq \mathbf G \\
\implies \frac{\sum \frac 1{a_i}} n & \geq \frac 1{\sqrt[n]{\prod a_i}} \\
\iff \sqrt[n]{\prod a_i} & \geq \frac n{\sum \frac 1{a_i}} \\
\text{i.e., } \mathbf G & \geq \mathbf H, \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \square
\end{align*}
$$

### <a href=#href23>1.6 (2.3) Proof of QM-AM Inequality</a>

## 2. Cauchy(-Schwarz) Inequality

### 2.1 General Form

$\forall \ a_i, b_i \in \mathbb R,$

$$
\boxed{\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \geq \left (\sum a_i b_i \right )^2}
$$

$\implies \forall \ a_i, b_i \in \mathbb R_+ \cup \{ \, 0 \, \},$

$$
\boxed{\left (\sum a_i \right ) \left (\sum b_i \right ) \geq \left (\sum \sqrt{a_i b_i} \right )^2}
$$

$\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality.}$

### 2.2 Proof

#### 2.2.1 Lagrange Equality

$$
\boxed{\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 = \sum_{1 \leq i < j \leq n} (a_i b_j - a_j b_i)^2 = \frac 1 2 \sum_{i = 1}^n \sum_{j = 1, j \neq i}^n (a_i b_j - a_j b_i)^2 \geq 0} \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \geq \left (\sum a_i b_i \right )^2 \\
\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \square
$$

#### 2.2.2 Quadratic Function

$$
\begin{align*}
\text{Let } f(x) & = \left [\sum (a_i x \pm b_i) \right ]^2 = \left (\sum a_i^2 \right ) x^2 \pm 2 \left (\sum a_i b_i \right ) x + \left (\sum b_i^2 \right ) = 0, \\
\Delta & = 4 \left (\sum a_i b_i \right )^2 - 4 \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \\
& = 4 \left [\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 \right ] \\
\because f(x) & \geq 0, \ \therefore \Delta = 4 \left [\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 \right ] \leq 0, \\
& \iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \geq \left (\sum a_i b_i \right )^2 \\
& \text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \square
\end{align*}
$$

#### 2.2.3 Homogeneity

$$
\text{Assume } \sum a_i^2 = \sum b_i^2 = 1, \\
\left (\sum a_i b_i \right )^2 \leq \left (\sum \frac{a_i^2 + b_i^2} 2 \right )^2 = 1 = \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \geq \left (\sum a_i b_i \right )^2 \\
\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \square
$$

### <span id=href23>2.3 (1.6) Proof of QM-AM Inequality</span>

$$
\begin{align*}
\text{Cauchy's Inequality} \\
\implies n \left (\sum a_i^2 \right ) & \geq \left (\sum a_i \right )^2 \\
\frac{\left (\sum a_i^2 \right )} n & \geq \left (\frac{\sum a_i} n \right )^2 \\
\sqrt{\frac{\sum a_i^2} n} & \geq \frac{\sum a_i} n \\
\text{i.e., } \mathbf Q & \geq \mathbf A \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \square
\end{align*}
$$
