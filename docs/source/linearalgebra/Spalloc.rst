Spalloc
=======

Allocates an empty sparse matrix with space reserved for a given number of nonzero elements.
This method creates a new sparse matrix with M rows and N columns whose storage is preallocated for up to NZmax nonzero entries, which avoids repeated memory reallocation when the matrix is filled later.

.. code-block:: csharp

   SparseMatrix Spalloc(int M, int N, int NZmax)

**Parameters:**

* ``M``: The number of rows of the sparse matrix.
* ``N``: The number of columns of the sparse matrix.
* ``NZmax``: The maximum number of nonzero elements for which storage is reserved.

**Returns:**

A new SparseMatrix of size M by N with storage reserved for NZmax nonzero elements.

.. admonition:: Example

   Allocate a 1000 by 1000 sparse matrix with room for 5000 nonzero elements:
   
   .. code-block:: csharp
   
      // Allocate the sparse matrix
      SparseMatrix S = Spalloc(1000, 1000, 5000);
      
      // Output the size of the matrix
      Console.WriteLine($"Allocated a {S.Rows} by {S.Cols} sparse matrix");
   
   

Ouput

   
   .. code-block::
   
      Allocated a 1000 by 1000 sparse matrix
   
