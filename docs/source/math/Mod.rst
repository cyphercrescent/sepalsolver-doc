Mod
===

Computes the remainder of a division for integers, real numbers, vectors, and matrices.
This method returns x % d using the C# remainder operator, applied element by element for vectors and matrices.
For the vector and matrix overloads, a scalar can be combined with a collection (either as the dividend or the divisor),
two collections of the same size can be combined element by element,
and a vector can be combined with a matrix by applying it to each column (ColVec) or each row (RowVec) of the matrix.

.. code-block:: csharp

   int Mod(int x, int d)
   int[] Mod(int[] x, int d)
   double Mod(double x, double d)
   double[] Mod(double[] x, double d)
   ColVec Mod(ColVec x, double d)
   ColVec Mod(double x, ColVec d)
   RowVec Mod(RowVec x, double d)
   RowVec Mod(double x, RowVec d)
   Matrix Mod(Matrix x, double d)
   Matrix Mod(double x, Matrix d)
   ColVec Mod(ColVec x, ColVec d)
   RowVec Mod(RowVec x, RowVec d)
   Matrix Mod(Matrix x, ColVec d)
   Matrix Mod(ColVec x, Matrix d)
   Matrix Mod(Matrix x, RowVec d)
   Matrix Mod(RowVec x, Matrix d)
   Matrix Mod(Matrix x, Matrix d)

**Parameters:**

* ``x``: The dividend. This is a scalar, an array, a vector, or a matrix, depending on the overload.
* ``d``: The divisor. This is a scalar, a vector, or a matrix, depending on the overload.
  When both x and d are collections, their sizes must be compatible (see the returns section).

**Returns:**

The result depends on the overload:
* int, double: the remainder of x divided by d.
* int[], double[], ColVec, RowVec, Matrix (with a scalar): a collection of the same type and size as the collection input, where each element is the remainder computed with the scalar.
* ColVec, RowVec, Matrix (with two collections of the same type): a collection of the same size, where each element is x[i] % d[i]. An exception is thrown if the sizes differ.
* Matrix (with a Matrix and a ColVec): each column of the matrix is combined element by element with the ColVec.
* Matrix (with a Matrix and a RowVec): each row of the matrix is combined element by element with the RowVec.
The sign of a nonzero result follows the sign of the dividend x (for example, Mod(-7, 3) is -1).

.. admonition:: Example

   Compute the remainder of a division of two numbers:
   
   .. code-block:: csharp
   
      // Remainder of integers
      int a = Mod(7, 3);        
      
      // Remainder of real numbers
      double b = Mod(5.5, 2.0); 
      
      // Output the results
      Console.WriteLine($"7 mod 3 = {a}, 5.5 mod 2 = {b}");
   
   

Ouput

   
   .. code-block::
   
      7 mod 3 = 1, 5.5 mod 2 = 1.5
   
.. admonition:: Example

   Compute the remainder of every element of a vector:
   
   .. code-block:: csharp
   
      // Create a vector
      ColVec C = [5, 8, 11, 14];
      
      // Remainder of each element divided by 4
      ColVec R = Mod(C, 4); 
      
      // Output the result
      Console.WriteLine($"The remainders are: {R}");
   
   

Ouput

   
   .. code-block::
   
      The remainders are: 
       1 
       0 
       3 
       2 
      
.. admonition:: Example

   Compute the remainder of two vectors element by element:
   
   .. code-block:: csharp
   
      // Create the vectors
      RowVec x = [10, 11, 12];
      RowVec d = [3, 4, 5];
      
      // Element-wise remainder
      RowVec R = Mod(x, d);  
      
      // Output the result
      Console.WriteLine($"The remainders are: {R}");
   
   

Ouput

   
   .. code-block::
   
      The remainders are: 
       1   3   2 
      
.. admonition:: Example

   Compute the remainder of each row of a matrix with a row vector:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix X = new double[,]{{5, 6, 7}, {8, 9, 10}};
      
      // Create the divisors
      RowVec d = [2, 3, 4];
      
      // Each row of X is combined with d
      Matrix R = Mod(X, d);   
      
      // Output the result
      Console.WriteLine($"The remainders are: {R}");
   
   

Ouput

   
   .. code-block::
   
      The remainders are: 
       1   0   3 
       0   0   2 
      
