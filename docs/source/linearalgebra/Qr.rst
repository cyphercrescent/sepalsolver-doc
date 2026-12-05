Qr
==

Computes the QR decomposition of a matrix. The QR decomposition factors a matrix A into the product A = Q * R,
where Q is an orthogonal matrix (Q^T * Q = I) and R is an upper triangular matrix. This decomposition is
fundamental in numerical linear algebra and is used for solving linear least squares problems and eigenvalue computations.

.. code-block:: csharp

(Matrix Q, Matrix R) Qr(Matrix A)
(SparseMatrix Q, SparseMatrix R) Qr(SparseMatrix A)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``A``: The input matrix to be decomposed. The matrix can be rectangular (m×n) and does not need to be square.
  For the decomposition to be meaningful, the matrix should have linearly independent columns, though
  the algorithm can handle rank-deficient matrices.

**Returns:**

A tuple containing two matrices: Q (orthogonal matrix) and R (upper triangular matrix) such that A = Q * R.
Q has dimensions m×m for full QR or m×n for economy QR, and R has dimensions m×n or n×n respectively.

.. admonition:: Example

   Compute the QR decomposition of a 3x3 matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,] 
      {
          { 1,  2,  3 },
          { 4,  5,  6 },
          { 7,  8,  9 }
      };
      
      // Compute the QR decomposition
      (Matrix Q, Matrix R) = Qr(A);
      
      // Output the results
      Console.WriteLine("Original matrix A:");
      Console.WriteLine(A.ToString());
      Console.WriteLine("Orthogonal matrix Q:");
      Console.WriteLine(Q.ToString());
      Console.WriteLine("Upper triangular matrix R:");
      Console.WriteLine(R.ToString());
   
   

Ouput

   
   .. code-block::
   
      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Orthogonal matrix Q:
      
        -0.1231    0.9045    0.4082
        -0.4924    0.3015   -0.8165
        -0.8616   -0.3015    0.4082
      
      Upper triangular matrix R:
      
        -8.1240   -9.6011  -11.0782
         0.0000    0.9045    1.8091
         0.0000    0.0000   -0.0000
      
.. admonition:: Example

   Verify the QR decomposition by reconstructing the original matrix:
   
   .. code-block:: csharp
   
      // Create a rectangular matrix
      Matrix A = new double[,] 
      {
          { 2,  1 },
          { 1,  3 },
          { 0,  1 }
      };
      
      // Compute the QR decomposition
      (Matrix Q, Matrix R) = Qr(A);
      
      // Verify: A should equal Q * R
      Matrix reconstructed = Q * R;
      
      // Output the results
      Console.WriteLine("Orthogonal matrix Q:");
      Console.WriteLine(Q.ToString());
      Console.WriteLine("Upper triangular matrix R:");
      Console.WriteLine(R.ToString());
      Console.WriteLine("Reconstructed A = Q * R:");
      Console.WriteLine(reconstructed.ToString());
   
   

Ouput

   
   .. code-block::
   
      Orthogonal matrix Q:
      
        -0.8944    0.4082    0.1826
        -0.4472   -0.8165   -0.3651
        -0.0000   -0.4082    0.9129
      
      Upper triangular matrix R:
      
        -2.2361   -2.2361
         0.0000   -2.4495
         0.0000    0.0000
      
      Reconstructed A = Q * R:
      
         2.0000    1.0000
         1.0000    3.0000
         0.0000    1.0000
      
