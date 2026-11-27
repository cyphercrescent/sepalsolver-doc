

Trapz
=====

   Computes the definite integral of a function or discrete data using the trapezoidal rule.
   For continuous functions, it employs an adaptive trapezoidal scheme with recursive subdivision
   and automatic error control to achieve the specified tolerance. For discrete data points, it applies
   the composite trapezoidal rule over the provided coordinates.

.. code-block:: csharp

   double Trapz(Func<double, double> fun, double x_1, double x_2, double eps = 1e-6)
   double Trapz(ColVec X, ColVec Y)

*Parameters:*
   *fun*:   The function to integrate, provided as a Func&lt;double, double&gt; delegate. The function must be continuous and well-defined over [x_1, x_2].
   *x_1*:   The lower limit of integration. Can be any finite real number.
   *x_2*:   The upper limit of integration. If x_2 < x_1, the integral is evaluated in the reverse direction with a sign reversal.
   *eps*:   The absolute error tolerance for adaptive subdivision. Default is 1e-6.
   *X*:   A column vector containing the x-coordinates (independent variable values) in ascending order. Must match the length of Y.
   *Y*:   A column vector containing the discrete function evaluations corresponding to X. Must match the length of X.

returns

   The approximate value of the definite integral as a double precision scalar.

.. admonition:: Example 

   Integrate a continuous polynomial function x² from 0 to 2:
   
   .. code-block:: csharp

        // Define function and limits
        Func<double, double> polynomial = x => x * x;
        double lowerLimit = 0.0;
        double upperLimit = 2.0;
    
        // Compute integral
        double result = Trapz(polynomial, lowerLimit, upperLimit);
        Console.WriteLine($"∫₀² x² dx = {result:F6}");
   
   

Ouput

   
   .. code-block:: text

      ∫₀² x² dx = 2.666667

.. admonition:: Example 

   Integrate discrete samples of a quadratic function:
   
   .. code-block:: csharp

        // Discrete data points over [0, 2]
        ColVec xValues = new([ 0.0, 0.5, 1.0, 1.5, 2.0 ]);
        ColVec yValues = new([ 0.0, 0.25, 1.0, 2.25, 4.0 ]);
    
        // Compute composite trapezoidal approximation
        double result = Trapz(xValues, yValues);
        Console.WriteLine($"∫₀² x² dx ≈ {result:F6}");
   
   

Ouput

   
   .. code-block:: text

      ∫₀² x² dx ≈ 2.750000
