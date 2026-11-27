

Vcart
=====

   Vertically concatenates a scalar with a column vector or concatenates a matrix with a matrix. The two matrices must equal column count.
   concatenate a scalar value to a vector or matrix to a matrix and other combination returning a new vector or matrix with an additional leading element. 

.. code-block:: csharp

   ColVec Vcart(double a, ColVec B)
   ColVec Vcart(ColVec A, double b)
   ColVec Vcart(ColVec A, ColVec B)
   ColVec Vcart(ColVec A, params ColVec[] ColVecs)
   Matrix Vcart(Matrix A, Matrix B)
   Matrix Vcart(Matrix A, params Matrix[] Matrices)

*Parameters:*
   *a, b*:   The scalar value to be placed at the top or below of the resulting vector.
   *A, B*:   The input column vector or matrix whose elements will appear before or after a.

returns

   A vector or matrix consisting of a followed by the entries of B.

.. admonition:: Example 

   Prepend a scalar to a column vector:
   
   .. code-block:: csharp

       // Create a vector
       ColVec B = new double[] { 2.0, 3.0, 4.0 };
       
       // Concatenate the scalar value and the vector together
       ColVec result = Vcart(1.0, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context

.. admonition:: Example 

   Vertically concatenate two 2x2 matrices:
   
   .. code-block:: csharp

       // Create 2 by 2 matrix
       Matrix A = new Matrix(new double[,] {
           { 1, 2 },
           { 3, 4 }
       });
       // Create 2 by 2 matrix
       Matrix B = new Matrix(new double[,] {
           { 5, 6 },
           { 7, 8 }
       });
   
       //Concatenate the two matrices
       Matrix result = Vcart(A, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 17: The name 'console' does not exist in the current context
