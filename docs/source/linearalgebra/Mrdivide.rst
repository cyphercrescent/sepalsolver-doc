Mrdivide
========

Solves the linear system xA = b using matrix right division (forward slash operator). This function computes
the solution to the system where x is multiplied on the left by matrix A to produce b. It automatically
selects the most appropriate algorithm based on the properties of matrix A, equivalent to solving A^T * x^T = b^T
and then transposing the result. The function is equivalent to MATLAB's forward slash operator b/A.

.. code-block:: csharp

RowVec Mrdivide(RowVec b, Matrix A)
Matrix Mrdivide(Matrix B, Matrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``b``: The right-hand side row vector of the linear system. Must have the same number of columns as matrix A has rows.
  This represents the known values in the equation xA = b.
* ``A``: The coefficient matrix of the linear system. Can be square (n×n) for exact solutions or rectangular (n×m where n>m)
  for least-squares solutions. For square systems, A should be non-singular. For underdetermined systems, A should
  have full row rank for a unique minimum-norm solution.

**Returns:**

The solution row vector x such that xA = b (for square systems) or the least-squares/minimum-norm solution
(for rectangular systems). Returns a RowVec with the same number of columns as A has columns.

.. admonition:: Example

   Solve a square linear system xA = b:
   
   .. code-block:: csharp
   
      // Define the coefficient matrix
      Matrix A = new double[,] 
      {
          {3, 1, 2},
          {1, 4, 1},
          {2, 1, 3}
      };
      
      // Define the right-hand side row vector
      RowVec b = new double[] {14, 12, 16};
      
      // Solve the linear system xA = b
      RowVec x = Mrdivide(b, A);
      
      // Output the solution
      Console.WriteLine($"Solution x = {x}");
      
      // Verify the solution
      RowVec verification = x * A;
      Console.WriteLine($"Verification xA = {verification}");
      Console.WriteLine($"Original b = {b}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 20: Cannot implicitly convert type 'SepalSolver.Matrix' to 'SepalSolver.RowVec'. An explicit conversion exists (are you missing a cast?)
   
.. admonition:: Example

   Solve an underdetermined system using minimum-norm solution:
   
   .. code-block:: csharp
   
      // Define an underdetermined system (2 equations, 3 unknowns)
      Matrix A = new double[,] 
      {
          {1, 2, 1},
          {2, 1, 3}
      };
      
      RowVec b = new double[] {5, 7};
      
      // Solve using minimum-norm solution
      RowVec x = Mrdivide(b, A);
      
      // Compute the norm of the solution
      double solutionNorm = x.Norm();
      
      // Verify the solution
      RowVec verification = x * A;
      
      // Output the results
      Console.WriteLine($"Minimum-norm solution x = {x}");
      Console.WriteLine($"Solution norm ||x|| = {solutionNorm:F6}");
      Console.WriteLine($"Verification xA = {verification}");
      Console.WriteLine($"Original b = {b}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 18: Cannot implicitly convert type 'SepalSolver.Matrix' to 'SepalSolver.RowVec'. An explicit conversion exists (are you missing a cast?)
   
