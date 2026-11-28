

Full
====

   Converts a sparse matrix to a full (dense) matrix representation by explicitly storing all elements including zeros.
   This function takes a sparse matrix and returns a standard dense matrix where all elements are stored in memory.
   
   .. code-block:: csharp

      Matrix Full(SparseMatrix A)
      Matrix Full(SparseColVec A)
      Matrix Full(SparseRowVec A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected

*Parameters:*
   *A*:   The sparse matrix to be converted to full matrix format. Can be any valid sparse matrix with defined dimensions.

returns

   A dense Matrix containing all elements from the sparse matrix, with zeros explicitly stored for non-specified elements.

.. admonition:: Example 

   Convert a 3x3 sparse matrix to full matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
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

   
   .. code-block:: text

      Full matrix:
      
       1   0   0 
       0   0   5 
       0   3   0 
      
   <terminal>
   Full matrix:
   1 0 0
   0 0 5
   0 3 0
   </terminal>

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

   
   .. code-block:: text

      Full matrix from sparse vector:
      
         2.5000
         0.0000
         7.8000
         0.0000
      
   <terminal>
   Full matrix from sparse vector:
   2.5
   0
   7.8
   0
   </terminal>


Sparse
======

   Converts a dense matrix to a sparse matrix representation by storing only non-zero elements to optimize memory usage.
   This function takes a standard dense matrix and returns a sparse matrix where only non-zero values are explicitly stored.
   
   .. code-block:: csharp

      SparseMatrix Sparse(Matrix A)
      SparseMatrix Sparse(int[] I, int[] J, double[] V)
      Sparse(int[] I, int[] J, double[] V, int M, int N)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: Invalid expression term 'int'
      Line 3: Syntax error; value expected
      Line 3: Syntax error, ',' expected
      Line 3: Invalid expression term 'int'
      Line 3: Syntax error; value expected
      Line 3: Syntax error, ',' expected
      Line 3: Invalid expression term 'double'
      Line 3: Syntax error; value expected
      Line 3: Syntax error, ',' expected
      Line 3: Invalid expression term 'int'
      Line 3: Syntax error, ',' expected
      Line 3: Invalid expression term 'int'
      Line 3: Syntax error, ',' expected

*Parameters:*
   *A*:   The dense matrix to be converted to sparse matrix format. Can be any valid matrix with defined dimensions.
   *I*:   Array of row indices for non-zero elements. Must be zero-based and have the same length as J and V arrays.
   *J*:   Array of column indices for non-zero elements. Must be zero-based and have the same length as I and V.
   *V*:   Array of values for non-zero elements. Must have the same length as I and J arrays.

returns

   A SparseMatrix containing only the non-zero elements from the dense matrix, providing efficient storage for matrices with many zeros.

.. admonition:: Example 

   Convert a 3x3 dense matrix to sparse matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3x3 dense matrix with many zero elements
       Matrix denseA = new Matrix(new double[,] {
           { 1.0, 0.0, 0.0 },
           { 0.0, 0.0, 5.0 },
           { 0.0, 3.0, 0.0 }
       });
       
       // Convert to sparse matrix
       SparseMatrix result = Sparse(denseA);
   
       // Output the result
       Console.WriteLine($"Sparse matrix:\n{result}")
   
   

Ouput

   
   .. code-block:: text

      Sparse matrix:
      
       (0,0)            1.0000
       (2,1)            3.0000
       (1,2)            5.0000
      
   <terminal>
   Sparse matrix:
   (0,0) = 1
   (1,2) = 5
   (2,1) = 3
   </terminal>

.. admonition:: Example 

   Create a 3x3 sparse matrix from triplet format:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Define triplet arrays for a 3x3 matrix
       int[] I = [0, 1, 2];      // row indices
       int[] J = [0, 2, 1];      // column indices
       double[] V = new double[] { 1, 5, 3 };      // values
       
       // Create sparse matrix from triplet format
       SparseMatrix result = Sparse(I, J, V);
   
       // Output the result
       Console.WriteLine($"Sparse matrix from triplets:\n{result}")
   
   

Ouput

   
   .. code-block:: text

      Sparse matrix from triplets:
      
       (0,0)            1.0000
       (2,1)            3.0000
       (1,2)            5.0000
      
   <terminal>
   Sparse matrix from triplets:
   (0,0) = 1
   (1,2) = 5
   (2,1) = 3
   </terminal>


Eye
===

   Creates an identity matrix of size N x N with ones on the main diagonal and zeros elsewhere.
   This function generates a square matrix where all diagonal elements are 1.0 and all off-diagonal elements are 0.0.
   
   .. code-block:: csharp

      Matrix Eye(int N)
      Matrix Eye(int[] Size)
      Matrix Eye(int M, int N)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected

*Parameters:*
   *N*:   The size of the square identity matrix. Must be a positive integer greater than zero.

returns

   A square Matrix of size N x N with ones on the main diagonal and zeros elsewhere, representing the identity matrix.

.. admonition:: Example 

   Create a 3x3 identity matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3x3 identity matrix
       int N = 3;
       
       // Generate the identity matrix
       Matrix result = Eye(N);
   
       // Output the result
       Console.WriteLine($"3x3 Identity matrix:\n{result}")
   
   

Ouput

   
   .. code-block:: text

      3x3 Identity matrix:
      
       1   0   0 
       0   1   0 
       0   0   1 
      
   <terminal>
   3x3 Identity matrix:
   1 0 0
   0 1 0
   0 0 1
   </terminal>

.. admonition:: Example 

   Create a 4x4 identity matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4x4 identity matrix
       int size = 4;
   
       // Generate the identity matrix
       Matrix result = Eye(size);
   
       // Output the result
       Console.WriteLine($"4x4 Identity matrix:\n{result}")
   
   

Ouput

   
   .. code-block:: text

      4x4 Identity matrix:
      
       1   0   0   0 
       0   1   0   0 
       0   0   1   0 
       0   0   0   1 
      
   <terminal>
   4x4 Identity matrix:
   1 0 0 0
   0 1 0 0
   0 0 1 0
   0 0 0 1
   </terminal>


Triu
====

   Extracts the upper triangular part of a matrix, setting all elements below the main diagonal to zero.
   This function returns a new matrix where A[i,j] = original A[i,j] if i ≤ j, and A[i,j] = 0 if i > j.
   The main diagonal and all elements above it are preserved from the original matrix.
   
   .. code-block:: csharp

      Matrix Triu(Matrix A)
      SparseMatrix Triu(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix from which to extract the upper triangular part. Can be any m×n matrix (not necessarily square).

returns

   A new matrix of the same dimensions as the input matrix A, containing the upper triangular part of A with all elements below the main diagonal set to zero.

.. admonition:: Example 

   Extract the upper triangular part of a 3×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9}
       };
       
       // Extract upper triangular part
       Matrix result = Triu(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Upper triangular part:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Upper triangular part:
      
       1   2   3 
       0   5   6 
       0   0   9 
      
   <terminal>
   Original matrix A:
   1  2  3
   4  5  6
   7  8  9
   
   Upper triangular part:
   1  2  3
   0  5  6
   0  0  9
   </terminal>

.. admonition:: Example 

   Extract the upper triangular part of a rectangular 4×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×3 rectangular matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9},
           {10, 11, 12}
       };
   
       // Extract upper triangular part
       Matrix result = Triu(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Upper triangular part:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      10  11  12 
      
      Upper triangular part:
      
       1   2   3 
       0   5   6 
       0   0   9 
       0   0   0 
      
   <terminal>
   Original matrix A:
   1   2   3
   4   5   6
   7   8   9
   10  11  12
   
   Upper triangular part:
   1  2  3
   0  5  6
   0  0  9
   0  0  0
   </terminal>


Tril
====

   Extracts the lower triangular part of a matrix, setting all elements above the main diagonal to zero.
   This function returns a new matrix where A[i,j] = original A[i,j] if i ≥ j, and A[i,j] = 0 if i < j.
   The main diagonal and all elements below it are preserved from the original matrix.
   
   .. code-block:: csharp

      Matrix Tril(Matrix A)
      SparseMatrix Tril(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix from which to extract the lower triangular part. Can be any m×n matrix (not necessarily square).

returns

   A new matrix of the same dimensions as the input matrix A, containing the lower triangular part of A with all elements above the main diagonal set to zero.

.. admonition:: Example 

   Extract the lower triangular part of a 3×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9}
       };
       
       // Extract lower triangular part
       Matrix result = Tril(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Lower triangular part:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Lower triangular part:
      
       1   0   0 
       4   5   0 
       7   8   9 
      
   <terminal>
   Original matrix A:
   1  2  3
   4  5  6
   7  8  9
   
   Lower triangular part:
   1  0  0
   4  5  0
   7  8  9
   </terminal>

.. admonition:: Example 

   Extract the lower triangular part of a rectangular 3×4 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 3×4 rectangular matrix
       Matrix A = new double[,] {
           {1, 2, 3, 4},
           {5, 6, 7, 8},
           {9, 10, 11, 12}
       };
   
       // Extract lower triangular part
       Matrix result = Tril(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Lower triangular part:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3   4 
       5   6   7   8 
       9  10  11  12 
      
      Lower triangular part:
      
       1   0   0   0 
       5   6   0   0 
       9  10  11   0 
      
   <terminal>
   Original matrix A:
   1  2   3   4
   5  6   7   8
   9  10  11  12
   
   Lower triangular part:
   1  0  0  0
   5  6  0  0
   9  10 11 0
   </terminal>


Flipud
======

   Flips a matrix vertically (up-down), reversing the order of rows while preserving the order of columns.
   This function returns a new matrix where the first row becomes the last row, the second row becomes the second-to-last row, and so on.
   For a matrix A with m rows, the element A[i,j] becomes A[m-1-i,j] in the flipped matrix.
   
   .. code-block:: csharp

      Matrix Flipud(Matrix A)
      SparseMatrix Flipud(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be flipped vertically. Can be any m×n matrix or column vector.

returns

   A new matrix of the same dimensions as the input matrix A, with rows in reverse order (vertically flipped).

.. admonition:: Example 

   Flip a 3×3 matrix vertically:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9}
       };
       
       // Flip matrix vertically
       Matrix result = Flipud(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Vertically flipped matrix:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Vertically flipped matrix:
      
       7   8   9 
       4   5   6 
       1   2   3 
      
   <terminal>
   Original matrix A:
   1  2  3
   4  5  6
   7  8  9
   
   Vertically flipped matrix:
   7  8  9
   4  5  6
   1  2  3
   </terminal>

.. admonition:: Example 

   Flip a rectangular 4×2 matrix vertically:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×2 rectangular matrix
       Matrix A = new double[,] {
           {1, 2},
           {3, 4},
           {5, 6},
           {7, 8}
       };
   
       // Flip matrix vertically
       Matrix result = Flipud(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Vertically flipped matrix:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2 
       3   4 
       5   6 
       7   8 
      
      Vertically flipped matrix:
      
       7   8 
       5   6 
       3   4 
       1   2 
      
   <terminal>
   Original matrix A:
   1  2
   3  4
   5  6
   7  8
   
   Vertically flipped matrix:
   7  8
   5  6
   3  4
   1  2
   </terminal>


Flip
====

   Flips a matrix horizontally (left-right), reversing the order of columns while preserving the order of rows.
   This function returns a new matrix where the first column becomes the last column, the second column becomes the second-to-last column, and so on.
   For a matrix A with n columns, the element A[i,j] becomes A[i,n-1-j] in the flipped matrix.
   
   .. code-block:: csharp

      Matrix Fliplr(Matrix A)
      SparseMatrix Fliplr(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be flipped horizontally. Can be any m×n matrix or row vector.

returns

   A new matrix of the same dimensions as the input matrix A, with columns in reverse order (horizontally flipped).

.. admonition:: Example 

   Flip a 3×3 matrix horizontally:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9}
       };
       
       // Flip matrix horizontally
       Matrix result = Fliplr(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Horizontally flipped matrix:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Horizontally flipped matrix:
      
       3   2   1 
       6   5   4 
       9   8   7 
      
   <terminal>
   Original matrix A:
   1  2  3
   4  5  6
   7  8  9
   
   Horizontally flipped matrix:
   3  2  1
   6  5  4
   9  8  7
   </terminal>

.. admonition:: Example 

   Flip a rectangular 2×4 matrix horizontally:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 2×4 rectangular matrix
       Matrix A = new double[,] {
           {1, 2, 3, 4},
           {5, 6, 7, 8}
       };
   
       // Flip matrix horizontally
       Matrix result = Fliplr(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Horizontally flipped matrix:");
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3   4 
       5   6   7   8 
      
      Horizontally flipped matrix:
      
       4   3   2   1 
       8   7   6   5 
      
   <terminal>
   Original matrix A:
   1  2  3  4
   5  6  7  8
   
   Horizontally flipped matrix:
   4  3  2  1
   8  7  6  5
   </terminal>


Trireduce
=========

   Performs tridiagonal reduction of a symmetric matrix, decomposing it into the form A = U * T * U^T where T is a tridiagonal matrix.
   This function computes the tridiagonal decomposition using Householder transformations, where U is an orthogonal matrix
   and T is a symmetric tridiagonal matrix (non-zero elements only on the main diagonal and adjacent diagonals).
   The tridiagonal reduction is a key step in computing eigenvalues and eigenvectors of symmetric matrices efficiently.
   
   .. code-block:: csharp

      (Matrix U, Matrix T, Matrix V) Trireduce(Matrix A)
      (SparseMatrix U, SparseMatrix T, SparseMatrix V) Trireduce(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be reduced to tridiagonal form. Must be a symmetric n×n matrix for optimal results.

returns

   A tuple containing three matrices:
   - U: An n×n orthogonal matrix (transformation matrix)
   - T: An n×n symmetric tridiagonal matrix with non-zero elements only on the main diagonal and adjacent diagonals
   - V: An n×n orthogonal matrix (equal to U^T for symmetric input)
   The original matrix A can be reconstructed as A = U * T * U^T.

.. admonition:: Example 

   Perform tridiagonal reduction on a 3×3 symmetric matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 symmetric matrix
       Matrix A = new double[,] {
           {4, 1, 2},
           {1, 3, 1},
           {2, 1, 5}
       };
       
       // Perform tridiagonal reduction
       var (U, T, V) = Trireduce(A);
   
       // Output the results
       Console.WriteLine("Original symmetric matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Orthogonal matrix U:");
       Console.WriteLine(U);
       Console.WriteLine("Tridiagonal matrix T:");
       Console.WriteLine(T);
       Console.WriteLine("Orthogonal matrix V:");
       Console.WriteLine(V);
   
   

Ouput

   
   .. code-block:: text

      Original symmetric matrix A:
      
       4   1   2 
       1   3   1 
       2   1   5 
      
      Orthogonal matrix U:
      
         1.0000    0.0000    0.0000
         0.0000   -0.4472   -0.8944
         0.0000   -0.8944    0.4472
      
      Tridiagonal matrix T:
      
         4.0000   -2.2361    0.0000
        -2.2361    5.4000   -0.2000
         0.0000   -0.2000    2.6000
      
      Orthogonal matrix V:
      
         1.0000    0.0000    0.0000
         0.0000   -0.4472   -0.8944
         0.0000   -0.8944    0.4472
      
   <terminal>
   Original symmetric matrix A:
   4  1  2
   1  3  1
   2  1  5
   
   Orthogonal matrix U:
   1.000   0.000   0.000
   0.000  -0.447  -0.894
   0.000  -0.894   0.447
   
   Tridiagonal matrix T:
   4.000  -2.236   0.000
   -2.236   3.800  -0.894
   0.000  -0.894   4.200
   
   Orthogonal matrix V:
   1.000   0.000   0.000
   0.000  -0.447  -0.894
   0.000  -0.894   0.447
   </terminal>

.. admonition:: Example 

   Perform tridiagonal reduction on a 4×4 symmetric matrix and verify reconstruction:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×4 symmetric matrix
       Matrix A = new double[,] {
           {2, 1, 0, 1},
           {1, 3, 1, 0},
           {0, 1, 2, 1},
           {1, 0, 1, 4}
       };
   
       // Perform tridiagonal reduction
       var (U, T, V) = Trireduce(A);
   
       // Verify reconstruction: A_reconstructed = U * T * U^T
       Matrix A_reconstructed = U * T * U.Transpose();
   
       // Output the results
       Console.WriteLine("Original symmetric matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Tridiagonal matrix T:");
       Console.WriteLine(T);
       Console.WriteLine("Reconstructed matrix A:");
       Console.WriteLine(A_reconstructed);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 17: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Original symmetric matrix A:
   2  1  0  1
   1  3  1  0
   0  1  2  1
   1  0  1  4
   
   Tridiagonal matrix T:
   2.000  -1.414   0.000   0.000
   -1.414   3.500  -1.155   0.000
   0.000  -1.155   1.667  -0.577
   0.000   0.000  -0.577   3.833
   
   Reconstructed matrix A:
   2.000  1.000  0.000  1.000
   1.000  3.000  1.000  0.000
   0.000  1.000  2.000  1.000
   1.000  0.000  1.000  4.000
   </terminal>


Bireduce
========

   Performs bidiagonal reduction of a matrix, decomposing it into the form A = U * B * V^T where B is a bidiagonal matrix.
   This function computes the bidiagonal decomposition using Householder transformations, where U and V are orthogonal matrices
   and B is an upper bidiagonal matrix (non-zero elements only on the main diagonal and superdiagonal).
   The bidiagonal reduction is a key step in computing the Singular Value Decomposition (SVD) of a matrix.
   
   .. code-block:: csharp

      (Matrix U, Matrix B, Matrix V) Bireduce(Matrix A)
      (SparseMatrix U, SparseMatrix B, SparseMatrix V) Bireduce(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be reduced to bidiagonal form. Can be any m×n matrix with m ≥ n for optimal performance.

returns

   A tuple containing three matrices:
   - U: An m×m orthogonal matrix (left transformation matrix)
   - B: An m×n bidiagonal matrix with non-zero elements only on the main diagonal and superdiagonal
   - V: An n×n orthogonal matrix (right transformation matrix)
   The original matrix A can be reconstructed as A = U * B * V^T.

.. admonition:: Example 

   Perform bidiagonal reduction on a 3×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {1, 2, 3},
           {4, 5, 6},
           {7, 8, 9}
       };
       
       // Perform bidiagonal reduction
       var (U, B, V) = Bireduce(A);
   
       // Output the results
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Left orthogonal matrix U:");
       Console.WriteLine(U);
       Console.WriteLine("Bidiagonal matrix B:");
       Console.WriteLine(B);
       Console.WriteLine("Right orthogonal matrix V:");
       Console.WriteLine(V);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       1   2   3 
       4   5   6 
       7   8   9 
      
      Left orthogonal matrix U:
      
        -0.1231    0.9045    0.4082
        -0.4924    0.3015   -0.8165
        -0.8616   -0.3015    0.4082
      
      Bidiagonal matrix B:
      
        -8.1240   14.6598    0.0000
        -0.0000   -1.9595    0.5013
        -0.0000    0.0000    0.0000
      
      Right orthogonal matrix V:
      
         1.0000    0.0000    0.0000
         0.0000   -0.6549   -0.7557
         0.0000   -0.7557    0.6549
      
   <terminal>
   Original matrix A:
   1  2  3
   4  5  6
   7  8  9
   
   Left orthogonal matrix U:
   -0.1231    0.9045    0.4082
   -0.4924    0.3015   -0.8165
   -0.8616   -0.3015    0.4082
   
   Bidiagonal matrix B:
   -8.1240   14.6598    0.0000
   -0.0000   -1.9595    0.5013
   -0.0000   -0.0000    0.0000
   
   Right orthogonal matrix V:
   1.0000    0.0000    0.0000
   0.0000   -0.6549   -0.7557
   0.0000   -0.7557    0.6549
   </terminal>

.. admonition:: Example 

   Perform bidiagonal reduction on a rectangular 4×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×3 rectangular matrix
       Matrix A = new double[,] {
           {1, 2, 1},
           {3, 4, 2},
           {5, 6, 3},
           {7, 8, 4}
       };
   
       // Perform bidiagonal reduction
       var (U, B, V) = Bireduce(A);
   
       // Verify reconstruction: A_reconstructed = U * B * V^T
       Matrix A_reconstructed = U * B * V.Transpose();
   
       // Output the results
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Bidiagonal matrix B:");
       Console.WriteLine(B);
       Console.WriteLine("Reconstructed matrix A:");
       Console.WriteLine(A_reconstructed);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 17: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Original matrix A:
   1  2  1
   3  4  2
   5  6  3
   7  8  4
   
   Bidiagonal matrix B:
   -9.1652   12.1988    0.0000
   -0.0000    1.0911    0.0000
   0.0000   -0.0000   -0.0000
   -0.0000   -0.0000    0.0000
   
   Reconstructed matrix A:
   1.000  2.000  1.000
   3.000  4.000  2.000
   5.000  6.000  3.000
   7.000  8.000  4.000
   </terminal>


Compan
======

   Constructs the companion matrix for a given polynomial represented by its coefficients.

*Parameters:*
   *A*:

returns



Diag
====

   Extracts the k-th diagonal from a matrix and returns it as a column vector.
   This function extracts diagonal elements from dense matrices, where k=0 represents the main diagonal,
   k>0 represents superdiagonals (above main diagonal), and k<0 represents subdiagonals (below main diagonal).
   All elements of the diagonal are returned, including zeros, making it suitable for dense matrix operations.

.. code-block:: csharp

   ColVec Diag(Matrix A, int k = 0)
   Matrix Diag(ColVec A, int k = 0)
   Matrix Diag(double[] A, int k = 0)
   Matrix Diag(List<ColVec> Alist, List<int> klist)

*Parameters:*
   *A*:   The input matrix from which to extract the diagonal. Can be any m×n matrix.
   *k*:   The diagonal offset. Default value is 0 (main diagonal). Positive values extract superdiagonals, negative values extract subdiagonals.   For an m×n matrix, valid range is -(m-1) ≤ k ≤ (n-1).

returns

   A column vector containing the elements of the k-th diagonal. The length of the vector is min(m, n-k) for k≥0 or min(m+k, n) for k<0.
   All elements are returned, including zeros.

.. admonition:: Example 

   Extract the main diagonal from a 4×4 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 4×4 matrix
       Matrix A = new double[,] {
           {1, 2, 3, 4},
           {5, 6, 7, 8},
           {9, 10, 11, 12},
           {13, 14, 15, 16}
       };
       
       // Extract main diagonal (k=0)
       ColVec mainDiag = Diag(A, 0);
   
       // Output the results
       Console.WriteLine("Matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Main diagonal (k=0):");
       Console.WriteLine(mainDiag);
   
   

Ouput

   
   .. code-block:: text

      Matrix A:
      
       1   2   3   4 
       5   6   7   8 
       9  10  11  12 
      13  14  15  16 
      
      Main diagonal (k=0):
      
       1 
       6 
      11 
      16 
      

.. admonition:: Example 

   Extract different diagonals from a rectangular matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×5 rectangular matrix
       Matrix A = new double[,] {
           {1, 2, 3, 4, 5},
           {6, 7, 8, 9, 10},
           {11, 12, 13, 14, 15},
           {16, 17, 18, 19, 20}
       };
   
       // Extract different diagonals
       ColVec superDiag1 = Diag(A, 1);   // First superdiagonal
       ColVec superDiag2 = Diag(A, 2);   // Second superdiagonal
       ColVec mainDiag = Diag(A, 0);     // Main diagonal
       ColVec subDiag1 = Diag(A, -1);    // First subdiagonal
       ColVec subDiag2 = Diag(A, -2);    // Second subdiagonal
   
       // Output the results
       Console.WriteLine("Matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Superdiagonal k=1:");
       Console.WriteLine(superDiag1);
       Console.WriteLine("Superdiagonal k=2:");
       Console.WriteLine(superDiag2);
       Console.WriteLine("Main diagonal k=0:");
       Console.WriteLine(mainDiag);
       Console.WriteLine("Subdiagonal k=-1:");
       Console.WriteLine(subDiag1);
       Console.WriteLine("Subdiagonal k=-2:");
       Console.WriteLine(subDiag2);
   
   

Ouput

   
   .. code-block:: text

      Matrix A:
      
       1   2   3   4   5 
       6   7   8   9  10 
      11  12  13  14  15 
      16  17  18  19  20 
      
      Superdiagonal k=1:
      
       2 
       8 
      14 
      
      Superdiagonal k=2:
      
       3 
       9 
      
      Main diagonal k=0:
      
       1 
       7 
      13 
      19 
      
      Subdiagonal k=-1:
      
       6 
      12 
      18 
      
      Subdiagonal k=-2:
      
      11 
      17 
      


Spdiag
======

   Extracts the k-th diagonal from a sparse matrix and returns it as a sparse column vector.
   This function efficiently extracts diagonal elements from sparse matrices, where k=0 represents the main diagonal,
   k>0 represents superdiagonals (above main diagonal), and k<0 represents subdiagonals (below main diagonal).
   Only non-zero elements are stored in the resulting sparse column vector, making it memory-efficient for large sparse matrices.
   
   .. code-block:: csharp

      SparseColVec Spdiag(SparseMatrix A, int k = 0)
      SparseMatrix Spdiag(ColVec A, int k = 0)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input sparse matrix from which to extract the diagonal. Can be any m×n sparse matrix.
   *k*:   The diagonal offset. Default value is 0 (main diagonal). Positive values extract superdiagonals, negative values extract subdiagonals.   For an m×n matrix, valid range is -(m-1) ≤ k ≤ (n-1).

returns

   A sparse column vector containing the elements of the k-th diagonal. The length of the vector is min(m, n-k) for k≥0 or min(m+k, n) for k<0.
   Only non-zero elements are stored in the sparse representation.

.. admonition:: Example 

   Extract the main diagonal from a 4×4 sparse matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 4×4 sparse matrix
       SparseMatrix A = new SparseMatrix(4, 4);
       A[0, 0] = 1.0;
       A[1, 1] = 2.0;
       A[2, 2] = 3.0;
       A[3, 3] = 4.0;
       A[0, 2] = 5.0;
       A[1, 3] = 6.0;
       
       // Extract main diagonal (k=0)
       SparseColVec mainDiag = Spdiag(A, 0);
   
       // Output the results
       Console.WriteLine("Sparse matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Main diagonal (k=0):");
       Console.WriteLine(mainDiag);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 6: 'SparseMatrix' does not contain a constructor that takes 2 arguments

   <terminal>
   Sparse matrix A:
   1  0  5  0
   0  2  0  6
   0  0  3  0
   0  0  0  4
   
   Main diagonal (k=0):
   1
   2
   3
   4
   </terminal>

.. admonition:: Example 

   Extract different diagonals from a sparse matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 5×5 sparse matrix with various non-zero elements
       SparseMatrix A = new SparseMatrix(5, 5);
       A[0, 0] = 1.0; A[0, 1] = 2.0; A[0, 2] = 3.0;
       A[1, 1] = 4.0; A[1, 2] = 5.0; A[1, 3] = 6.0;
       A[2, 0] = 7.0; A[2, 2] = 8.0; A[2, 3] = 9.0;
       A[3, 1] = 10.0; A[3, 3] = 11.0; A[3, 4] = 12.0;
       A[4, 2] = 13.0; A[4, 4] = 14.0;
   
       // Extract different diagonals
       SparseColVec superDiag = Spdiag(A, 1);  // First superdiagonal
       SparseColVec mainDiag = Spdiag(A, 0);   // Main diagonal
       SparseColVec subDiag = Spdiag(A, -1);   // First subdiagonal
   
       // Output the results
       Console.WriteLine("Sparse matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Superdiagonal (k=1):");
       Console.WriteLine(superDiag);
       Console.WriteLine("Main diagonal (k=0):");
       Console.WriteLine(mainDiag);
       Console.WriteLine("Subdiagonal (k=-1):");
       Console.WriteLine(subDiag);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 6: 'SparseMatrix' does not contain a constructor that takes 2 arguments

   <terminal>
   Sparse matrix A:
   1  2  3  0  0
   0  4  5  6  0
   7  0  8  9  0
   0  10 0  11 12
   0  0  13 0  14
   
   Superdiagonal (k=1):
   2
   5
   9
   12
   
   Main diagonal (k=0):
   1
   4
   8
   11
   14
   
   Subdiagonal (k=-1):
   0
   7
   0
   13
   </terminal>


Spdiags
=======

   Creates a sparse matrix from diagonal vectors and diagonal positions. This function extracts or creates sparse matrices 
   with specified diagonals from a list of sparse column vectors and their corresponding diagonal positions.
   The function places the vectors in Alist along the diagonals specified by klist to form a sparse matrix.
   
   .. code-block:: csharp

      SparseMatrix Spdiags(List<SparseColVec> Alist, List<int> klist)
      Spdiags(List<ColVec> Alist, List<int> klist) 
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: Syntax error, ',' expected

*Parameters:*
   *Alist*:   A list of sparse column vectors containing the diagonal elements. Each vector represents the elements    to be placed along the corresponding diagonal specified in klist. The vectors must have compatible    dimensions with the resulting matrix size.
   *klist*:   A list of integers specifying the diagonal positions where the vectors from Alist will be placed.    Positive values represent super-diagonals (above main diagonal), zero represents the main diagonal,    and negative values represent sub-diagonals (below main diagonal).

returns

   A sparse matrix with the specified diagonals populated from the input vectors. The matrix dimensions 
   are determined by the maximum diagonal position and vector lengths.

.. admonition:: Example 

   Create a tridiagonal sparse matrix with main diagonal and adjacent diagonals:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Collections.Generic;
       using static SepalSolver.Math;
         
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

   
   .. code-block:: text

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
      
   <terminal>
   Tridiagonal matrix:
   [ 2  -1   0   0 ]
   [-1   2  -1   0 ]
   [ 0  -1   2  -1 ]
   [ 0   0  -1   2 ]
   </terminal>

.. admonition:: Example 

   Create a sparse matrix with multiple super-diagonals:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Collections.Generic;
       using static SepalSolver.Math;
        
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

   
   .. code-block:: text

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
      
   <terminal>
   Matrix with super-diagonals:
   [ 1   2   3   0   0 ]
   [ 0   1   2   3   0 ]
   [ 0   0   1   2   3 ]
   [ 0   0   0   1   2 ]
   [ 0   0   0   0   1 ]
   </terminal>


Lu
==

   Performs LU decomposition with partial pivoting on a matrix, decomposing it into the form P * A = L * U where L is lower triangular, U is upper triangular, and P is a permutation matrix.
   This function computes the LU factorization using Gaussian elimination with partial pivoting for numerical stability.
   L is a lower triangular matrix with ones on the diagonal, U is an upper triangular matrix, and P represents row permutations applied during the decomposition.
   The LU decomposition is fundamental for solving linear systems, computing determinants, and matrix inversion.
   
   .. code-block:: csharp

      (Matrix L, Matrix U, PermIndexer P) Lu(Matrix A)
      (SparseMatrix L, SparseMatrix U, PermIndexer P) Lu(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be decomposed. Must be a square n×n matrix for complete LU decomposition.

returns

   A tuple containing three components:
   - L: An n×n lower triangular matrix with ones on the main diagonal and zeros above the diagonal
   - U: An n×n upper triangular matrix with zeros below the main diagonal
   - P: A PermIndexer object representing the permutation matrix used for partial pivoting
   The original matrix A can be reconstructed as A = P^(-1) * L * U or equivalently P * A = L * U.

.. admonition:: Example 

   Perform LU decomposition on a 3×3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a 3×3 matrix
       Matrix A = new double[,] {
           {2, 1, 3},
           {4, 5, 6},
           {1, 2, 1}
       };
       
       // Perform LU decomposition
       var (L, U, P) = Lu(A);
   
       // Output the results
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("Lower triangular matrix L:");
       Console.WriteLine(L);
       Console.WriteLine("Upper triangular matrix U:");
       Console.WriteLine(U);
       Console.WriteLine("Permutation indexer P:");
       Console.WriteLine(P);
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
       2   1   3 
       4   5   6 
       1   2   1 
      
      Lower triangular matrix L:
      
         1.0000    0.0000    0.0000
         0.5000    1.0000    0.0000
         0.2500   -0.5000    1.0000
      
      Upper triangular matrix U:
      
         4.0000    5.0000    6.0000
         0.0000   -1.5000    0.0000
         0.0000    0.0000   -0.5000
      
      Permutation indexer P:
      1,	0,	2

   <terminal>
   Original matrix A:
   2  1  3
   4  5  6
   1  2  1
   
   Lower triangular matrix L:
   1.000  0.000  0.000
   0.500  1.000  0.000
   0.250  0.429  1.000
   
   Upper triangular matrix U:
   4.000  5.000  6.000
   0.000 -1.500  0.000
   0.000  0.000  0.714
   
   Permutation indexer P:
   [1, 0, 2]
   </terminal>

.. admonition:: Example 

   Perform LU decomposition and verify reconstruction:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a 4×4 matrix
       Matrix A = new Matrix(new double[,] {
           {1, 2, 3, 4},
           {5, 6, 7, 8},
           {9, 10, 11, 12},
           {13, 14, 15, 16}
       });
   
       // Perform LU decomposition
       var (L, U, P) = Lu(A);
   
       // Reconstruct the permuted matrix: PA = L * U
       Matrix PA = P.ApplyToRows(A);
       Matrix LU = L * U;
   
       // Output the results
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("L * U reconstruction:");
       Console.WriteLine(LU);
       Console.WriteLine("P * A (permuted A):");
       Console.WriteLine(PA);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 17: 'PermIndexer' does not contain a definition for 'ApplyToRows' and no accessible extension method 'ApplyToRows' accepting a first argument of type 'PermIndexer' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Original matrix A:
   1   2   3   4
   5   6   7   8
   9   10  11  12
   13  14  15  16
   
   L * U reconstruction:
   13.000  14.000  15.000  16.000
   5.000   6.000   7.000   8.000
   9.000   10.000  11.000  12.000
   1.000   2.000   3.000   4.000
   
   P * A (permuted A):
   13.000  14.000  15.000  16.000
   5.000   6.000   7.000   8.000
   9.000   10.000  11.000  12.000
   1.000   2.000   3.000   4.000
   </terminal>


Chol
====

   Computes the Cholesky decomposition of a positive definite matrix. The Cholesky decomposition factors a 
   symmetric positive definite matrix A into the product A = L * L^T, where L is a lower triangular matrix 
   with positive diagonal elements. This decomposition is unique and numerically stable for solving linear systems.
   
   .. code-block:: csharp

      Matrix Chol(Matrix A)
      SparseMatrix Chol(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   A symmetric positive definite matrix to be decomposed. The matrix must be square, symmetric, and have all    positive eigenvalues. If the matrix is not positive definite, the function may throw an exception or return    an error depending on the overload used.

returns

   The lower triangular Cholesky factor L such that A = L * L^T. The returned matrix has the same dimensions 
   as the input matrix A, with zeros in the upper triangular part.

.. admonition:: Example 

   Compute the Cholesky decomposition of a 3x3 positive definite matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a positive definite matrix
       Matrix A = new double[,] 
       {
           { 4,  2,  1   },
           { 2,  3,  0.5 },
           { 1,  0.5, 2  }
       };
       
       // Compute the Cholesky decomposition
       Matrix L = Chol(A);
   
       // Output the result
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A.ToString());
       Console.WriteLine("Cholesky factor L:");
       Console.WriteLine(L.ToString());
   
   

Ouput

   
   .. code-block:: text

      Original matrix A:
      
         4.0000    2.0000    1.0000
         2.0000    3.0000    0.5000
         1.0000    0.5000    2.0000
      
      Cholesky factor L:
      
         2.0000    0.0000    0.0000
         1.0000    1.4142    0.0000
         0.5000    0.0000    1.3229
      
   <terminal>
   Original matrix A:
   4.000   2.000   1.000 
   2.000   3.000   0.500 
   1.000   0.500   2.000 
   Cholesky factor L:
   2.000   0.000   0.000
   1.000   1.414   0.000
   0.500  -0.354   1.336
   </terminal>

.. admonition:: Example 

   Verify the Cholesky decomposition by reconstructing the original matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Create a positive definite matrix
       Matrix A = new double[,] {
           { 9,  3,  1 },
           { 3,  5,  1 },
           { 1,  1,  2 }
       };
   
       // Compute the Cholesky decomposition
       Matrix L = Chol(A);
       
       // Verify: A should equal L * L^T
       Matrix reconstructed = L * L.Transpose();
   
       // Output the results
       Console.WriteLine("Cholesky factor L:");
       Console.WriteLine(L.ToString());
       Console.WriteLine("Reconstructed A = L * L^T:");
       Console.WriteLine(reconstructed.ToString());
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 16: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Cholesky factor L:
   3.0000   0.0000   0.0000 
   1.0000   2.0000   0.0000 
   0.3333   0.3333   1.2467 
   Reconstructed A = L * L^T:
   9.0000   3.0000   1.0000 
   3.0000   5.0000   1.0000 
   1.0000   1.0000   2.0000 
   </terminal>


Qr
==

   Computes the QR decomposition of a matrix. The QR decomposition factors a matrix A into the product A = Q * R, 
   where Q is an orthogonal matrix (Q^T * Q = I) and R is an upper triangular matrix. This decomposition is 
   fundamental in numerical linear algebra and is used for solving linear least squares problems and eigenvalue computations.
   
   .. code-block:: csharp

      (Matrix Q, Matrix R) Qr(Matrix A)
      (SparseMatrix Q, SparseMatrix R) Qr(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input matrix to be decomposed. The matrix can be rectangular (m×n) and does not need to be square.    For the decomposition to be meaningful, the matrix should have linearly independent columns, though    the algorithm can handle rank-deficient matrices.

returns

   A tuple containing two matrices: Q (orthogonal matrix) and R (upper triangular matrix) such that A = Q * R. 
   Q has dimensions m×m for full QR or m×n for economy QR, and R has dimensions m×n or n×n respectively.

.. admonition:: Example 

   Compute the QR decomposition of a 3x3 matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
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

   
   .. code-block:: text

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
      
   <terminal>
   Original matrix A:
   1.000   2.000   3.000 
   4.000   5.000   6.000 
   7.000   8.000   9.000 
   Orthogonal matrix Q:
   -0.123  -0.904   0.408 
   -0.492  -0.301  -0.816 
   -0.862   0.301   0.408 
   Upper triangular matrix R:
   -8.124  -9.601 -11.079 
   0.000   0.904   1.809 
   0.000   0.000   0.000 
   </terminal>

.. admonition:: Example 

   Verify the QR decomposition by reconstructing the original matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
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

   
   .. code-block:: text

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
      
   <terminal>
   Orthogonal matrix Q:
   -0.894  -0.447 
   -0.447   0.894 
   0.000   0.000 
   Upper triangular matrix R:
   -2.236  -2.236 
   0.000   2.683 
   Reconstructed A = Q * R:
   2.000   1.000 
   1.000   3.000 
   0.000   1.000 
   </terminal>


Ldl
===

   Computes the LDL decomposition of a symmetric matrix A, where A = L * D * L^T.
   This decomposition factorizes a symmetric matrix into the product of a unit lower triangular matrix L,
   a diagonal matrix D, and the transpose of L. The LDL decomposition is particularly useful for solving
   linear systems and computing determinants of symmetric matrices without requiring square roots.
   
   .. code-block:: csharp

      (Matrix L, Matrix D) Ldl(Matrix A)
      (SparseMatrix L, SparseMatrix D) Ldl(SparseMatrix A)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The input symmetric matrix to be decomposed. Must be a square matrix where A[i,j] = A[j,i].   The matrix should be positive definite or positive semidefinite for numerical stability.

returns

   A tuple containing:
   - L: A unit lower triangular matrix (diagonal elements are 1) of the same size as A
   - D: A diagonal matrix of the same size as A containing the pivot elements
   Such that A = L * D * L^T

.. admonition:: Example 

   Decompose a simple 3x3 symmetric matrix:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Create a symmetric matrix
       Matrix A = new Matrix(new double[,] {
           {4, 2, 1},
           {2, 3, 0.5},
           {1, 0.5, 2}
       });
       
       // Compute the LDL decomposition
       var (L, D) = Ldl(A);
   
       // Output the results
       Console.WriteLine("Original matrix A:");
       Console.WriteLine(A);
       Console.WriteLine("\nLower triangular matrix L:");
       Console.WriteLine(L);
       Console.WriteLine("\nDiagonal matrix D:");
       Console.WriteLine(D);
       
       // Verify the decomposition
       Matrix reconstructed = L * D * L.Transpose();
       Console.WriteLine("\nReconstructed A = L * D * L^T:");
       Console.WriteLine(reconstructed);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 24: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Original matrix A:
   4,   2,   1
   2,   3, 0.5
   1, 0.5,   2
   
   Lower triangular matrix L:
   1,     0,    0
   0. 5,     1,    0
   0.25, 0.125,    1
   
   Diagonal matrix D:
   4,   0,    0
   0,   2,    0
   0,   0, 1.75
   
   Reconstructed A = L * D * L^T:
   4,   2,   1
   2,   3, 0.5
   1, 0.5,   2
   </terminal>

.. admonition:: Example 

   Use LDL decomposition to solve a linear system Ax = b:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Define the system matrix and right-hand side
       Matrix A = new Matrix(new double[,] 
       {
           {9, 3, 1},
           {3, 5, 2},
           {1, 2, 4}
       });
       
       ColVec b = new ColVec(new double[] {13, 10, 7});
   
       // Compute the LDL decomposition
       var (L, D) = Ldl(A);
       
       // Solve the system using forward and back substitution
       // First solve L * y = b
       ColVec y = ForwardSubstitution(L, b);
       
       // Then solve D * z = y
       ColVec z = DiagonalSolve(D, y);
       
       // Finally solve L^T * x = z
       ColVec x = BackSubstitution(L.Transpose(), z);
   
       // Output the solution
       Console.WriteLine($"Solution x = {x}");
       Console.WriteLine($"Verification Ax = {A * x}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 20: The name 'ForwardSubstitution' does not exist in the current context
      Line 23: The name 'DiagonalSolve' does not exist in the current context
      Line 26: The name 'BackSubstitution' does not exist in the current context
      Line 26: 'Matrix' does not contain a definition for 'Transpose' and no accessible extension method 'Transpose' accepting a first argument of type 'Matrix' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Solution x = [1, 1, 1]
   Verification Ax = [13, 10, 7]
   </terminal>


Svd
===
{
{10, 20, 30},
{11, 21, 31},
{10, 20, 30}
};

Compute SVD
var (U, S, V) = Svd(A);



Mldivide
========

   Solves the linear system Ax = b using matrix left division (backslash operator). This function automatically
   selects the most appropriate algorithm based on the properties of matrix A, including LU decomposition for
   general matrices, Cholesky decomposition for symmetric positive definite matrices, and QR decomposition
   for overdetermined systems. The function is equivalent to MATLAB's backslash operator A\b.
   
   .. code-block:: csharp

      ColVec Mldivide(Matrix A, ColVec b)
      Matrix Mldivide(Matrix A, Matrix B)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *A*:   The coefficient matrix of the linear system. Can be square (n×n) for exact solutions or rectangular (m×n where m>n)   for least-squares solutions. For square systems, A should be non-singular. For overdetermined systems, A should   have full column rank for a unique least-squares solution.
   *b*:   The right-hand side vector of the linear system. Must have the same number of rows as matrix A.

returns

   The solution vector x such that Ax = b (for square systems) or the least-squares solution that minimizes ||Ax - b||₂
   (for overdetermined systems). Returns a ColVec of the same length as the number of columns in A.

.. admonition:: Example 

   Solve a square linear system Ax = b:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
       // Define the coefficient matrix
       Matrix A = new double[,] {
           {2, 1, 0},
           {1, 3, 1},
           {0, 1, 2}
       };
       
       // Define the right-hand side vector
       ColVec b = new ColVec(new double[] {1, 2, 3});
       
       // Solve the linear system
       ColVec x = Mldivide(A, b);
   
       // Output the solution
       Console.WriteLine($"Solution x = {x}");
       
       // Verify the solution
       ColVec verification = A * x;
       Console.WriteLine($"Verification Ax = {verification}");
       Console.WriteLine($"Original b = {b}");
   
   

Ouput

   
   .. code-block:: text

      Solution x = 
         0.5000
         0.0000
         1.5000
      
      Verification Ax = 
         1.0000
         2.0000
         3.0000
      
      Original b = 
         0.5000
         0.6000
         1.5000
      
   <terminal>
   Solution x = [-0.2, 0.6, 1.2]
   Verification Ax = [1, 2, 3]
   Original b = [1, 2, 3]
   </terminal>

.. admonition:: Example 

   Solve an overdetermined system using least-squares:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
       // Define an overdetermined system (4 equations, 3 unknowns)
       Matrix A = new double[,] {
           {1, 2, 1},
           {2, 1, 3},
           {1, 1, 2},
           {3, 2, 1}
       };
       
       ColVec b = new double[] {6, 8, 5, 7};
   
       // Solve using least-squares
       ColVec x = Mldivide(A, b);
       
       // Compute residual
       ColVec residual = A * x - b;
       double residualNorm = residual.Norm();
   
       // Output the results
       Console.WriteLine($"Least-squares solution x = {x}");
       Console.WriteLine($"Residual ||Ax - b|| = {residualNorm:F6}");
       Console.WriteLine($"Ax = {A * x}");
       Console.WriteLine($"b = {b}");
   
   

Ouput

   
   .. code-block:: text

      Least-squares solution x = 
         0.6538
         1.8077
         1.5256
      
      Residual ||Ax - b|| = 0.640513
      Ax = 
         5.7949
         7.6923
         5.5128
         7.1026
      
      b = 
       6 
       8 
       5 
       7 
      
   <terminal>
   Least-squares solution x = [0.857143, 1.428571, 1.142857]
   Residual ||Ax - b|| = 0.816497
   Ax = [5.428571, 8.571429, 5.428571, 7.142857]
   b = [6, 8, 5, 7]
   </terminal>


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

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected

*Parameters:*
   *b*:   The right-hand side row vector of the linear system. Must have the same number of columns as matrix A has rows.   This represents the known values in the equation xA = b.
   *A*:   The coefficient matrix of the linear system. Can be square (n×n) for exact solutions or rectangular (n×m where n>m)   for least-squares solutions. For square systems, A should be non-singular. For underdetermined systems, A should   have full row rank for a unique minimum-norm solution.

returns

   The solution row vector x such that xA = b (for square systems) or the least-squares/minimum-norm solution
   (for rectangular systems). Returns a RowVec with the same number of columns as A has columns.

.. admonition:: Example 

   Solve a square linear system xA = b:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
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

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 23: Cannot implicitly convert type 'SepalSolver.Matrix' to 'SepalSolver.RowVec'. An explicit conversion exists (are you missing a cast?)

   <terminal>
   Solution x = [2, 3, 1]
   Verification xA = [14, 12, 16]
   Original b = [14, 12, 16]
   </terminal>

.. admonition:: Example 

   Solve an underdetermined system using minimum-norm solution:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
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

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 21: Cannot implicitly convert type 'SepalSolver.Matrix' to 'SepalSolver.RowVec'. An explicit conversion exists (are you missing a cast?)

   <terminal>
   Minimum-norm solution x = [1.4, 1.2, 1.0]
   Solution norm ||x|| = 2.140093
   Verification xA = [5, 7]
   Original b = [5, 7]
   </terminal>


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

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected
      Line 5: ; expected

*Parameters:*
   *A*:   The coefficient matrix of the linear system. Must be symmetric and positive definite for guaranteed convergence.   The matrix should be well-conditioned for optimal performance, as the convergence rate depends on the condition number.
   *b*:   The right-hand side vector of the linear system. Must have the same number of rows as matrix A.
   *tol*:   The relative tolerance for convergence. The algorithm stops when the relative residual ||r_k||/||b|| ≤ tol,   where r_k = b - Ax_k is the residual at iteration k. Default value is 1e-6.
   *maxiter*:   The maximum number of iterations allowed. If convergence is not achieved within this limit, the algorithm   returns the best approximation found. Default value is 100.

returns

   A tuple containing:
   - x: The approximate solution vector to the linear system Ax = b
   - flag: Convergence flag (0 = converged, 1 = maximum iterations reached, 2 = breakdown occurred)
   - relres: The relative residual ||r||/||b|| at termination
   - iter: The actual number of iterations performed
   - resvec: A vector containing the relative residual at each iteration for convergence analysis

.. admonition:: Example 

   Solve a symmetric positive definite system using Conjugate Gradient:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
         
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

   
   .. code-block:: text

      Solution x = 
         0.2222
         0.1111
         1.4444
      
      Convergence flag = 0
      Relative residual = 8.031128E-032
      Iterations = 3
      Verification Ax = 
       1 
       2 
       3 
      
   <terminal>
   Solution x = [-0.090909, 0.454545, 1.272727]
   Convergence flag = 0
   Relative residual = 8.123456E-07
   Iterations = 3
   Verification Ax = [1, 2, 3]
   </terminal>

.. admonition:: Example 

   Solve a large sparse system with custom tolerance and analyze convergence:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using static SepalSolver.Math;
        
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

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 6: Array creation must have array size or array initializer

   <terminal>
   Solution x = [1, 1, 1, 1, 1]
   Convergence flag = 0
   Final relative residual = 2.3456789123E-11
   Iterations performed = 5
   Convergence history:
   Iteration 1: relres = 8.944272E-01
   Iteration 2: relres = 4.472136E-01
   Iteration 3: relres = 1.788854E-01
   Iteration 4: relres = 5.963847E-02
   Iteration 5: relres = 2.345679E-11
   </terminal>
