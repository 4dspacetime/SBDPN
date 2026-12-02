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

2. $\text{Assume } P(k)$

3. $\text{Prove } P(k) \implies P(k + 1)$

#### 1.2.2 2nd MI

1. $\text{Same as 1.2.1.1}$

2. $\text{Same as 1.2.1.2}$

3. $\text{Prove } P(1), P(2), P(3), \dots , P(k - 1), P(k) \implies P(k+1)$

#### 1.2.3 Reverse MI

1. $\text{Prove } \forall \ k \in S \sub \mathbb N \ \land \ |S| = \aleph_0, \ P(k) \text{ (limitless) or } P(n_{max}) \text{ (limited)}$
2. $\text{Prove } P(k) \implies P(k - 1)$

##### 1.2.3.a Cauchy Induction

1. $\text{Prove } P(2^k)$

2. $\text{Same as 1.2.3.2}$

### 1.3 Spiral Induction

1. $\text{Prove } P(n_{min})$

2. $\text{Prove } P(k) \implies Q(k)$

3. $\text{Prove } Q(k) \implies P(k + 1)$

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
\text{Assume } \mathbf A_{2^k} & \ge \mathbf G_{2^k}, \\
\frac{\sum_{i = 1}^{2^k} a_i} n & \ge \sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} \\
\sum_{i = 1}^{2^{k + 1}} a_i = \sum_{i = 1}^{2^k} a_i + \sum_{i = 2^k + 1}^{2^{k + 1}} a_i & \ge 2^k \sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} + 2^k \sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \\
& = 2^k \left (\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} + \sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \right ) \\
& = 2^{k + 1} \left (\frac{\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i}} 2 + \frac{\sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i}} 2 \right ) \\
& \ge 2^{k + 1} \sqrt{\left (\sqrt[2^k]{\prod_{i = 1}^{2^k} a_i} \right ) \left (\sqrt[2^k]{\prod_{i = 2^k + 1}^{2^{k + 1}} a_i} \right )} \\
& = 2^{k + 1} \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\iff \sum_{i = 1}^{2^{k + 1}} a_i & \ge 2^{k + 1} \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\frac{\sum_{i = 1}^{2^{k + 1}} a_i}{2^{k + 1}} & \ge \sqrt[2^{k + 1}]{\prod_{i = 1}^{2^{k + 1}} a_i} \\
\text{i.e., } \mathbf A_{2^{k + 1}} & \ge \mathbf G_{2^{k + 1}} \text{ (excl. equality condition),} \\
\iff \mathbf A_{2^n} & \ge \mathbf G_{2^n}. \ \Box
\end{align*}
$$

<div style=page-break-after:always></div>

2. $\text{Prove } \mathbf A_k \ge \mathbf G_k \implies \mathbf A_{k - 1} \ge \mathbf G_{k - 1}$

$$
\begin{align*}
\text{Assume } \mathbf A_k & \ge \mathbf G_k, \\
\frac{\sum_{i = 1}^k a_i} k & \ge \sqrt[k]{\prod_{i = 1}^k a_i} \\
\implies \frac{\sum_{i = 1}^{k - 1} a_i + \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} k & \ge \sqrt[k]{\left (\prod_{i = 1}^{k - 1} a_i \right ) \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} \\
& =  \sqrt[k]{\left (\prod_{i = 1}^{k - 1} a_i \right )^{\frac k{k - 1}}} \\
& = \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i} \\
\iff \frac{\sum_{i = 1}^{k - 1} a_i} k & \ge \frac{(k - 1)\sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i}} k \\
\frac{\sum_{i = 1}^{k - 1} a_i}{k - 1} & \ge \sqrt[k - 1]{\prod_{i = 1}^{k - 1} a_i} \\
\text{i.e., } \mathbf A_{k - 1} & \ge \mathbf G_{k - 1} \text{ (excl. equality condition),} \\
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
\text{Let } f(x) & = \sum (a_i x \pm b_i)^2 = \left (\sum a_i^2 \right ) x^2 \pm 2 \left (\sum a_i b_i \right ) x + \sum b_i^2 = 0, \\
\Delta & = 4 \left (\sum a_i b_i \right )^2 - 4 \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \\
& = 4 \left [\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 \right ] \\
\because f(x) & \ge 0, \ \therefore \Delta = 4 \left [\left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) - \left (\sum a_i b_i \right )^2 \right ] \le 0, \\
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
\text{Apparently, } a^2 b^2 \ge (a b)^2. \\
\text{Assume } \left (\sum_{i = 1}^k a_i^2 \right ) \left (\sum_{i = 1}^k b_i^2 \right ) \ge \left (\sum_{i = 1}^k a_i b_i \right )^2, \\
\text{Let } A = \sum_{i = 1}^k a_i^2, B = \sum_{i = 1}^k b_i^2, S = \sum_{i = 1}^k a_i b_i, \ x = a_{k + 1}, y = b_{k + 1}, \ A B \ge S^2 \\
\left (\sum_{i = 1}^{k + 1} a_i^2 \right ) \left (\sum_{i = 1}^{k + 1} b_i^2 \right ) = (A + x^2) (B + y^2) \ge (\sqrt{A B} + x y) \ge (S + x y)^2 = \left (\sum_{i = 1}^{k + 1} a_i b_i \right )^2 \\
\iff \left (\sum_{i = 1}^{k + 1} a_i^2 \right ) \left (\sum_{i = 1}^{k + 1} b_i^2 \right ) \ge \left (\sum_{i = 1}^{k + 1} a_i b_i \right )^2 \\
\iff \left (\sum a_i^2 \right ) \left (\sum b_i^2 \right ) \ge \left (\sum a_i b_i \right )^2 \text{(excl. equality condition). } \Box
$$

#### 2.2.5 Vector

$\iff \text{Proof } \forall \ \mathbf a = (a_1, a_2, a_3, \dots , a_{n - 1}, a_n), \mathbf b = (b_1, b_2, b_3, \dots , b_{n - 1}, b_n) \in \mathbb R^n,\ \| \mathbf a \| \| \mathbf b \| \ge | \mathbf a \cdot \mathbf b|, \text{ iff } \mathbf a \parallel \mathbf b \text{ takes equality.}$

$$
\begin{align*}
1' \quad \mathbf a = \mathbf 0 & \quad \checkmark \\
2' \quad \mathbf a \neq \mathbf 0 & \\
& \text{Let } \mathbf p = \text{proj}_{\mathbf a} \mathbf b = \frac{\mathbf a \cdot \mathbf b}{\| \mathbf a \|^2} \mathbf a, \\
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
\frac{\left (\sum a_i^2 \right )} n & \ge \left (\frac{\sum a_i} n \right )^2 \\
\sqrt{\frac{\sum a_i^2} n} & \ge \frac{\sum a_i} n \\
\text{i.e., } \mathbf Q & \ge \mathbf A \\
\text{iff } \forall \ i, j, \ a_i & = a_j \text{ takes equality. } \Box
\end{align*}
$$

## 3. Carlson Inequality

### 3.1 General Form

$\forall \ a_{ij} \in \mathbb R_+ \cup \{ \, 0 \, \},$

$$
\boxed{\prod_{i = 1}^m \left (\sum_{j = 1}^n a_{i j} \right ) \ge \left (\sum_{j = 1}^n \sqrt[m]{\prod_{i = 1}^m a_{i j}} \right )^m}
$$

$\text{iff } \forall \ i,j, \ \exist \ u_i, v_j, \ a_{ij} = u_i v_j \text{ takes equality.}$

### 3.2 Proof
