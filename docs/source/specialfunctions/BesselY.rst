BesselY
=======

Computes the Bessel function of the second kind Yₙ(x).
This method evaluates the Weber or Neumann Bessel function of the first kind for a given order and value.
.. math::
Y_n(x)

.. code-block:: csharp

   double BesselY(int i, double x)
   Complex BesselY(int i, Complex x)
   Matrix BesselY(int i, Matrix x)
   ColVec BesselY(int i, ColVec x)
   RowVec BesselY(int i, RowVec x)
   SparseMatrix BesselY(int i, SparseMatrix x)
   SparseColVec BesselY(int i, SparseColVec x)
   SparseRowVec BesselY(int i, SparseRowVec x)

**Parameters:**

* ``i``: The order of the Bessel function.
* ``x``: The value at which to evaluate the Bessel function.

**Returns:**

The value of the Bessel function of the second kind at the given order and value (must be positive).

.. admonition:: Example

   Compute the Bessel function of the second kind for order 0 and value 2.5
   
   .. code-block:: csharp
   
      // Compute BesselY function
      var result = BesselY(0, 2.5);
      
      // Print result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      0.49807035961523194
   
.. admonition:: Example

   Compute the Bessel function of the first kind for order 1 and value 2.0
   
   .. code-block:: csharp
   
      // Import libraries
      using System;
      using SepalSolver;
      using static SepalSolver.Math;
      
      // Compute BesselY function
      var result = BesselY(1, 2.0);
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      -0.10703243154093822
   
.. admonition:: Example

   Compute the Bessel function of the second kind for order 1 and value 3.0
   
   .. code-block:: csharp
   
      // Compute BesselY function
      ColVec x = Linspace(0.01, 10, 500);
      Matrix y = Enumerable.Range(0, 5).Select(i => BesselY(i, x)).ToList();
      
      // Plot result
      Plot(x, y);
      Axis([0, 10, -2, 1]);
      Xlabel("x-axis"); Ylabel("y-axis");
      Title("Bessel function Y");
      Legend(Enumerable.Range(0, 5).Select(i => "Y_"+ i + "(x)"), LowerRight);
      SaveAs(imagepath + "BesselfunctionPlotY.png");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 11: The name 'imagepath' does not exist in the current context
   
   .. figure:: images/
      :align: center
      :alt: 
   
   <figure>
      .. figure:: images/BesselfunctionPlotY.png
         :align: center
         :alt: BesselfunctionPlotY.png
   </figure>

