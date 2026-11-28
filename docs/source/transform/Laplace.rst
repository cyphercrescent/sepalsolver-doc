Laplace
=======

Computes the Laplace transform of a given function f(t) at a specified complex frequency parameter s.
The Laplace transform is defined as :math:`\mathcal{L}\{f(t)\}(s) = \int_0^{\infty} f(t)e^{-st} dt`, which converts a time-domain function into the s-domain.
This implementation uses numerical integration techniques with adaptive error control to approximate the improper integral.
The transform is particularly useful for solving differential equations, analyzing linear time-invariant systems, and signal processing applications.

.. code-block:: csharp

   double Laplace(Func< double, double > f, double s, double eps = 1e-6)
   Complex Laplace(Func< double, Complex > f, Complex s, double eps = 1e-6)
   Matrix Laplace(Func< double, Matrix > f, double s, double eps = 1e-6)
   ColVec Laplace(Func< double, ColVec > f, double s, double eps = 1e-6)
   RowVec Laplace(Func< double, RowVec > f, double s, double eps = 1e-6)

**Parameters:**

* ``f``: The input function f(t) to be transformed, defined as a delegate that takes a double parameter (time t) and returns a double value.
  The function should be defined for t ≥ 0 and must have exponential order for the transform to converge.
  Functions with polynomial growth or exponential decay are typically suitable for Laplace transformation.
* ``s``: The complex frequency parameter at which to evaluate the Laplace transform. Must be a real number with Re(s) sufficiently large for convergence.
  For most functions, s should be positive and greater than the abscissa of convergence to ensure the integral converges.
  Larger values of s generally improve numerical stability but may reduce accuracy for rapidly oscillating functions.
* ``eps``: The numerical tolerance for the integration algorithm, controlling the accuracy of the approximation. Default value is 1e-6.
  Smaller values provide higher accuracy but require more computational time. Must be a positive real number.
  The algorithm will continue refining the approximation until the estimated error falls below this threshold.

**Returns:**

The value of the Laplace transform :math:`\mathcal{L}\{f(t)\}(s)` as a double precision floating-point number.
Returns the numerical approximation of the integral :math:`\int_0^{\infty} f(t)e^{-st} dt` evaluated at the specified s parameter.

.. admonition:: Example

   Compute the Laplace transform of :math:`f(t) = e^{-2t}`, which should equal :math:`1/(s+2)`:
   
   .. code-block:: csharp
   
      // Define the function f(t) = e^(-2t)
      Func< double, double> f = t => Math.Exp(-2.0 * t);
      double s = 3.0;
      double eps = 1e-8;
      
      // Compute the Laplace transform
      double result = Laplace(f, s, eps);
      
      // Compare with analytical result
      double analytical = 1.0 / (s + 2.0);
      
      // Output the results
      Console.WriteLine($"f(t) = e^(-2t)");
      Console.WriteLine($"L{{f(t)}}({s}) = {result:F8}");
      Console.WriteLine($"Analytical: 1/({s}+2) = {analytical:F8}");
      Console.WriteLine($"Error: {Math.Abs(result - analytical):E2}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: 'Math' is an ambiguous reference between 'SepalSolver.Math' and 'System.Math'
      Line 17: 'Math' is an ambiguous reference between 'SepalSolver.Math' and 'System.Math'
   
.. admonition:: Example

   Compute the Laplace transform of :math:`f(t) = t^2e^{-t}`, which should equal :math:`2/(s+1)^3`:
   
   .. code-block:: csharp
   
      // Define the function f(t) = t²e^(-t)
      Func<double, double> f = t => t * t * Math.Exp(-t);
      double s = 2.0;
      double eps = 1e-6;
      
      // Compute the Laplace transform
      double result = Laplace(f, s, eps);
      
      // Compare with analytical result
      double analytical = 2.0 / Math.Pow(s + 1.0, 3);
      
      // Output the results
      Console.WriteLine($"f(t) = t²e^(-t)");
      Console.WriteLine($"L{{f(t)}}({s}) = {result:F6}");
      Console.WriteLine($"Analytical: 2/(s+1)³ = {analytical:F6}");
      Console.WriteLine($"Error: {Math.Abs(result - analytical):E2}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: 'Math' is an ambiguous reference between 'SepalSolver.Math' and 'System.Math'
      Line 11: 'Math' is an ambiguous reference between 'SepalSolver.Math' and 'System.Math'
      Line 17: 'Math' is an ambiguous reference between 'SepalSolver.Math' and 'System.Math'
   
