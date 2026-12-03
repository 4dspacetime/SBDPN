# Inequality

## 1. Mean Inequality Chain

### 1.1 General Form

$\forall \ a_i \in \mathbb R_+,$

$$
\boxed{\sqrt{\frac{\sum a_i^2} n} \ge \frac{\sum a_i} n \ge \sqrt[n]{\prod a_i} \ge \frac n {\sum \frac 1{a_i}}}
$$

$\text{i.e., Quadratic Mean } ( \mathbf Q) \ge \text{Arithmetic Mean } ( \mathbf A) \ge \text{Geometric Mean } ( \mathbf G) \ge \text{Harmonic Mean } ( \mathbf H),$
$\text{iff } \forall \ i, j, \ a_i = a_j \text{ takes equality}.$

### 1.2 Mathematical Induction (MI)

$\text{Prove } P(n)$

#### 1.2.1 1st MI

1. $\text{Prove } P(n_{min})$

2. $\text{Assume } P(i) \ (i \ge n_{min})$

3. $\text{Prove } P(i) \implies P(i + 1)$

#### 1.2.2 2nd MI

1. $\text{Same as 1.2.1.1}$

2. $\text{Same as 1.2.1.2}$

3. $\text{Prove } P(n_{min}), P(n_{min} + 1), \dots , P(i - 1), P(i) \implies P(i + 1)$

#### 1.2.3 Reverse MI

1. $\text{Prove } \forall \ a \in A \subset \mathbb N \ \land \ |A| = \aleph_0, \ P(a) \text{ (limitless) or } P(n_{max}) \text{ (limited)}$

2. $\text{Prove } P(i) \implies P(i - 1)$

##### 1.2.3.a Cauchy Induction

1. $\text{Prove } P(2^i)$

2. $\text{Same as 1.2.3.2}$

### 1.3 Spiral Induction

1. $\text{Prove } P(n_{min})$

2. $\text{Prove } P(i) \implies Q(i)$

3. $\text{Prove } Q(i) \implies P(i + 1)$

### 1.4 Proof of AM-GM Inequality

#### 1.4.1 Approach & Homogeneity

$$
\begin{align*}
\text{Apparently,} \\
x - 1 & \ge \ln x \\
\sum (a_i - 1) & \ge \sum \ln a_i \\
\sum a_i - n & \ge \ln \prod a_i \\
\text{Assume } \prod a_i & = 1, \\
\sum a_i - n \prod a_i & \ge \ln 1 \\
\sum a_i & \ge n \prod a_i \\
\frac{\sum a_i} n & \ge \sqrt[n]{\prod a_i} \\
\text{i.e., } \mathbf A & \ge \mathbf G, \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \Box
\end{align*}
$$

#### 1.4.2 MI

1. $\text{Prove } \mathbf A_{2^n} \ge \mathbf G_{2^n}$

$$
\begin{align*}
\text{Apparently, } \mathbf A_2 & \ge \mathbf G_2. \\
\text{Assume } \mathbf A_{2^i} & \ge \mathbf G_{2^i}, \\
\frac{\sum_{j = 1}^{2^i} a_j}{2^i} & \ge \sqrt[2^i]{\prod_{j = 1}^{2^i} a_j} \\
\sum_{j = 1}^{2^{i + 1}} a_j = \sum_{j = 1}^{2^i} a_j + \sum_{j = 2^i + 1}^{2^{i + 1}} a_j & \ge 2^i \sqrt[2^i]{\prod_{j = 1}^{2^i} a_j} + 2^i \sqrt[2^i]{\prod_{j = 2^i + 1}^{2^{i + 1}} a_j} \\
& = 2^i \left (\sqrt[2^i]{\prod_{j = 1}^{2^i} a_j} + \sqrt[2^i]{\prod_{j = 2^i + 1}^{2^{i + 1}} a_j} \right ) \\
& = 2^{i + 1} \left (\frac{\sqrt[2^i]{\prod_{j = 1}^{2^i} a_j}} 2 + \frac{\sqrt[2^i]{\prod_{j = 2^i + 1}^{2^{i + 1}} a_j}} 2 \right ) \\
& \ge 2^{i + 1} \sqrt{\left (\sqrt[2^i]{\prod_{j = 1}^{2^i} a_j} \right ) \left (\sqrt[2^i]{\prod_{j = 2^i + 1}^{2^{i + 1}} a_j} \right )} \\
& = 2^{i + 1} \sqrt[2^{i + 1}]{\prod_{j = 1}^{2^{i + 1}} a_j} \\
\iff \sum_{j = 1}^{2^{i + 1}} a_j & \ge 2^{i + 1} \sqrt[2^{i + 1}]{\prod_{j = 1}^{2^{i + 1}} a_j} \\
\frac{\sum_{j = 1}^{2^{i + 1}} a_j}{2^{i + 1}} & \ge \sqrt[2^{i + 1}]{\prod_{j = 1}^{2^{i + 1}} a_j} \\
\text{i.e., } \mathbf A_{2^{i + 1}} & \ge \mathbf G_{2^{i + 1}} \text{ (excl. equality condition),} \\
\iff \mathbf A_{2^n} & \ge \mathbf G_{2^n}. \ \Box
\end{align*}
$$

