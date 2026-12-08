Flatten
=======

Flattens a two-dimensional array into a one-dimensional array.
This method copies the elements of the input array in row-major order (row by row, left to right) into a newly allocated array of length equal to the total number of elements.

.. code-block:: csharp

   double[] Flatten(double[,] A)

**Parameters:**

* ``A``: The two-dimensional array to be flattened. It must contain at least one element.

**Returns:**

A new one-dimensional array containing all elements of A in row-major order.
The length of the returned array equals number of rows multiplied by number of columns in A.

.. admonition:: Example

   Flatten a 2-by-3 array into a one-dimensional array:
   
   .. code-block:: csharp
   
      // Create a two-dimensional array
      double[,] A = { {1, 2, 3}, {4, 5, 6} };
      
      // Flatten the array
      double[] Aflat = Flatten(A);
      
      // Print result
      Console.WriteLine(string.Join(", ", Aflat)); // 1, 2, 3, 4, 5, 6
   
   

Ouput

   
   .. code-block::
   
      1, 2, 3, 4, 5, 6
   
.. admonition:: Example

   Since the elements are stored in row-major order, 
   the element A[i, j] can be found at index i * columns + j in the flattened array:
   
   .. code-block:: csharp
   
      // Create a two-dimensional array
      double[,] A = { {10, 20}, {30, 40}, {50, 60} };
      
      // Flatten the array
      double[] Aflat = Flatten(A);
      
      // Access the element A[2, 1] through the flattened array
      int columns = A.GetLength(1);
      double value = Aflat[2 * columns + 1]; // 60
      
