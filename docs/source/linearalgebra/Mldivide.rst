Mldivide
========

Solves the linear system Ax = b using matrix left division (backslash operator). This function automatically
selects the most appropriate algorithm based on the properties of matrix A, including LU decomposition for
general matrices, Cholesky decomposition for symmetric positive definite matrices, and QR decomposition
for overdetermined systems. The function is equivalent to MATLAB's backslash operator A\b.

.. code-block:: csharp

ColVec Mldivide(Matrix A, ColVec b)
Matrix Mldivide(Matrix A, Matrix B)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The coefficient matrix of the linear system. Can be square (n×n) for exact solutions or rectangular (m×n where m>n)
  for least-squares solutions. For square systems, A should be non-singular. For overdetermined systems, A should
  have full column rank for a unique least-squares solution.
* ``b``: The right-hand side vector of the linear system. Must have the same number of rows as matrix A.

**Returns:**

The solution vector x such that Ax = b (for square systems) or the least-squares solution that minimizes ||Ax - b||₂
(for overdetermined systems). Returns a ColVec of the same length as the number of columns in A.

.. admonition:: Example

   Solve a square linear system Ax = b:
   
   .. code-block:: csharp
   
      // Define the coefficient matrix
      Matrix A = new double[,] {
          {2, 1, 0},
          {1, 3, 1},
          {0, 1, 2}
      };
      
      // Define the right-hand side vector
      ColVec b = new ColVec(new double[] {1, 2, 3});
      
      // Solve the linear system
      ColVec x = Mldivide(A, b);
      
      // Output the solution
      Console.WriteLine($"Solution x = {x}");
      
      // Verify the solution
      ColVec verification = A * x;
      Console.WriteLine($"Verification Ax = {verification}");
      Console.WriteLine($"Original b = {b}");
   
   

Ouput

   
   .. code-block::
   
      Solution x = 
         0.5000
         0.0000
         1.5000
      
      Verification Ax = 
         1.0000
         2.0000
         3.0000
      
      Original b = 
         0.5000
         0.6000
         1.5000
      
.. admonition:: Example

   Solve an overdetermined system using least-squares:
   
   .. code-block:: csharp
   
      // Define an overdetermined system (4 equations, 3 unknowns)
      Matrix A = new double[,] {
          {1, 2, 1},
          {2, 1, 3},
          {1, 1, 2},
          {3, 2, 1}
      };
      
      ColVec b = new double[] {6, 8, 5, 7};
      
      // Solve using least-squares
      ColVec x = Mldivide(A, b);
      
      // Compute residual
      ColVec residual = A * x - b;
      double residualNorm = residual.Norm();
      
      // Output the results
      Console.WriteLine($"Least-squares solution x = {x}");
      Console.WriteLine($"Residual ||Ax - b|| = {residualNorm:F6}");
      Console.WriteLine($"Ax = {A * x}");
      Console.WriteLine($"b = {b}");
   
   

Ouput

   
   .. code-block::
   
      Least-squares solution x = 
         0.6538
         1.8077
         1.5256
      
      Residual ||Ax - b|| = 0.640513
      Ax = 
         5.7949
         7.6923
         5.5128
         7.1026
      
      b = 
       6 
       8 
       5 
       7 
      
