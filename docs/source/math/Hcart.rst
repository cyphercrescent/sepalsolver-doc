

Hcart
=====

   Horizontally concatenates a scalar with a row vector. Also concatenates a matrix with a matrix. The two matrices must have equal row count.
   This method concatenate a scalar value to a vector or matrix to a matrix and other combination returning a new vector or matrix with an additional leading element.
   
   .. code-block:: csharp

      RowVec Hcart(double a, RowVec B)
      RowVec Hcart(RowVec A, double b)
      RowVec Hcart(RowVec A, RowVec B
      RowVec Hcart(RowVec A, params RowVec[] RowVecs)
      Matrix Hcart(Matrix A, Matrix B)
      Matrix Hcart(Matrix A, params Matrix[] Matrices)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: Syntax error, ',' expected
      Line 4: Syntax error, ',' expected
      Line 4: Type expected
      Line 4: ) expected
      Line 4: Identifier expected
      Line 4: Syntax error, ',' expected
      Line 4: ; expected
      Line 5: ; expected
      Line 6: ; expected

*Parameters:*
   *a, b*:   The scalar value to prepend.
   *A, B*:   The input array (row or column vector) or matrix to which a will be prepended.

returns

   A vector or matrix consisting of concatenated values.

.. admonition:: Example 

   Concatenate the value 1.0 to a row vector:
   
   .. code-block:: csharp

       // Create a row vector
       RowVec B = new double[] { 2.0, 3.0, 4.0 };
       
       // Concatenate the scaler value and the vector together.
       RowVec result = Hcart(1.0, B);
       
       // Output the result
       console.writeline($"The concatenated matrix is: {rows}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context
      Line 8: The name 'rows' does not exist in the current context

.. admonition:: Example 

   Horizontally concatenate two 2x2 matrices:
   
   .. code-block:: csharp

       // Create a 2 by 2 matrix
       Matrix A = new double[,] {
           { 1, 2 },
           { 3, 4 }
       };
       
       // Create a 2 by 2 matrix
       Matrix B = new double[,] {
           { 5, 6 },
           { 7, 8 }
       };
       Concatenate the two matrix together
       Matrix result = Hcart(A, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 13: ; expected
      Line 13: ; expected
      Line 14: ; expected
