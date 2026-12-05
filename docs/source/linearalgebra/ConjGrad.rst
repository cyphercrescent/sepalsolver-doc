ConjGrad
========

Solves the linear system Ax = b using the Conjugate Gradient method. This iterative method is specifically
designed for solving systems with symmetric positive definite matrices. The algorithm minimizes the quadratic
function f(x) = (1/2)x^T*A*x - b^T*x by generating a sequence of conjugate directions and is guaranteed to
converge to the exact solution within n iterations for an n×n matrix, though practical convergence often
occurs much faster depending on the condition number of A.

.. code-block:: csharp

(ColVec x, int flag, double relres, int iter, ColVec resvec) ConjGrad(Matrix A, ColVec b, double tol = 1e-6, int maxiter = 100)
(ColVec x, int flag, double relres, int iter, ColVec resvec) ConjGrad(SparseMatrix A, ColVec b, double tol = 1e-6, int maxiter = 100)
(ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(Matrix A, ColVec b, int restart = 20, double tol = 1e-6, int maxiter = 100)
(ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(SparseMatrix A, ColVec b, int restart = 20, double tol = 1e-6, int maxiter = 100)
(ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(SparseMatrix A, ColVec b, double tol = 1e-6, int maxiter = 100, SparseMatrix M1 = null, SparseMatrix M2 = null, int? rstart = null, ColVec x0 = null)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected
Line 3: ; expected
Line 4: ; expected
Line 5: ; expected

**Parameters:**

* ``A``: The coefficient matrix of the linear system. Must be symmetric and positive definite for guaranteed convergence.
  The matrix should be well-conditioned for optimal performance, as the convergence rate depends on the condition number.
* ``b``: The right-hand side vector of the linear system. Must have the same number of rows as matrix A.
* ``tol``: The relative tolerance for convergence. The algorithm stops when the relative residual ||r_k||/||b|| ≤ tol,
  where r_k = b - Ax_k is the residual at iteration k. Default value is 1e-6.
* ``maxiter``: The maximum number of iterations allowed. If convergence is not achieved within this limit, the algorithm
  returns the best approximation found. Default value is 100.

**Returns:**

A tuple containing:
- x: The approximate solution vector to the linear system Ax = b
- flag: Convergence flag (0 = converged, 1 = maximum iterations reached, 2 = breakdown occurred)
- relres: The relative residual ||r||/||b|| at termination
- iter: The actual number of iterations performed
- resvec: A vector containing the relative residual at each iteration for convergence analysis

.. admonition:: Example

   Solve a symmetric positive definite system using Conjugate Gradient:
   
   .. code-block:: csharp
   
      // Create a symmetric positive definite matrix
      Matrix A = new double[,]
      {
          {4, 1, 0},
          {1, 3, 1},
          {0, 1, 2}
      };
      
      // Define the right-hand side vector
      ColVec b = new double[] {1, 2, 3};
      
      // Solve using Conjugate Gradient with default parameters
      var (x, flag, relres, iter, resvec) = ConjGrad(A, b);
      
      // Output the results
      Console.WriteLine($"Solution x = {x}");
      Console.WriteLine($"Convergence flag = {flag}");
      Console.WriteLine($"Relative residual = {relres:E6}");
      Console.WriteLine($"Iterations = {iter}");
      
      // Verify the solution
      ColVec verification = A * x;
      Console.WriteLine($"Verification Ax = {verification}");
   
   

Ouput

   
   .. code-block::
   
      Solution x = 
         0.2222
         0.1111
         1.4444
      
      Convergence flag = 0
      Relative residual = 4.179268E-032
      Iterations = 3
      Verification Ax = 
         1.0000
         2.0000
         3.0000
      
.. admonition:: Example

   Solve a large sparse system with custom tolerance and analyze convergence:
   
   .. code-block:: csharp
   
      // Create a larger symmetric positive definite matrix (tridiagonal)
      Matrix A = new double[,](5, 5);
      for (int i = 0; i < 5; i++)
      {
          A[i, i] = 4.0;
          if (i > 0) A[i, i-1] = -1.0;
          if (i < 4) A[i, i+1] = -1.0;
      }
      
      ColVec b = new double[] {3, 2, 2, 2, 1};
      
      // Solve with stricter tolerance and more iterations
      var (x, flag, relres, iter, resvec) = ConjGrad(A, b, tol: 1e-10, maxiter: 50);
      
      // Output convergence information
      Console.WriteLine($"Solution x = {x}");
      Console.WriteLine($"Convergence flag = {flag}");
      Console.WriteLine($"Final relative residual = {relres:E10}");
      Console.WriteLine($"Iterations performed = {iter}");
      
      // Show convergence history
      Console.WriteLine("Convergence history:");
      for (int i = 0; i < Min(iter, 5); i++)
      {
          Console.WriteLine($"Iteration {i+1}: relres = {resvec[i]:E6}");
      }
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: Array creation must have array size or array initializer
   
