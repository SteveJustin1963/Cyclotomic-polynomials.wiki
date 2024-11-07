For \( n > 2 \) equally spaced points on a unit circle, labeled as \( P_1, P_2, \dots, P_n \), we can solve the problem as follows:

### Product of the Lengths of All Lines

To find the product of the lengths of all lines between each pair of points:

1. **Equally spaced points on a unit circle** have the coordinates \( P_k = \left( \cos \frac{2 \pi k}{n}, \sin \frac{2 \pi k}{n} \right) \) for \( k = 1, 2, \dots, n \).
  
2. **Distance between two points \( P_i \) and \( P_j \)** is:
   \[
   d(P_i, P_j) = 2 \sin \frac{\pi |i - j|}{n}.
   \]

3. **Product of all distances**: It turns out that the product of the distances between each pair of points on a unit circle for \( n \) equally spaced points is given by:
   \[
   \prod_{1 \leq i < j \leq n} d(P_i, P_j) = n.
   \]
   This result is derived from properties of complex roots of unity and can be found using more advanced techniques in algebra.

Therefore, the product of the lengths of all the lines is \( \boxed{n} \).

### Sum of the Lengths of All Lines

For the sum of the lengths of all lines between each distinct pair of points:

1. We sum the distances \( d(P_i, P_j) = 2 \sin \frac{\pi |i - j|}{n} \) for all \( 1 \leq i < j \leq n \).

2. Calculating this exactly involves summing the sine values, which doesn’t simplify nicely in general. However, it can be shown that, asymptotically as \( n \to \infty \), this sum grows like \( \frac{2 n^2}{\pi} \log n \). For finite \( n \), the exact sum can be computed numerically but has no closed form in simple terms.

So, while an exact formula for finite \( n \) is complex, the **sum of the lengths of all the lines grows approximately as \( \frac{2 n^2}{\pi} \log n \) for large \( n \)**.



### Why the Product of Distances Equals \( n^{n/2} \)

To understand why the product of the distances between \( n \) equally spaced points on a unit circle is \( n^{n/2} \), we can take a deeper look at the connection to **roots of unity** and the **discriminant of cyclotomic polynomials**.

1. **Setup with Roots of Unity**:
   The \( n \) points are equally spaced on the unit circle, so we can represent them as the complex \( n \)-th roots of unity:
   \[
   \omega_k = e^{2 \pi i k / n} \quad \text{for } k = 0, 1, 2, \dots, n-1.
   \]
   Here, \( \omega = e^{2 \pi i / n} \) is a primitive \( n \)-th root of unity, meaning \( \omega^n = 1 \) and \( \omega^k \neq 1 \) for \( 0 < k < n \).

2. **Distance Between Points**:
   The distance between any two points \( \omega_i \) and \( \omega_j \) (for \( i \neq j \)) on the unit circle is:
   \[
   d(\omega_i, \omega_j) = | \omega_i - \omega_j | = 2 \sin \left( \frac{\pi |i - j|}{n} \right).
   \]
   We are interested in the product of all these distances.

3. **Connection to the Discriminant**:
   The product of distances between all pairs of \( n \)-th roots of unity is actually related to the **discriminant** of the polynomial \( x^n - 1 \), which has roots at the points \( \omega_k \). It’s a known result in algebraic number theory that the discriminant of the \( n \)-th cyclotomic polynomial \( \Phi_n(x) \), whose roots are the primitive \( n \)-th roots of unity, is \( \pm n^{\phi(n)} \) where \( \phi(n) \) is Euler’s totient function.

   However, since we are considering all \( n \)-th roots (not just the primitive ones), the discriminant of \( x^n - 1 \) itself turns out to be \( n^{n-1} \). When normalized for the circle, the product of all distances between distinct pairs simplifies to:
   \[
   \prod_{1 \leq i < j \leq n} d(\omega_i, \omega_j) = n^{n/2}.
   \]

4. **Dimension Consistency**:
   Notice that \( \binom{n}{2} = \frac{n(n-1)}{2} \) pairs of distances are being multiplied, which means the exponent \( \frac{n}{2} \) is consistent with the number of pairs.



## Ref 
- https://en.wikipedia.org/wiki/Cyclotomic_polynomial)

