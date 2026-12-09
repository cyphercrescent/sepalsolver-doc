Flip
====

Flips a matrix horizontally (left-right), reversing the order of columns while preserving the order of rows.
This function returns a new matrix where the first column becomes the last column, the second column becomes the second-to-last column, and so on.
For a matrix A with n columns, the element A[i,j] becomes A[i,n-1-j] in the flipped matrix.

.. code-block:: csharp

Matrix Fliplr(Matrix A)
SparseMatrix Fliplr(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be flipped horizontally. Can be any m×n matrix or row vector.

**Returns:**

A new matrix of the same dimensions as the input matrix A, with columns in reverse order (horizontally flipped).

.. admonition:: Example

   Flip a 3×3 matrix horizontally:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Create a 3×3 matrix
      Matrix A = new double[,] {
          {1, 2, 3},
          {4, 5, 6},
          {7, 8, 9}
      };
      
      // Flip matrix horizontally
      Matrix result = Fliplr(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Horizontally flipped matrix:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Horizontally flipped matrix:
      
       3   2   1 
       6   5   4 
       9   8   7 
      
.. admonition:: Example

   Flip a rectangular 2×4 matrix horizontally:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Create a 2×4 rectangular matrix
      Matrix A = new double[,] {
          {1, 2, 3, 4},
          {5, 6, 7, 8}
      };
      
      // Flip matrix horizontally
      Matrix result = Fliplr(A);
      
      // Output the result
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Horizontally flipped matrix:");
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3   4 
       5   6   7   8 
      
      Horizontally flipped matrix:
      
       4   3   2   1 
       8   7   6   5 
      
