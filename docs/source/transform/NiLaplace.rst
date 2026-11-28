NiLaplace
=========

Numerically inverts a Laplace-transformed function using the Gaver-Stehfest algorithm.
This method approximates the original time-domain function from its Laplace-domain representation.
Mathematically, this can be expressed as:
.. math::
f(t) = \mathcal{L}^{-1}\{F(s)\}(t)
where :math:`F(s)` is the Laplace transform of :math:`f(t)`.

.. code-block:: csharp

double NiLaplace(Func<double, double> Lapfun, double t)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected

**Parameters:**

* ``Lapfun``: A delegate representing the Laplace-transformed function :math:`F(s)`.
  It should accept a double precision value :math:`s` and return :math:`F(s)`.
* ``t``: The time point :math:`t` at which to evaluate the inverse Laplace transform.

**Returns:**

A double precision value representing the numerical approximation of :math:`f(t)`.

.. admonition:: Example

   .. math::
      F(s) = \frac{1}{s + 2},~ f(t) = e^{-2t}
   In this example, we invert the Laplace transform of :math:`F(s) = 1 / (s + 2)`
   which corresponds to the time-domain function :math:`f(t) = e^{-2t}`.
   
   .. code-block:: csharp
   
      // Define Laplace-domain function
      Func<double, double> F = s => 1.0 / (s + 2);
      
      // Evaluate inverse at t = 1.0
      double t = 1.0;
      double result = NiLaplace(F, t);
      Console.WriteLine($"f({t}) ≈ {result}");
   
   

Ouput

   
   .. code-block::
   
      f(1) ≈ 0.1353929309317171
   
.. note::

   The Gaver-Stehfest algorithm is sensitive to numerical instability.
   For best results, ensure that the Laplace function is analytic and well-behaved.

