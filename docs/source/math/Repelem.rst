Repelem
=======

Replicates each element of a matrix a specified number of times along both axes.
This method expands the input matrix by repeating each element M times row-wise (vertically) and N times column-wise (horizontally), returning the result as a new Matrix with repetitive elements.

.. code-block:: csharp

   Matrix Repelem(Matrix A, int M, int N)
   Matrix Repelem(Matrix A, int[] S)

**Parameters:**

* ``A``: The input matrix whose elements will be replicated.
* ``M``: The number of times to repeat each element along the row (vertical) direction.
* ``N``: The number of times to repeat each element along the column (horizontal) direction.

**Returns:**

A new Matrix instance containing the expanded result with replicated elements.

.. admonition:: Example

   Create a 4x6 matrix by replicating a 2x2 matrix:
   
   .. code-block:: csharp
   
      // Create a 2 by 2 matrix
      Matrix A  = new double[,]{{1, 2},{3,4}};
      
      // Apply element-wise replication
      Matrix expanded = Repelem(A, 2, 3);
      
      // Display result
      Console.WriteLine(expanded);
   
   

Ouput

   
   .. code-block::
   
       1   1   1   2   2   2 
       1   1   1   2   2   2 
       3   3   3   4   4   4 
       3   3   3   4   4   4 
      
