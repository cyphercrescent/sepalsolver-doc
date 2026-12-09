Speye
=====

Creates a sparse identity matrix.
This method returns a sparse matrix with ones on the main diagonal and zeros everywhere else, so only the diagonal entries are stored.
With one argument, the result is a square N by N identity matrix. With two arguments, the result is an M by N matrix with ones on the main diagonal.

.. code-block:: csharp

   SparseMatrix Speye(int N)
   SparseMatrix Speye(int M, int N)

**Parameters:**

* ``N``: The number of columns of the sparse matrix. For the single-argument overload, it is also the number of rows.
* ``M``: The number of rows of the sparse matrix.

**Returns:**

A new SparseMatrix with ones on the main diagonal and zeros elsewhere:
* Speye(N): an N by N identity matrix.
* Speye(M, N): an M by N matrix with ones at positions (i, i) for i from 0 to min(M, N) - 1.

.. admonition:: Example

   Create a 1000 by 1000 sparse identity matrix:
   
   .. code-block:: csharp
   
      // Create the sparse identity matrix
      SparseMatrix I = Speye(1000);
      
      // Output the size of the matrix
      Console.WriteLine($"Created a {I.Rows} by {I.Cols} sparse identity matrix");
   
   

Ouput

   
   .. code-block::
   
      Created a 1000 by 1000 sparse identity matrix
   
.. admonition:: Example

   Create a rectangular sparse matrix with ones on the main diagonal:
   
   .. code-block:: csharp
   
      // Create a 3 by 5 sparse matrix
      SparseMatrix S = Speye(3, 5);
      
      // The ones are at positions (0,0), (1,1) and (2,2)
      Console.WriteLine($"Created a {S.Rows} by {S.Cols} sparse matrix");
   
   

Ouput

   
   .. code-block::
   
      Created a 5 by 3 sparse matrix
   
