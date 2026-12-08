Diff
====

Computes the first-order discrete difference of a one-dimensional or two-dimensional array.
This method returns a new array where each element is the difference between consecutive elements of the input array X.

.. code-block:: csharp

   double[] Diff(double[] X)
   ColVec Diff(ColVec X)
   RowVec Diff(RowVec X)
   double[,] Diff(double[,] X, int dim = 0)
   Matrix Diff(Matrix X, int dim = 0)

**Parameters:**

* ``X``: A one-dimensional or two-dimensional array of double values. Must contain at least two elements.

**Returns:**

A new array of size less than 1 , where each element is the difference X[i+1] - X[i].

.. admonition:: Example

   Compute differences in a numeric sequence:'[ 1.0, 4.0, 9.0, 16.0]'
   
   .. code-block:: csharp
   
      // Create a vector
      double[] values = new double[] { 1.0, 4.0, 9.0, 16.0 };
      
      // Calculate the vector differences 
      double[] delta = Diff(values);
      
      // Display the differences
      foreach (double d in delta)
          Console.Write(d + " ");
   
   

Ouput

   
   .. code-block::
   
      3 5 7 
   
