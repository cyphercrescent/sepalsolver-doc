Full
====

Converts a sparse matrix to a full (dense) matrix representation by explicitly storing all elements including zeros.
This function takes a sparse matrix and returns a standard dense matrix where all elements are stored in memory.

.. code-block:: csharp

Matrix Full(SparseMatrix A)
Matrix Full(SparseColVec A)
Matrix Full(SparseRowVec A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected
Line 3: ; expected

**Parameters:**

* ``A``: The sparse matrix to be converted to full matrix format. Can be any valid sparse matrix with defined dimensions.

**Returns:**

A dense Matrix containing all elements from the sparse matrix, with zeros explicitly stored for non-specified elements.

.. admonition:: Example

   Convert a 3x3 sparse matrix to full matrix:
   
   .. code-block:: csharp
   
      // Create a 3x3 sparse matrix with few non-zero elements
      SparseMatrix sparseA = new double[3, 3];
      sparseA[0, 0] = 1.0;
      sparseA[1, 2] = 5.0;
      sparseA[2, 1] = 3.0;
      
      // Convert to full matrix
      Matrix result = Full(sparseA);
      
      // Output the result
      Console.WriteLine($"Full matrix:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      Full matrix:
      
       1   0   0 
       0   0   5 
       0   3   0 
      
.. admonition:: Example

   Convert a sparse column vector to full matrix:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Create a sparse column vector
      SparseColVec sparseVec = new double[4];
      sparseVec[0] = 2.5;
      sparseVec[2] = 7.8;
      
      // Convert to full matrix
      Matrix result = Full(sparseVec);
      
      // Output the result
      Console.WriteLine($"Full matrix from sparse vector:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      Full matrix from sparse vector:
      
         2.5000
         0.0000
         7.8000
         0.0000
      
