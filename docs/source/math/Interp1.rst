Interp1
=======

Performs one-dimensional linear interpolation.
This method estimates the output value at a query point <c>x</c> by linearly interpolating between known data points in <c>X</c> and corresponding values in <c>Y</c>.

.. code-block:: csharp

   double Interp1(ColVec X, ColVec Y, double x)
   ColVec Interp1(ColVec X, ColVec Y, ColVec x)
   double Interp1(RowVec X, RowVec Y, double x)
   RowVec Interp1(RowVec X, RowVec Y, RowVec x)
   RowVec Interp1(ColVec X, Matrix Y, double x)
   ColVec Interp1(RowVec X, Matrix Y, double x)
   double Interp2(ColVec X, RowVec Y, Matrix Z, double x, double y)

**Parameters:**

* ``X``: A column vector containing the known x-coordinates, which must be sorted in ascending order.
* ``Y``: A column vector containing the corresponding y-values.
* ``x``: The x-value at which to evaluate the interpolated result.

**Returns:**

A scalar value representing the linearly interpolated value at the given point x.

.. admonition:: Example

   Estimate a y-value at x = 1.5 from lookup data using linear interpolation:
   .. math::
      \begin{array}{rl}
            &X = 0.0,   1.0,   2.0,   3.0 \\
            &Y = 0.0,   10.0,  20.0,  30.0 \\   
      \end{array}
   
   .. code-block:: csharp
   
      // import libraries 
      using System;
      using static SepalSolver.Math;
      
      ColVec X = new double[]{ 0.0, 1.0, 2.0, 3.0 };
      ColVec Y = new double[]{ 0.0, 10.0, 20.0, 30.0 };
      
      double x = 1.5;
      double y = Interp1(X, Y, x);
      
      Console.WriteLine($"Interpolated value at x=1.5: {y}");
   
   

Ouput

   
   .. code-block::
   
      Interpolated value at x=1.5: 15
   
