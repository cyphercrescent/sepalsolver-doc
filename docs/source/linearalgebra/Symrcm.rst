Symrcm
======

Computes a symmetric Reverse Cuthill-McKee (SYMRCM) permutation vector for a sparse matrix.
This ordering algorithm reduces the bandwidth and profile of a sparse symmetric matrix (or the symmetric
pattern of A + A^T) by clustering non-zero entries close to the main diagonal. Reducing matrix bandwidth
improves cache locality during matrix-vector multiplication and minimizes fill-in for banded or envelope solvers.

.. code-block:: csharp

   Int[] Symrcm(SparseMatrix A)
   Int[] Symrcm(Matrix A)

**Parameters:**

* ``A``: The square matrix (dense or sparse) whose sparsity structure is analyzed. If ``A`` is
  non-symmetric, the symmetric union <c>A + A^T</c> is used to construct the underlying adjacency graph.

**Returns:**

A permutation vector <c>p</c> of length n containing 0-based indices such that the reordered matrix
<c>A[p, p]</c> has a significantly narrower bandwidth and smaller profile than <c>A</c>.

.. admonition:: Example

   Compute a Reverse Cuthill-McKee ordering to reduce matrix bandwidth before solving a linear system:
   
   .. code-block:: csharp
   
      // Create a 5x5 sparse symmetric matrix with scattered off-diagonal entries
      SparseMatrix A = SparseMatrix.Zeros(5, 5);
      for (int i = 0; i < 5; i++)
      {
          A[i, i] = 10.0;
      }
      A[0, 4] = A[4, 0] = -1.0;
      A[1, 3] = A[3, 1] = -1.0;
      A[2, 4] = A[4, 2] = -1.0;
      
      // Compute the SYMRCM permutation vector
      Int[] p = Symrcm(A);
      
      // Permute the matrix and right-hand side vector
      SparseMatrix A_perm = A[p, p];
      ColVec b = new double[] { 1, 2, 3, 4, 5 };
      ColVec b_perm = b[p];
      
      // Solve the reordered system (e.g., via Conjugate Gradient)
      var (y, flag, relres, iter, resvec) = ConjGrad(A_perm, b_perm);
      
      // Map the solution back to the original ordering
      ColVec x = ColVec.Zeros(5);
      x[p] = y;
      
      Console.WriteLine($"Permutation vector p = {p}");
      Console.WriteLine($"Solution x = {x}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 13: The type or namespace name 'Int' could not be found (are you missing a using directive or an assembly reference?)
      Line 16: Argument 1: cannot convert from 'Int[]' to 'int'
      Line 16: Argument 2: cannot convert from 'Int[]' to 'int'
      Line 18: Argument 1: cannot convert from 'Int[]' to 'System.Index'
      Line 24: 'ColVec' does not contain a definition for 'Zeros'
      Line 25: Argument 1: cannot convert from 'Int[]' to 'System.Index'
   
.. admonition:: Example

   Compare matrix bandwidth before and after applying SYMRCM on a sparse graph Laplacian:
   
   .. code-block:: csharp
   
      // Construct a sparse symmetric Laplacian matrix
      SparseMatrix L = CreateGridLaplacian(10, 10);
      
      // Compute Reverse Cuthill-McKee permutation
      Int[] p = Symrcm(L);
      SparseMatrix L_perm = L[p, p];
      
      // Evaluate bandwidth reduction
      int origBandwidth = Bandwidth(L);
      int permBandwidth = Bandwidth(L_perm);
      
      Console.WriteLine($"Original matrix bandwidth: {origBandwidth}");
      Console.WriteLine($"SYMRCM matrix bandwidth:   {permBandwidth}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 6: The type or namespace name 'Int' could not be found (are you missing a using directive or an assembly reference?)
      Line 3: The name 'CreateGridLaplacian' does not exist in the current context
      Line 7: Argument 1: cannot convert from 'Int[]' to 'int'
      Line 7: Argument 2: cannot convert from 'Int[]' to 'int'
      Line 10: The name 'Bandwidth' does not exist in the current context
      Line 11: The name 'Bandwidth' does not exist in the current context
   
