BesselK
=======

Computes the Modified Bessel function of the second kind Kₙ(x).
This method evaluates the exponentially scaled modified Bessel function for a given order and value.
.. math::
K_n(x)

.. code-block:: csharp

   double BesselK(int i, double x)
   Complex BesselK(int i, Complex x)
   Matrix BesselK(int i, Matrix x)
   ColVec BesselK(int i, ColVec x)
   RowVec BesselK(int i, RowVec x)
   SparseMatrix BesselK(int i, SparseMatrix x)
   SparseColVec BesselK(int i, SparseColVec x)
   SparseRowVec BesselK(int i, SparseRowVec x)

**Parameters:**

* ``i``: The order of the Bessel function.
* ``x``: The value at which to evaluate the Bessel function.

**Returns:**

The value of the Modified Bessel function of the second kind at the given order and value (must be positive).

.. admonition:: Example

   Compute the Modified Bessel function of the first kind for order 0 and value 2.5
   
   .. code-block:: csharp
   
      // Compute BesselK function
      var result = BesselK(0, 2.5);
      
      // Print result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      0.06234755320036617
   
.. admonition:: Example

   Compute the Bessel function of the first kind for order 1 and value 2.0
   
   .. code-block:: csharp
   
      // Compute BesselK function
      var result = BesselK(1, 2.0);
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      0.13986588181652232
   
.. admonition:: Example

   Compute the Bessel function of the second kind for order 1 and value 2.0
   
   .. code-block:: csharp
   
      // Compute BesselK function
      ColVec x = Linspace(0.01, 5, 500);
      Matrix y = Enumerable.Range(0, 5).Select(i => BesselK(i, x)).ToList();
      
      // Plot result
      Plot(x, y);
      Axis([0, 5, 0, 5]);
      Xlabel("x-axis"); Ylabel("y-axis");
      Title("Bessel function K");
      Legend(Enumerable.Range(0, 5).Select(i => "K_"+ i + "(x)"));
      SaveAs(imagepath + "BesselfunctionPlotK.png");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 11: The name 'imagepath' does not exist in the current context
   
   .. figure:: images/
      :align: center
      :alt: 
   
   <figure>
      .. figure:: images/BesselfunctionPlotK.png
         :align: center
         :alt: BesselfunctionPlotK.png
   </figure>

