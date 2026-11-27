

Arrayfun
========

   Applies a scalar function to each element of a column vector or row vector or matrix.
   This method maps a user-defined function across every element in the input array or matrix and produces a transformed array or matrix of the same size.

.. code-block:: csharp

   ColVec Arrayfun(Func<double, double> fun, ColVec X)
   ColVec Arrayfun(Func<double, double, double> fun, ColVec X, ColVec Y)
   RowVec Arrayfun(Func<double, double> fun, RowVec X)
   RowVec Arrayfun(Func<double, double, double> fun, RowVec X, RowVec Y)
   Matrix Arrayfun(Func<double, double> fun, Matrix X)
   Matrix Arrayfun(Func<double, double, double> fun, Matrix X, Matrix Y)

*Parameters:*
   *fun*:   A unary function that defines how each element should be transformed.
   *X*:   The input column vector or row vector or matrix whose elements will be transformed.
   *Y*:   The second column vector or row vector or matrix of input values.

returns

   A new array or matrix with each element equal to function of inputed values where variable x is the corresponding element in variable X.

.. admonition:: Example 

   Apply the square root function to a column vector:
   
   .. code-block:: csharp

       // Create column vector
       ColVec vec = new double[] { 1.0, 9.0, 16 64.0 };
   
       // Apply transformation
       ColVec result = Arrayfun(Sqrt, vec);
   
       // Display result
       for (int i = 0; i < result.Rows; i++)
           Console.WriteLine(result[i, 0]);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 2: Syntax error, ',' expected
