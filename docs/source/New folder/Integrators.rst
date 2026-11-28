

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


Integral
========

   Computes the definite integral of a function using adaptive Gauss-LegendreP quadrature.

.. code-block:: csharp

   double Integral(Func<double, double> fun, double x_1, double x_2, double eps = 1e-6)

*Parameters:*
   *fun*:   The function to integrate. The function should accept a double and return a double.
   *x_1*:   The lower bound of the integration interval.
   *x_2*:   The upper bound of the integration interval.
   *eps*:   The desired relative accuracy. The default value is 1e-6.

returns

   The approximate value of the definite integral.

Remark: 

.. admonition:: Example 

   Integrate the function f(x) = x^2, which can be expressed as:
   
   .. math::

      \int_{x_1}^{x_2} x^2 \, dx
   
   
   .. code-block:: csharp

       // Define the function to integrate
       Func<double, double> f = (x) => x * x;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral(f, x_1, x_2);
       // Print the result
       Console.WriteLine($"∫₀² x² dx ≈ {integral:F6}");
   
   

Ouput

   
   .. code-block:: text

      ∫₀² x² dx ≈ 0.333333

<exception cref="System.ArgumentNullException">
Thrown when the fun is null.
</exception>
<exception cref="System.Exception">
Thrown when the maximum number of iterations is reached without achieving the desired accuracy.
</exception>


Integral2
=========

   Computes the definite double integral of a function over a region where both y-bounds are defined by functions of x, using adaptive Gauss-LegendreP quadrature.
   Mathematically, this can be represented as:

   .. math::

      I = \int_{x_1}^{x_2}\int_{y_1}^{y_2} f(x,y) dydx
   
   .. code-block:: csharp

      double Integral2( Func<double, double, double> fun, double x_1, double x_2, double y_1, double y_2)
      double Integral2( Func<double, double, double> fun, double x_1, double x_2, double y_1, Func<double, double> y_2)
      double Integral2( Func<double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, double y_2)
      double Integral2( Func<double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, Func<double, double> y_2)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected

*Parameters:*
   *fun*:   The function to integrate. The function should accept two doubles (x, y) and return a double.
   *x_1*:   The lower bound of the x integration.
   *x_2*:   The upper bound of the x integration.
   *y_1*:   A function that defines the lower bound of the y integration as a function of x. It should accept a double (x) and return a double (y).
   *y_2*:   A function that defines the upper bound of the y integration as a function of x. It should accept a double (x) and return a double (y).
   *eps*:   The desired relative accuracy. The default value is 1e-6.

returns

   The approximate value of the definite double integral.

Remark: 