<div style=page-break-after:always></div>

2. $\text{Prove } \mathbf A_i \ge \mathbf G_i \implies \mathbf A_{i - 1} \ge \mathbf G_{i - 1}$

$$
\begin{align*}
\text{Assume } \mathbf A_i & \ge \mathbf G_i, \\
\frac{\sum_{j = 1}^i a_j} i & \ge \sqrt[i]{\prod_{j = 1}^i a_j} \\
\implies \frac{\sum_{j = 1}^{i - 1} a_j + \sqrt[i - 1]{\prod_{j = 1}^{i - 1} a_j}} i & \ge \sqrt[i]{\left (\prod_{j = 1}^{i - 1} a_j \right ) \sqrt[i - 1]{\prod_{j = 1}^{i - 1} a_j}} \\
& =  \sqrt[i]{\left (\prod_{j = 1}^{i - 1} a_j \right )^{\frac i{i - 1}}} \\
& = \sqrt[i - 1]{\prod_{j = 1}^{i - 1} a_j} \\
\iff \frac{\sum_{j = 1}^{i - 1} a_j} i & \ge \frac{(i - 1)\sqrt[i - 1]{\prod_{j = 1}^{i - 1} a_j}} i \\
\frac{\sum_{j = 1}^{i - 1} a_j}{i - 1} & \ge \sqrt[i - 1]{\prod_{j = 1}^{i - 1} a_j} \\
\text{i.e., } \mathbf A_{i - 1} & \ge \mathbf G_{i - 1} \text{ (excl. equality condition),} \\
\iff \mathbf A & \ge \mathbf G. \ \Box
\end{align*}
$$

### 1.5 Proof of GM-HM Inequality

$$
\begin{align*}
\mathbf A & \ge \mathbf G \\
\implies \frac{\sum \frac 1{a_i}} n & \ge \frac 1{\sqrt[n]{\prod a_i}} \\
\iff \sqrt[n]{\prod a_i} & \ge \frac n{\sum \frac 1{a_i}} \\
\text{i.e., } \mathbf G & \ge \mathbf H, \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \Box
\end{align*}
$$

### <a href=#href23>1.6 (2.3) Proof of QM-AM Inequality</a>

## 2. Cauchy(-Schwarz) Inequality

### 2.1 General Form

$\forall \ a_i, b_i \in \mathbb R,$

$$
\boxed{\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2}
$$

$\implies \forall \ a_i, b_i \in \mathbb R_+ \cup \{ \, 0 \, \},$

$$
\boxed{\left (\sum a_i \right ) \left (\sum b_i \right ) \ge \left (\sum \sqrt{a_i b_i} \right )^2}
$$

$\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality.}$

<div style=page-break-after:always></div>

### 2.2 Proof

#### 2.2.1 Lagrange Equality

$$
\boxed{\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 = \sum_{1 \le i < j \le n} (a_i b_j - a_j b_i)^2 = \frac 1 2 \sum_{i = 1}^n \sum_{j = 1, j \neq i}^n (a_i b_j - a_j b_i)^2 \ge 0} \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2 \\
\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \Box
$$

#### 2.2.2 Quadratic Function

$$
\begin{align*}
f(x) & := \sum (a_i x \pm b_i)^2 = \left (\sum a_i^2 \right ) x^2 \pm 2 \left (\sum a_i b_i \right ) x + \sum b_i^2, \\
\Delta & = 4 \left (\sum a_i b_i \right )^2 - 4 \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \\
& = 4 \left [\left (\sum a_i b_i \right )^2 - \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \right ] \\
\because f(x) & \ge 0, \ \therefore \Delta \le 0, \\
& \iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2 \\
& \text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \Box
\end{align*}
$$

