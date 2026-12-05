Diag
====

Extracts the k-th diagonal from a matrix and returns it as a column vector.
This function extracts diagonal elements from dense matrices, where k=0 represents the main diagonal,
k>0 represents superdiagonals (above main diagonal), and k<0 represents subdiagonals (below main diagonal).
All elements of the diagonal are returned, including zeros, making it suitable for dense matrix operations.

.. code-block:: csharp

   ColVec Diag(Matrix A, int k = 0)
   Matrix Diag(ColVec A, int k = 0)
   Matrix Diag(double[] A, int k = 0)
   Matrix Diag(List<ColVec> Alist, List<int> klist)

**Parameters:**

* ``A``: The input matrix from which to extract the diagonal. Can be any m×n matrix.
* ``k``: The diagonal offset. Default value is 0 (main diagonal). Positive values extract superdiagonals, negative values extract subdiagonals.
  For an m×n matrix, valid range is -(m-1) ≤ k ≤ (n-1).

**Returns:**

A column vector containing the elements of the k-th diagonal. The length of the vector is min(m, n-k) for k≥0 or min(m+k, n) for k<0.
All elements are returned, including zeros.

.. admonition:: Example

   Extract the main diagonal from a 4×4 matrix:
   
   .. code-block:: csharp
   
      // Create a 4×4 matrix
      Matrix A = new double[,] {
          {1, 2, 3, 4},
          {5, 6, 7, 8},
          {9, 10, 11, 12},
          {13, 14, 15, 16}
      };
      
      // Extract main diagonal (k=0)
      ColVec mainDiag = Diag(A, 0);
      
      // Output the results
      Console.WriteLine("Matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Main diagonal (k=0):");
      Console.WriteLine(mainDiag);
   
   

Ouput

   
   .. code-block::
   
      Matrix A:
      
       1   2   3   4 
       5   6   7   8 
       9  10  11  12 
      13  14  15  16 
      
      Main diagonal (k=0):
      
       1 
       6 
      11 
      16 
      
.. admonition:: Example

   Extract different diagonals from a rectangular matrix:
   
   .. code-block:: csharp
   
      // Create a 4×5 rectangular matrix
      Matrix A = new double[,] {
          {1, 2, 3, 4, 5},
          {6, 7, 8, 9, 10},
          {11, 12, 13, 14, 15},
          {16, 17, 18, 19, 20}
      };
      
      // Extract different diagonals
      ColVec superDiag1 = Diag(A, 1);   // First superdiagonal
      ColVec superDiag2 = Diag(A, 2);   // Second superdiagonal
      ColVec mainDiag = Diag(A, 0);     // Main diagonal
      ColVec subDiag1 = Diag(A, -1);    // First subdiagonal
      ColVec subDiag2 = Diag(A, -2);    // Second subdiagonal
      
      // Output the results
      Console.WriteLine("Matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("Superdiagonal k=1:");
      Console.WriteLine(superDiag1);
      Console.WriteLine("Superdiagonal k=2:");
      Console.WriteLine(superDiag2);
      Console.WriteLine("Main diagonal k=0:");
      Console.WriteLine(mainDiag);
      Console.WriteLine("Subdiagonal k=-1:");
      Console.WriteLine(subDiag1);
      Console.WriteLine("Subdiagonal k=-2:");
      Console.WriteLine(subDiag2);
   
   

Ouput

   
   .. code-block::
   
      Matrix A:
      
       1   2   3   4   5 
       6   7   8   9  10 
      11  12  13  14  15 
      16  17  18  19  20 
      
      Superdiagonal k=1:
      
       2 
       8 
      14 
      
      Superdiagonal k=2:
      
       3 
       9 
      
      Main diagonal k=0:
      
       1 
       7 
      13 
      19 
      
      Subdiagonal k=-1:
      
       6 
      12 
      18 
      
      Subdiagonal k=-2:
      
      11 
      17 
      