.. admonition:: Example 

   Integrate the function f(x, y) = x * y over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), which can be expressed as:

   .. math::

      \int_{0}^{1} \int_{x^{2}}^{\sqrt{x}} x y \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double> f = (x, y) => x * y;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral2(f, x_1, x_2, y_1, y_2);
       // Print the result
       Console.WriteLine($"The integral is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   The integral is approximately: 0.0833333333277262
   </terminal>

.. note::

   If the any of the boundary of y is a constant, it can be defined as a lambda function that returns the constant value as shown below:

.. admonition:: Example 

   Integrate the function f(x, y) = x * y, which can be expressed as:

   .. math::

      \int_{0}^{1} \int_{1}^{2} x y \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double> f = (x, y) => x * y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Set the lower bound of y
       Func<double, double> y_1 = x => 1;
       // Set the upper bound of y
       Func<double, double> y_2 = x => 2;
       // Calculate the integral
       double integral = Integral2(f, x_1, x_2, y_1, y_2);
       // Print the result
       Console.WriteLine($"The integral of x*y is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   The integral of x*y is approximately: 0.749999999948747
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y) = x * y over the region where x ranges from 0 to 1, and y ranges from x^2 to 2, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2} x y \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double> f = (x, y) => x * y;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Set the upper bound of y
       double y_2 = 2;
       // Calculate the integral
       double integral = Integrators.GaussLeg2(f, x_1, x_2, y_1, y_2);
       // Print the result
       Console.WriteLine($"The integral is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 16: 'Integrators' does not contain a definition for 'GaussLeg2'

   <terminal>
   The integral is approximately: 0.916666666604556
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y) = x * y over the region where x ranges from 0 to 1, and y ranges from 1 to x^2, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2(x)} x y \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double> f = (x, y) => x * y;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => x * x;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Set the lower bound of y
       double y_1 = 1;
       // Calculate the integral
       double integral = Integrators.GaussLeg2(f, x_1, x_2, y_1, y_2);
       // Print the result
       Console.WriteLine($"The integral is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 16: 'Integrators' does not contain a definition for 'GaussLeg2'

   <terminal>
   The integral is approximately: -0.166666666655809
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y) = x * y over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2(x)} x y \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using static System.Math
       using System;
   
       // Define the function to integrate
       Func<double, double, double> f = (x, y) => x * y;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integrators.GaussLeg2(f, x_1, x_2, y_1, y_2);
       // Print the result
       Console.WriteLine($"The integral is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: ; expected

   <terminal>
   The integral is approximately: 0.0833333333277262
   </terminal>
<exception cref="System.ArgumentNullException">Thrown when the fun is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_2 is null.</exception>
<exception cref="System.ArgumentException">Thrown when y_1(x) is greater than y_2(x) for any x in the interval [x_1, x_2].</exception>


Integral3
=========

   Computes the definite triple integral of a function over a region where the y-bounds are defined by functions of x, and the z-bounds are defined by functions of x and y, using adaptive Gauss-LegendreP quadrature.
   Mathematically, this can be represented as:

   .. math::

      I = \int_{x_1}^{x_2}\int_{y_1}^{y_2}\int_{z_1}^{z_2} f(x,y, z) dzdydx
   
   .. code-block:: csharp

      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, double y_2, double z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, Func<double, double> y_2, double z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, double y_2, double z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, Func<double, double> y_2, double z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, double y_2, Func<double, double, double> z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, Func<double, double> y_2, Func<double, double, double> z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, double y_2, Func<double, double, double> z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, Func<double, double> y_2, Func<double, double, double> z_1, double z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, double y_2, double z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, Func<double, double> y_2, double z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, double y_2, double z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, Func<double, double> y_2, double z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, double y_2, Func<double, double, double> z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, double y_1, Func<double, double> y_2, Func<double, double, double> z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, double y_2, Func<double, double, double> z_1, Func<double, double, double> z_2)
      double Integral3( Func<double, double, double, double> fun, double x_1, double x_2, Func<double, double> y_1, Func<double, double> y_2, Func<double, double, double> z_1, Func<double, double, double> z_2)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected
      Line 5: ; expected
      Line 6: ; expected
      Line 7: ; expected
      Line 8: ; expected
      Line 9: ; expected
      Line 10: ; expected
      Line 11: ; expected
      Line 12: ; expected
      Line 13: ; expected
      Line 14: ; expected
      Line 15: ; expected
      Line 16: ; expected

*Parameters:*
   *fun*:   The function to integrate. The function should accept three doubles (x, y, z) and return a double.
   *x_1*:   The lower bound of the x integration.
   *x_2*:   The upper bound of the x integration.
   *y_1*:   A double or function that defines the lower bound of the y integration as a function of x. It should accept a double (x) and return a double (y).
   *y_2*:   A double or  function that defines the upper bound of the y integration as a function of x. It should accept a double (x) and return a double (y).
   *z_1*:   A double or  function that defines the lower bound of the z integration as a function of x and y. It should accept two doubles (x, y) and return a double (z).
   *z_2*:   A double or function that defines the upper bound of the z integration as a function of x and y. It should accept two doubles (x, y) and return a double (z).
   *eps*:   The desired relative accuracy. The default value is 1e-6.

returns

   The approximate value of the definite triple integral.

Remark: 

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from 1 to 2, and z ranges from 2 to 3, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2}  \int_{z_1}^{z_2} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver;
       using static SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Set the lower bound of y
       double y_1 = 1;
       // Set the upper bound of y
       double y_2 = 2;
       // Set the lower bound of z
       double z1 = 2;
       // Set the upper bound of z
       double z2 = 3;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z1, z2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 1.874999999999984

   <terminal>
   The triple integral of x*y*z is approximately: 1.8749999998078
   </terminal>

.. admonition:: Example 

      Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), and z ranges from 2 to 3, which can be expressed as:

      .. math::

         \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2(x)}  \int_{z_1}^{z_2} x y z \, dz \, dy \, dx
      
      .. code-block:: csharp

          // import libraries
          using SepalSolver;
          using static System.Math
          using System;
      
          // Define the function to integrate
          Func<double, double, double, double> f = (x, y, z) => x * y * z;
          // Define the lower bound of y as a function of x
          Func<double, double> y_1 = (x) => x * x;
          // Define the upper bound of y as a function of x
          Func<double, double> y_2 = (x) => Sqrt(x);
          // Set the lower bound of z
          double z_1 = 2;
          // Set the upper bound of z
          double z_2 = 3;
          // Set the lower bound of x
          double x_1 = 0;
          // Set the upper bound of x
          double x_2 = 1;
          // Calculate the integral
          double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
          // Print the result
          Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
      
      

