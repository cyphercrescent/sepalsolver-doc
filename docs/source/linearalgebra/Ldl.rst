Ldl
===

Computes the LDL decomposition of a symmetric matrix A, where A = L * D * L^T.
This decomposition factorizes a symmetric matrix into the product of a unit lower triangular matrix L,
a diagonal matrix D, and the transpose of L. The LDL decomposition is particularly useful for solving
linear systems and computing determinants of symmetric matrices without requiring square roots.

.. code-block:: csharp

(Matrix L, Matrix D) Ldl(Matrix A)
(SparseMatrix L, SparseMatrix D) Ldl(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input symmetric matrix to be decomposed. Must be a square matrix where A[i,j] = A[j,i].
  The matrix should be positive definite or positive semidefinite for numerical stability.

**Returns:**

A tuple containing:
- L: A unit lower triangular matrix (diagonal elements are 1) of the same size as A
- D: A diagonal matrix of the same size as A containing the pivot elements
Such that A = L * D * L^T

.. admonition:: Example

   Decompose a simple 3x3 symmetric matrix:
   
   .. code-block:: csharp
   
      // Create a symmetric matrix
      Matrix A = new Matrix(new double[,] {
          {4, 2, 1},
          {2, 3, 0.5},
          {1, 0.5, 2}
      });
      
      // Compute the LDL decomposition
      var (L, D) = Ldl(A);
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A);
      Console.WriteLine("\nLower triangular matrix L:");
      Console.WriteLine(L);
      Console.WriteLine("\nDiagonal matrix D:");
      Console.WriteLine(D);
      
      // Verify the decomposition
      Matrix reconstructed = L * D * L.Transpose();
      Console.WriteLine("\nReconstructed A = L * D * L^T:");
      Console.WriteLine(reconstructed);
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 21: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)
   
.. admonition:: Example

   Use LDL decomposition to solve a linear system Ax = b:
   
   .. code-block:: csharp
   
      // Define the system matrix and right-hand side
      Matrix A = new Matrix(new double[,] 
      {
          {9, 3, 1},
          {3, 5, 2},
          {1, 2, 4}
      });
      
      ColVec b = new ColVec(new double[] {13, 10, 7});
      
      // Compute the LDL decomposition
      var (L, D) = Ldl(A);
      
      // Solve the system using forward and back substitution
      // First solve L * y = b
      ColVec y = ForwardSubstitution(L, b);
      
      // Then solve D * z = y
      ColVec z = DiagonalSolve(D, y);
      
      // Finally solve L^T * x = z
      ColVec x = BackSubstitution(L.Transpose(), z);
      
      // Output the solution
      Console.WriteLine($"Solution x = {x}");
      Console.WriteLine($"Verification Ax = {A * x}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 17: The name 'ForwardSubstitution' does not exist in the current context
      Line 20: The name 'DiagonalSolve' does not exist in the current context
      Line 23: The name 'BackSubstitution' does not exist in the current context
      Line 23: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)
   
