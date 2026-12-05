GenMinRes
=========

Solves the linear system Ax = b using the Generalized Minimal Residual (GMRES) method. This iterative Krylov
subspace method is designed for solving general non-symmetric and indefinite square linear systems. At each
iteration, the algorithm approximates the solution by the vector in a Krylov subspace that minimizes the
Euclidean norm of the residual ||b - Ax||_2 using the Arnoldi iteration. Because storage and computational
costs grow with each iteration, restarted GMRES(m) is typically used to limit memory usage.

.. code-block:: csharp

   (ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(Matrix A, ColVec b, int restart = 20, double tol = 1e-6, int maxiter = 100)
   (ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(SparseMatrix A, ColVec b, int restart = 20, double tol = 1e-6, int maxiter = 100)
   (ColVec x, int flag, double relres, int iter, ColVec resvec) GenMinRes(SparseMatrix A, ColVec b, double tol = 1e-6, int maxiter = 100, SparseMatrix M1 = null, SparseMatrix M2 = null, int? rstart = null, ColVec x0 = null)

**Parameters:**

* ``A``: The square coefficient matrix of the linear system. Unlike Conjugate Gradient, A does not need to be symmetric
  or positive definite, though it must be non-singular.
* ``b``: The right-hand side vector of the linear system. Must have the same number of rows as matrix A.
* ``restart``: The number of inner iterations before the algorithm restarts, discarding the previously constructed Krylov
  subspace basis to conserve memory. Default value is 20.
* ``rstart``: Optional restart parameter for the preconditioned overload. When null, un-restarted GMRES is used up to
  ``maxiter`` iterations.
* ``tol``: The relative tolerance for convergence. The algorithm stops when the relative residual ||r_k||/||b|| ≤ tol,
  where r_k = b - Ax_k is the residual at iteration k. Default value is 1e-6.
* ``maxiter``: The maximum number of outer restart cycles (or total iterations if un-restarted) allowed. If convergence is not
  achieved within this limit, the algorithm returns the best approximation found. Default value is 100.
* ``M1``: Optional left preconditioner matrix. When specified alongside ``M2``, solves the preconditioned
  system M1^(-1) * M2^(-1) * A * x = M1^(-1) * M2^(-1) * b. Default is null (no left preconditioning).
* ``M2``: Optional right preconditioner matrix used to improve spectral clustering and accelerate convergence. Default
  is null (no right preconditioning).
* ``x0``: Optional initial guess vector for the solution. If null, a zero vector is used.

**Returns:**

A tuple containing:
- x: The approximate solution vector to the linear system Ax = b
- flag: Convergence flag (0 = converged, 1 = maximum iterations reached, 2 = preconditioner ill-conditioned/singular, 3 = stagnated)
- relres: The relative residual ||r||/||b|| at termination
- iter: The actual number of outer/inner iterations performed
- resvec: A vector containing the residual norm history at each iteration for convergence analysis

.. admonition:: Example

   Solve a general non-symmetric linear system using GMRES:
   
   .. code-block:: csharp
   
      // Create a non-symmetric coefficient matrix
      Matrix A = new double[,]
      {
          { 4,  1, -2 },
          { 0,  3,  1 },
          { 2, -1,  5 }
      };
      
      // Define the right-hand side vector
      ColVec b = new double[] { 1, 2, 3 };
      
      // Solve using GMRES with default parameters (restart = 20, tol = 1e-6, maxiter = 100)
      var (x, flag, relres, iter, resvec) = GenMinRes(A, b);
      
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
         0.3974
         0.4872
         0.5385
      
      Convergence flag = 0
      Relative residual = 0.000000E+000
      Iterations = 3
      Verification Ax = 
         1.0000
         2.0000
         3.0000
      
.. admonition:: Example

   Solve a sparse non-symmetric system with custom restart, preconditioning, and initial guess:
   
   .. code-block:: csharp
   
      // Create a 5x5 sparse non-symmetric convection-diffusion style matrix
      SparseMatrix A = SparseMatrix.Zeros(5, 5);
      for (int i = 0; i < 5; i++)
      {
          A[i, i] = 4.0;
          if (i > 0) A[i, i - 1] = -1.5;
          if (i < 4) A[i, i + 1] = -0.5;
      }
      
      ColVec b = [3, 2, 2, 2, 1];
      
      // Create a simple diagonal (Jacobi) preconditioner M1
      SparseMatrix M1 = SparseMatrix.Diag([4, 4, 4, 4, 4]);
      ColVec x0 = Zeros(5);
      
      // Solve with stricter tolerance, preconditioner, and restart cycle of 3
      var (x, flag, relres, iter, resvec) = GenMinRes(A, b, tol: 1e-10, maxiter: 50, M1: M1, rstart: 3, x0: x0);
      
      // Output convergence information
      Console.WriteLine($"Solution x = {x}");
      Console.WriteLine($"Convergence flag = {flag}");
      Console.WriteLine($"Final relative residual = {relres:E10}");
      Console.WriteLine($"Iterations performed = {iter}");
      
      // Show convergence history
      Console.WriteLine("Convergence history:");
      for (int i = 0; i < Min(iter, 5); i++)
      {
          Console.WriteLine($"Iteration {i + 1}: relres = {resvec[i]:E6}");
      }
   
   

Ouput

   
   .. code-block::
   
      Solution x = 
       0 
       0 
       0 
       0 
       0 
      
      Convergence flag = 0
      Final relative residual = ∞
      Iterations performed = 0
      Convergence history:
   
