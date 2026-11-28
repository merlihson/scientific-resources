Review 719: Another strong result after matrix mult: the log in FFT
Mike's daily paper review: 25.11.26, review 719
The logarithmic exponent of finite Fourier transforms

After matrix multiplication nothing has calmed down, and there is another pretty strong result that came out yesterday.

The FFT takes N log N operations, and almost all signal processing, compression, communication, and multiplication of polynomials and large numbers is built on it, but nobody knew whether that log N is necessary. Maybe it can be done with a power of one third, maybe even 2/13.

The Fourier transform works not only with ordinary numbers, but also with other number systems, like arithmetic modulo p. For it to work you need two things: that you can divide by N, and that there are "waves", meaning numbers that give 1 when raised to the power N. The paper says that in every number system where Fourier works at all, the price is N·√log N.

They built an algorithm that computes Fourier at a cost of about N·√log N, instead of the N·log N of the regular FFT. In October they managed to save only a tiny crumb, and now they save half of the log.

In addition they prove that no algorithm can compute Fourier in fewer than N·√log N operations, even if it is allowed almost any possible trick, and even to make small errors..

This is the substantive part, because until now super-linear lower bounds for the FFT required restrictive assumptions, such as bounded coefficients (Morgenstern) or local unitary transformations (Ailon), and a super-linear bound in the general linear model for an explicit problem was one of the hardest open problems in the field.

Caveats: this is a preprint with no peer review and no Lean proof. In addition, the algorithm is likely efficient only at enormous sizes, so it matters for theory and is not expected to replace FFT libraries in practice.

https://github.com/openai/math/blob/main/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026/paper.pdf
