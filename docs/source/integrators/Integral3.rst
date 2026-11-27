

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
