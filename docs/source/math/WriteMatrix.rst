

WriteMatrix
===========

   Writes a two-dimensional matrix of integers to a file.
   This method serializes the matrix in space-separated format, with each row written on a new line in the target file.

.. code-block:: csharp

   void WriteMatrix(Matrix A, string filename)

*Parameters:*
   *A*:   The matrix object to be written to the file.
   *filename*:   The path to the output file where the matrix will be saved.

returns

   This method does not return a value (being a void method)

.. admonition:: Example 

   Write a matrix to a file named "matrixA.txt":
   
   .. code-block:: csharp

       // import libraries 
       using System;
       using static SepalSolver.Math;
         
       string path = "matrixA.txt";
   
       // Create a matrix
       Matrix A = new double[,]{{12, 18, 3}, {15, 25, 30}};
   
       // Write to file
       WriteMatrix(A, path);
