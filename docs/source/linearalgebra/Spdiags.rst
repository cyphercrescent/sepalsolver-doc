Spdiags
=======

Creates a sparse matrix from diagonal vectors and diagonal positions. This function extracts or creates sparse matrices
with specified diagonals from a list of sparse column vectors and their corresponding diagonal positions.
The function places the vectors in Alist along the diagonals specified by klist to form a sparse matrix.

.. code-block:: csharp

   SparseMatrix Spdiags(List<SparseColVec> Alist, List<int> klist)
   SparseMatrix Spdiags(List<ColVec> Alist, List<int> klist)
   SparseMatrix Spdiags(List<ColVec> Alist, List<int> klist, int N)
   SparseMatrix Spdiags(List<ColVec> Alist, List<int> klist, int M, int N)

**Parameters:**

* ``Alist``: A list of sparse column vectors containing the diagonal elements. Each vector represents the elements
  to be placed along the corresponding diagonal specified in klist. The vectors must have compatible
  dimensions with the resulting matrix size.
* ``klist``: A list of integers specifying the diagonal positions where the vectors from Alist will be placed.
  Positive values represent super-diagonals (above main diagonal), zero represents the main diagonal,
  and negative values represent sub-diagonals (below main diagonal).
* ``M``: The number of rows of the resulting sparse matrix.
* ``N``: The number of columns of the resulting sparse matrix. For the three-argument overload, it is the size,
  of the square N by N result.

**Returns:**

A sparse matrix with the specified diagonals populated from the input vectors. The matrix dimensions
are determined by the maximum diagonal position and vector lengths.

.. admonition:: Example

   Create a tridiagonal sparse matrix with main diagonal and adjacent diagonals:
   
   .. code-block:: csharp
   
      // Create diagonal vectors
      var mainDiag = new SparseColVec(new double[] { 2, 2, 2, 2 });
      var upperDiag = new SparseColVec(new double[] { -1, -1, -1 });
      var lowerDiag = new SparseColVec(new double[] { -1, -1, -1 });
      
      // Specify diagonal positions
      var diagonals = new List<SparseColVec> { lowerDiag, mainDiag, upperDiag };
      var positions = new List<int> { -1, 0, 1 };
      
      // Create the sparse matrix
      SparseMatrix result = Spdiags(diagonals, positions);
      
      // Output the result
      Console.WriteLine("Tridiagonal matrix:");
      Console.WriteLine(result.ToString());
   
   

Ouput

   
   .. code-block::
   
      Tridiagonal matrix:
      
       (0,0)            2.0000
       (1,0)           -1.0000
       (0,1)           -1.0000
       (1,1)            2.0000
       (2,1)           -1.0000
       (1,2)           -1.0000
       (2,2)            2.0000
       (3,2)           -1.0000
       (2,3)           -1.0000
       (3,3)            2.0000
      
.. admonition:: Example

   Create a sparse matrix with multiple super-diagonals:
   
   .. code-block:: csharp
   
      // Create diagonal vectors
      var mainDiag = new SparseColVec(new double[] { 1, 1, 1, 1, 1 });
      var diag1 = new SparseColVec(new double[] { 2, 2, 2, 2 });
      var diag2 = new SparseColVec(new double[] { 3, 3, 3 });
      
      // Specify diagonal positions (main, first super, second super)
      var diagonals = new List<SparseColVec> { mainDiag, diag1, diag2 };
      var positions = new List<int> { 0, 1, 2 };
      
      // Create the sparse matrix
      SparseMatrix result = Spdiags(diagonals, positions);
      
      // Output the result
      Console.WriteLine("Matrix with super-diagonals:");
      Console.WriteLine(result.ToString());
   
   

Ouput

   
   .. code-block::
   
      Matrix with super-diagonals:
      
       (0,0)            1.0000
       (0,1)            2.0000
       (1,1)            1.0000
       (0,2)            3.0000
       (1,2)            2.0000
       (2,2)            1.0000
       (1,3)            3.0000
       (2,3)            2.0000
       (3,3)            1.0000
       (2,4)            3.0000
       (3,4)            2.0000
       (4,4)            1.0000
      