Ouput

      
      .. code-block:: text

         ❌ Syntax Error in Documentation:
         Line 3: ; expected

      <terminal>
      The triple integral of x*y*z is approximately: 0.208333333312197
      </terminal>

.. admonition:: Example 

      Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from 1 to x^2, and z ranges from 2 to 3, which can be expressed as:

      .. math::

         \int_{x_1}^{x_2} \int_{y_1}^{y_2(x)}  \int_{z_1}^{z_2} x y z \, dz \, dy \, dx
      
      .. code-block:: csharp

          // import libraries
          using SepalSolver;
          using System;
      
          // Define the function to integrate
          Func<double, double, double, double> f = (x, y, z) => x * y * z;
          // Define the upper bound of y as a function of x
          Func<double, double> y_2 = (x) => x * x;
          // Set the lower bound of x
          double x_1 = 0;
          // Set the upper bound of x
          double x_2 = 1;
          // Set the lower bound of y
          double y_1 = 1;
          // Set the lower bound of z
          double z_1 = 2;
          // Set the upper bound of z
          double z_2 = 3;
          // Calculate the integral
          double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
          // Print the result
          Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
      
      

Ouput

      
      .. code-block:: text

         The triple integral of x*y*z is approximately: -0.41666666666666324

      <terminal>
      The triple integral of x*y*z is approximately: -0.416666666625285
      </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to 2, and z ranges from 2 to 3, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2}  \int_{z_1}^{z_2} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Set the upper bound of y
       double y_2 = 2;
       // Set the lower bound of z
       double z_1 = 2;
       // Set the upper bound of z
       double z_2 = 3;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 2.291666666666647

   <terminal>
   The triple integral of x*y*z is approximately: 2.29166666643309
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{0}^{1} \int_{x^{2}}^{\sqrt{x}}  \int_{xy}^{x+y} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   The triple integral of x*y*z is approximately: 0.0641203694008985
   </terminal>

