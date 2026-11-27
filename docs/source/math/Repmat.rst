

Repmat
======

   Replicates a scalar value across a one-dimensional array or two-dimensional matrix of specified size.
   This method returns a vector of size M or matrix of size M x N in which every element is initialized to the scalar value <c>A</c>.
   
   .. code-block:: csharp

      double[] Repmat(double A, int M)
      double[,] Repmat(double A, int M, int N)
      double[,] Repmat(double A, int[] S)
      Matrix Repmat(Matrix A, int M, int N)
      Matrix Repmat(Matrix A, int[] S)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected
      Line 5: ; expected

*Parameters:*
   *A*:   The scalar value or matrix to replicate.
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   A matrix of dimensions M x N where all values are equal to A.

.. admonition:: Example 

   Create a 2x4 matrix filled with the value 3.14:
   
   .. code-block:: csharp

       // Replicate all elements of a matrix same.
       Matrix replicated = Repmat(pi, 2, 4);
   
       // Display matrix
       Console.WriteLine(replicated);
       
   
   

Ouput

   
   .. code-block:: text

         3.1416    3.1416    3.1416    3.1416
         3.1416    3.1416    3.1416    3.1416
      
