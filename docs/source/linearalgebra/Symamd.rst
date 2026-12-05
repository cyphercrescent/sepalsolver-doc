Symamd
======

Computes a symmetric approximate minimum degree (SYMAMD) permutation vector for a sparse symmetric matrix.
This ordering algorithm reduces fill-in (new non-zero entries created during factorization) when performing
Cholesky or sparse symmetric Gaussian elimination on matrix A, significantly improving memory usage and
computational speed.

.. code-block:: csharp

   Int[] Symamd(SparseMatrix A)
   Int[] Symamd(SparseMatrix A, double denseRowThreshold)
   (Int[] p, SymamdStats stats) Symamd(SparseMatrix A, SymamdOptions options)

**Parameters:**

* ``A``: The square sparse matrix whose symmetric sparsity structure is analyzed. Only the upper or lower triangular
  structure (or A + A^T) is used to form the elimination graph.
* ``denseRowThreshold``: Optional threshold controlling when dense rows/columns are withheld until the end of the ordering to avoid
  quadratic runtime degradation. Default is 10.0.
* ``options``: Optional configuration parameters controlling aggressive absorption and dense row/column handling.

**Returns:**

A permutation vector <c>p</c> of length n containing 0-based indices such that the reordered matrix
<c>A[p, p]</c> exhibits substantially less fill-in during sparse factorization than <c>A</c>.

.. admonition:: Example

   Compute a symmetric approximate minimum degree ordering to reduce fill-in before Cholesky factorization:
   
   .. code-block:: csharp
   
      // Create a 5x5 sparse symmetric positive definite matrix (arrow matrix structure)
      SparseMatrix A = SparseMatrix.Zeros(5, 5);
      for (int i = 0; i < 5; i++)
      {
          A[i, i] = 10.0;
          if (i > 0)
          {
              A[0, i] = 1.0;
              A[i, 0] = 1.0;
          }
      }
      
      // Compute the SYMAMD permutation vector
      IntVec p = Symamd(A);
      
      // Permute the matrix and right-hand side vector
      SparseMatrix A_perm = A[p, p];
      ColVec b = new double[] { 1, 2, 3, 4, 5 };
      ColVec b_perm = b[p];
      
      // Solve the reordered system (e.g., via Cholesky or preconditioned iterative solver)
      ColVec y = SparseCholeskySolve(A_perm, b_perm);
      
      // Map the solution back to the original ordering
      ColVec x = ColVec.Zeros(5);
      x[p] = y;
      
      Console.WriteLine($"Permutation vector p = {p}");
      Console.WriteLine($"Solution x = {x}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 15: The type or namespace name 'IntVec' could not be found (are you missing a using directive or an assembly reference?)
      Line 23: The name 'SparseCholeskySolve' does not exist in the current context
      Line 26: 'ColVec' does not contain a definition for 'Zeros'
   
.. admonition:: Example

   Analyze fill-in reduction on a sparse graph Laplacian matrix:
   
   .. code-block:: csharp
   
      // Construct a sparse symmetric Laplacian matrix
      SparseMatrix L = CreateGridLaplacian(10, 10);
      
      // Compute ordering
      Int[] p = Symamd(L);
      SparseMatrix L_perm = L[p, p];
      
      // Compare non-zeros in Cholesky factors before and after ordering
      SparseMatrix R_orig = SparseChol(L);
      SparseMatrix R_perm = SparseChol(L_perm);
      
      Console.WriteLine($"Original Cholesky non-zeros: {R_orig.NonZeros}");
      Console.WriteLine($"SYMAMD Cholesky non-zeros:   {R_perm.NonZeros}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 6: The type or namespace name 'Int' could not be found (are you missing a using directive or an assembly reference?)
      Line 3: The name 'CreateGridLaplacian' does not exist in the current context
      Line 7: Argument 1: cannot convert from 'Int[]' to 'int'
      Line 7: Argument 2: cannot convert from 'Int[]' to 'int'
      Line 10: The name 'SparseChol' does not exist in the current context
      Line 11: The name 'SparseChol' does not exist in the current context
      Line 13: 'SparseMatrix' does not contain a definition for 'NonZeros' and no accessible extension method 'NonZeros' accepting a first argument of type 'SparseMatrix' could be found (are you missing a using directive or an assembly reference?)
      Line 14: 'SparseMatrix' does not contain a definition for 'NonZeros' and no accessible extension method 'NonZeros' accepting a first argument of type 'SparseMatrix' could be found (are you missing a using directive or an assembly reference?)
   
