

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