.. note::

   If any of boundaries of y or z is a constant, it can be defined as a lambda function that returns the constant value as shown below:

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to 2, and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{0}^{1} \int_{x^{2}}^{2}  \int_{xy}^{x+y} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Set the upper bound of y
       Func<double, double> y_2 = (x) => 2;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   The triple integral of x*y*z is approximately:  1.56851851820977
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * x * y * y * z over the region where x ranges from -1 to 1, y ranges from -1 to 1, and z ranges from x*y to 2, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2}  \int_{z_1(x, y)}^{z_2} (x^2 y^2 z) \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * x * y * y * z;
       // Set the lower bound of y
       double y_1 = -1;
       // Set the upper bound of y
       double y_2 = 1;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Set the upper bound of z
       double z_2 = 2;
       // Set the lower bound of x
       double x_1 = -1;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x^2*y^2*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x^2*y^2*z is approximately: 0.808888888888881

   <terminal>
   The triple integral of x^2*y^2*z is approximately: 0.808888888786791
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to 2, and z ranges from x*y to 3, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2}  \int_{z_1(x,y)}^{z_2} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Set the upper bound of y
       double y_2 = 2;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Set the upper bound of z
       double z_2 = 3;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 3.635416666665707

   <terminal>
   The triple integral of x*y*z is approximately: 3.63541666602461
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x + y + z over the region where x ranges from 0 to 1, y ranges from 1 to x + 2, and z ranges from x*y to 4, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2(x)}  \int_{z_1(x, y)}^{z_2} (x + y + z) \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x + y + z;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => x + 2;
       // Set the lower bound of y
       double y_1 = 1;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Set the upper bound of z
       double z_2 = 4;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x+y+z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x+y+z is approximately: 20.71666666666649

   <terminal>
   The triple integral of x+y+z is approximately: 20.7166666645573
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * x + y * y + z * z over the region where x ranges from 0 to 1, y ranges from 0 to sqrt(x), and z ranges from x+y to 5, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2(x)}  \int_{z_1(x, y)}^{z_2} (x^2 + y^2 + z^2) \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using static System.Math
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * x + y * y + z * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => 0;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x + y;
       // Set the upper bound of z
       double z_2 = 5;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x^2+y^2+z^2 is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: ; expected

   <terminal>
   The triple integral of x^2+y^2+z^2 is approximately: 29.0252572989997
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = 1 / (1 + x + y + z) over the region where x ranges from 0 to 1, y ranges from 0 to 2, and z ranges from 1 to x*x + y*y + 3, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2}  \int_{z_1}^{z_2(x, y)} \frac{1}{1 + x + y + z} \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => 1.0 / (1.0 + x + y + z);
       // Set the lower bound of y
       double y_1 = 0;
       // Set the upper bound of y
       double y_2 = 2;
       // Set the lower bound of z
       double z_1 = 1;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x * x + y * y + 3;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of 1/(1+x+y+z) is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of 1/(1+x+y+z) is approximately: 1.402085856070391

   <terminal>
   The triple integral of 1/(1+x+y+z) is approximately: 1.40208584910316
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y + z over the region where x ranges from 0 to 2, y ranges from sin(x) to 3, and z ranges from -1 to x*x + y + 2, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2}  \int_{z_1}^{z_2(x, y)} (x y + z) \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y + z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => Sin(x);
       // Set the upper bound of y
       double y_2 = 3;
       // Set the lower bound of z
       double z_1 = -1;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x * x + y + 2;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 2;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of xy+z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of xy+z is approximately: 119.27174230829314

   <terminal>
   The triple integral of xy+z is approximately: 119.271742284841
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x - y + 2*z over the region where x ranges from 1 to 3, y ranges from -2 to x*x, and z ranges from 0 to x + y + 1, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2(x)}  \int_{z_1}^{z_2(x, y)} (x - y + 2z) \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x - y + 2 * z;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => x * x;
       // Set the lower bound of y
       double y_1 = -2;
       // Set the lower bound of z
       double z_1 = 0;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y + 1;
       // Set the lower bound of x
       double x_1 = 1;
       // Set the upper bound of x
       double x_2 = 3;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x-y+2z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x-y+2z is approximately: 353.66666666666356

   <terminal>
   The triple integral of x-y+2z is approximately: 353.666666629263
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), and z ranges from 2 to x+y, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2(x)}  \int_{z_1}^{z_2(x,y)} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using stati System.Math;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Set the lower bound of z
       double z_1 = 2;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: ; expected
      Line 4: A using clause must precede all other elements defined in the namespace except extern alias declarations

   <terminal>
   The triple integral of x*y*z is approximately:   -0.0921296305735099
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from 1 to 2, and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2}  \int_{z_1(x,y)}^{z_2(x,y)} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Set the lower bound of y
       double y_1 = 1;
       // Set the upper bound of y
       double y_2 = 2;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 1.4340277777777652

   <terminal>
   The triple integral of x*y*z is approximately:  1.43402777762941
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to 2, and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2}  \int_{z_1(x,y)}^{z_2(x,y)} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Set the upper bound of y
       double y_2 = 2;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 1.5685185185175703

   <terminal>
   The triple integral of x*y*z is approximately:  1.56851851820977
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from 1 to x^2, and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1}^{y_2(x)}  \int_{z_1(x,y)}^{z_2(x,y)} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => x * x;
       // Set the lower bound of y
       double y_1 = 1;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: -0.13449074073980133

   <terminal>
   The triple integral of x*y*z is approximately: -0.134490740716508
   </terminal>

