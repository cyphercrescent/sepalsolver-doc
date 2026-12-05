Sparse
======

Converts a dense matrix to a sparse matrix representation by storing only non-zero elements to optimize memory usage.
This function takes a standard dense matrix and returns a sparse matrix where only non-zero values are explicitly stored.

.. code-block:: csharp

SparseMatrix Sparse(Matrix A)
SparseMatrix Sparse(int[] I, int[] J, double[] V)
Sparse(int[] I, int[] J, double[] V, int M, int N)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected
Line 3: Invalid expression term 'int'
Line 3: Syntax error; value expected
Line 3: Syntax error, ',' expected
Line 3: Invalid expression term 'int'
Line 3: Syntax error; value expected
Line 3: Syntax error, ',' expected
Line 3: Invalid expression term 'double'
Line 3: Syntax error; value expected
Line 3: Syntax error, ',' expected
Line 3: Invalid expression term 'int'
Line 3: Syntax error, ',' expected
Line 3: Invalid expression term 'int'
Line 3: Syntax error, ',' expected

**Parameters:**

* ``A``: The dense matrix to be converted to sparse matrix format. Can be any valid matrix with defined dimensions.
* ``I``: Array of row indices for non-zero elements. Must be zero-based and have the same length as J and V arrays.
* ``J``: Array of column indices for non-zero elements. Must be zero-based and have the same length as I and V.
* ``V``: Array of values for non-zero elements. Must have the same length as I and J arrays.

**Returns:**

A SparseMatrix containing only the non-zero elements from the dense matrix, providing efficient storage for matrices with many zeros.

.. admonition:: Example

   Convert a 3x3 dense matrix to sparse matrix:
   
   .. code-block:: csharp
   
      // Create a 3x3 dense matrix with many zero elements
      Matrix denseA = new Matrix(new double[,] {
          { 1.0, 0.0, 0.0 },
          { 0.0, 0.0, 5.0 },
          { 0.0, 3.0, 0.0 }
      });
      
      // Convert to sparse matrix
      SparseMatrix result = Sparse(denseA);
      
      // Output the result
      Console.WriteLine($"Sparse matrix:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      Sparse matrix:
      
       (0,0)            1.0000
       (2,1)            3.0000
       (1,2)            5.0000
      
.. admonition:: Example

   Create a 3x3 sparse matrix from triplet format:
   
   .. code-block:: csharp
   
      // Define triplet arrays for a 3x3 matrix
      int[] I = [0, 1, 2];      // row indices
      int[] J = [0, 2, 1];      // column indices
      double[] V = new double[] { 1, 5, 3 };      // values
      
      // Create sparse matrix from triplet format
      SparseMatrix result = Sparse(I, J, V);
      
      // Output the result
      Console.WriteLine($"Sparse matrix from triplets:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      Sparse matrix from triplets:
      
       (0,0)            1.0000
       (2,1)            3.0000
       (1,2)            5.0000
      