#### 2.2.3 Homogeneity

$$
\text{Assume } \sum a_i^2 = \sum b_i^2 = 1, \\
\left (\sum a_i b_i \right )^2 \le \left (\sum \frac{a_i^2 + b_i^2} 2 \right )^2 = 1 = \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2 \\
\text{iff } \forall \ i, j, \ a_i b_j = a_j b_i \text{ takes equality. } \Box
$$

#### 2.2.4 MI

$$
\text{Apparently, } (a^2 + b^2) (c^2 + d^2) \ge (a c + b d)^2. \\
\text{Assume } \left (\sum_{j = 1}^i a_j^2 \right ) \left (\sum_{j = 1}^i b_j^2 \right ) \ge \left (\sum_{j = 1}^i a_j b_j \right )^2, \\
A := \sum_{j = 1}^i a_j^2, B := \sum_{j = 1}^i b_j^2, C := \sum_{j = 1}^i a_j b_j, \ x := a_{i + 1}, y := b_{i + 1}, \ A B \ge C^2 \\
\left (\sum_{j = 1}^{i + 1} a_j^2 \right ) \left (\sum_{j = 1}^{i + 1} b_j^2 \right ) = (A + x^2) (B + y^2) \ge (\sqrt{A B} + |x y|)^2 \ge (C + x y)^2 = \left (\sum_{j = 1}^{i + 1} a_j b_j \right )^2 \\
\iff \left (\sum_{j = 1}^{i + 1} a_j^2 \right ) \left (\sum_{j = 1}^{i + 1} b_j^2 \right ) \ge \left (\sum_{j = 1}^{i + 1} a_j b_j \right )^2 \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2 \text{(excl. equality condition). } \Box
$$

<div style=page-break-after:always></div>

#### 2.2.5 Vector

$\iff \text{Proof } \forall \ \mathbf a = (a_1, a_2, a_3, \dots , a_{n - 1}, a_n), \mathbf b = (b_1, b_2, b_3, \dots , b_{n - 1}, b_n) \in \mathbb R^n,\ \| \mathbf a \| \| \mathbf b \| \ge | \mathbf a \cdot \mathbf b|, \text{ iff } \mathbf a \parallel \mathbf b \text{ takes equality.}$

$$
\begin{align*}
1' \quad \mathbf a = \mathbf 0 & \quad \checkmark \\
2' \quad \mathbf a \neq \mathbf 0 & \\
& \mathbf p := \text{proj}_{\mathbf a} \mathbf b = \frac{\mathbf a \cdot \mathbf b}{\| \mathbf a \|^2} \mathbf a, \\
& \| \mathbf b \|^2 = \| \mathbf p \|^2 + \| \mathbf b - \mathbf p \|^2 \ge \| \mathbf p \|^2 = \frac{(\mathbf a \cdot \mathbf b)^2}{\| \mathbf a \|^2} \\
& \implies \| \mathbf a \| \| \mathbf b \| \ge | \mathbf a \cdot \mathbf b| \\
& \text{ iff } \mathbf a \parallel \mathbf b \text{ takes equality. } \Box
\end{align*}
$$

### <span id=href23>2.3 (1.6) Proof of QM-AM Inequality</span>

$$
\begin{align*}
\text{Cauchy Inequality} \\
\implies n \left (\sum a_i^2 \right ) & \ge \left (\sum a_i \right )^2 \\
\frac{\sum a_i^2} n & \ge \left (\frac{\sum a_i} n \right )^2 \\
\sqrt{\frac{\sum a_i^2} n} & \ge \frac{\sum a_i} n \\
\text{i.e., } \mathbf Q & \ge \mathbf A, \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \Box
\end{align*}
$$
<!--
## 3. Carlson Inequality

### 3.1 General Form

$\forall \ a_{ij} \in \mathbb R_+ \cup \{ \, 0 \, \},$

$$
\boxed{\prod_{i = 1}^m \left (\sum_{j = 1}^n a_{i j} \right ) \ge \left (\sum_{j = 1}^n \sqrt[m]{\prod_{i = 1}^m a_{i j}} \right )^m}
$$

$\text{iff } \forall \ i,j, \ \exists \ u_i, v_j \in \mathbb R_+ \cup \{ \, 0 \, \}, \ a_{ij} = u_i v_j \text{ takes equality.}$

### 3.2 Proof
-->