.. admonition:: Example 

   Integrate the function f(x, y, z) = x * y * z over the region where x ranges from 0 to 1, y ranges from x^2 to sqrt(x), and z ranges from x*y to x+y, which can be expressed as:

   .. math::

      \int_{x_1}^{x_2} \int_{y_1(x)}^{y_2(x)}  \int_{z_1(x,y)}^{z_2(x,y)} x y z \, dz \, dy \, dx
   
   .. code-block:: csharp

       // import libraries
       using SepalSolver;
       using static System.Math;
       using System;
   
       // Define the function to integrate
       Func<double, double, double, double> f = (x, y, z) => x * y * z;
       // Define the lower bound of y as a function of x
       Func<double, double> y_1 = (x) => x * x;
       // Define the upper bound of y as a function of x
       Func<double, double> y_2 = (x) => Sqrt(x);
       // Define the lower bound of z as a function of x and y
       Func<double, double, double> z_1 = (x, y) => x * y;
       // Define the upper bound of z as a function of x and y
       Func<double, double, double> z_2 = (x, y) => x + y;
       // Set the lower bound of x
       double x_1 = 0;
       // Set the upper bound of x
       double x_2 = 1;
       // Calculate the integral
       double integral = Integral3(f, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The triple integral of x*y*z is approximately: {integral}");
   
   

Ouput

   
   .. code-block:: text

      The triple integral of x*y*z is approximately: 0.06412037025310191

   <terminal>
   The triple integral of x*y*z is approximately: 0.0641203694008985
   </terminal>
<exception cref="System.ArgumentNullException">Thrown when the fun is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_2 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the z_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the z_2 is null.</exception>
<exception cref="System.Exception">Thrown when the maximum number of iterations is reached without achieving the desired accuracy.</exception>


Integral4
=========

   Computes the definite quadruple integral of a function over a region where the y-bounds are defined by functions of x, and the z-bounds are defined by functions of x and y, using adaptive Gauss-LegendreP quadrature.

*Parameters:*
   *fun*:   The function to integrate. The function should accept four doubles (w, x, y, z) and return a double.
   *w_1*:   The lower bound of the w integration.
   *w_2*:   The upper bound of the w integration.
   *x_1*:   A function that defines the lower bound of the x integration as a function of w. It should accept a double (w) and return a double (x).
   *x_2*:   A function that defines the upper bound of the x integration as a function of w. It should accept a double (w) and return a double (x).
   *y_1*:   A function that defines the lower bound of the y integration as a function of w and x. It should accept two doubles (w, x) and return a double (y).
   *y_2*:   A function that defines the upper bound of the y integration as a function of w and x. It should accept two doubles (w, x) and return a double (y).
   *z_1*:   A function that defines the lower bound of the z integration as a function of w, x and y. It should accept three doubles (w, x, y) and return a double (z).
   *z_2*:   A function that defines the upper bound of the z integration as a function of w, x and y. It should accept three doubles (w, x, y) and return a double (z).
   *eps*:   The desired relative accuracy. The default value is 1e-6.

returns

   The approximate value of the definite triple integral.

Remark: 

.. admonition:: Example 

   To compute the volume of a sphere in 4D: :math:`f(w, x, y, z) = 1` over the region where w ranges from -1 to 1, x ranges from :math:`-\sqrt{1-w^2}` to :math:`\sqrt{1-w^2}`, y ranges from :math:`-\sqrt{1-w^2-x^2}` to :math:`\sqrt{1-w^2-x^2}`, and z ranges from :math:`-\sqrt{1-w^2-x^2-y^2}` to :math:`\sqrt{1-w^2-x^2-y^2}`, which can be expressed as:

   .. math::

      \int_{-1}^{1}\int_{-\sqrt{1-w^{2}}}^{\sqrt{1-w^{2}}} \int_{-\sqrt{1-w^{2}-x^{2}}}^{\sqrt{1-w^{2}-x^{2}}} \int_{-\sqrt{1-w^{2}-x^{2}-y^{2}}}^{\sqrt{1-w^{2}-x^{2}-y^{2}}} \, dz \, dy \, dx \, dw
   
   .. code-block:: csharp

       // import libraries
       using System;
       using SepalSolver.Math;
   
       // Define the function to integrate
       Func<double, double, double, double, double> f = (w, x, y, z) => 1;
       // Define the lower bound of z as a function of x and y
       Func<double, double, double, double> z_1 = (w, x, y) => -Sqrt(1 - w*w - x*x - y*y);
       // Define the upper bound of z as a function of x and y
       Func<double, double, double, double> z_2 = (w, x, y) => Sqrt(1 - w*w - x*x - y*y);
       // Define the lower bound of y as a function of x
       Func<double, double, double> y_1 = (w, x) => -Sqrt(1 - w*w - x*x);
       // Define the upper bound of y as a function of x
       Func<double, double, double> y_2 = (w, x) => Sqrt(1 - w*w - x*x);
       // Define the lower bound of x as a function of w
       Func<double, double> x_1 = (w) => -Sqrt(1 - w*w);
       // Define the upper bound of x as a function of w
       Func<double, double> x_2 = (w) => Sqrt(1 - w*w);
       // Set the lower bound of w
       double w_1 = -1;
       // Set the upper bound of w
       double w_2 = 1;
       // Calculate the integral
       double integral = Integral4(f, w_1, w_2, x_1, x_2, y_1, y_2, z_1, z_2);
       // Print the result
       Console.WriteLine($"The approximate volume of a 4D sphere: {integral}");
       Console.WriteLine($"The exact volume of a 4D sphere: {pi*pi/2}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead

   <terminal>
   The approximate volume of a 4D sphere: 4.93483151454187
   The exact volume of a 4D sphere: 4.93480220054468
   </terminal>
<exception cref="System.ArgumentNullException">Thrown when the fun is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the x_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the x_2 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the y_2 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the z_1 is null.</exception>
<exception cref="System.ArgumentNullException">Thrown when the z_2 is null.</exception>
<exception cref="System.Exception">Thrown when the maximum number of iterations is reached without achieving the desired accuracy.</exception>
