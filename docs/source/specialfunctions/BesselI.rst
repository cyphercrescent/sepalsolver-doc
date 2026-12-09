BesselI
=======

Computes the modified Bessel function of the first kind Iₙ(x).
This method evaluates the exponentially scaled modified Bessel function of the first kind for a given order and value.
.. math::
I_i(x)

.. code-block:: csharp

   double BesselI(int i, double x)
   Complex BesselI(int i, Complex x)
   Matrix BesselI(int i, Matrix x)
   ColVec BesselI(int i, ColVec x)
   RowVec BesselI(int i, RowVec x)
   SparseMatrix BesselI(int i, SparseMatrix x)
   SparseColVec BesselI(int i, SparseColVec x)
   SparseRowVec BesselI(int i, SparseRowVec x)

**Parameters:**

* ``i``: The order of the Bessel function.
* ``x``: The value at which to evaluate the Bessel function.

**Returns:**

The value of the Bessel function of the first kind at the given order and value.

.. admonition:: Example

   Compute the Bessel function of the first kind for order 0 and value 2.5
   
   .. code-block:: csharp
   
      // Compute BesselI function
      var result = Besseli(0, 2.5);
      
      // Display result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 2: The name 'Besseli' does not exist in the current context
   
.. admonition:: Example

   Compute the Modified Bessel function of the first kind for order 1 and value 2.0
   
   .. code-block:: csharp
   
      // Compute BesselI function
      var result = BesselI(1, 2.0);
      
      // Display result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      1.5906368546373288
   
.. admonition:: Example

   Compute the Modified Bessel function of the first kind for order 1 and value 3.0
   
   .. code-block:: csharp
   
      // Compute BesselI function
      ColVec x = Linspace(0, 5);
      Matrix y = Enumerable.Range(0, 4).Select(i => BesselI(i, x)).ToList();
      
      // Plot result
      Plot(x, y);
      Axis([0, 5, 0, 15]);
      Xlabel("x-axis"); Ylabel("y-axis");
      Title("Bessel function I");
      Legend(Enumerable.Range(0, 4).Select(i => "I_"+ i + "(x)"));
      SaveAs("BesselfunctionPlotI.png");
   
   .. figure:: images/BesselfunctionPlotI.png
      :align: center
      :alt: BesselfunctionPlotI.png
   
   <figure>
      .. figure:: images/BesselfunctionPlotI.png
         :align: center
         :alt: BesselfunctionPlotI.png
   </figure>

