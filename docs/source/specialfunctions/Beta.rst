Beta
====

Computes the beta function for real numbers, complex numbers, arrays, vectors, and matrices.
This method returns B(a, b) = Γ(a)Γ(b) / Γ(a + b), evaluated as exp(lnΓ(a) + lnΓ(b) - lnΓ(a + b)) for numerical stability, and applies it element by element for arrays, vectors, and matrices.
A scalar can be combined with a collection, two collections of the same type can be combined element by element,
and a vector can be combined with a matrix by applying it to each row (RowVec) or each column (ColVec) of the matrix.

.. code-block:: csharp

   double Beta(double a, double b)
   Complex Beta(Complex a, Complex b)
   double[] Beta(double[] a, double b)
   double[] Beta(double a, double[] b)
   ColVec Beta(double a, ColVec b)
   ColVec Beta(ColVec a, double b)
   RowVec Beta(double a, RowVec b)
   RowVec Beta(RowVec a, double b)
   double[] Beta(double[] a, double[] b)
   ColVec Beta(ColVec a, ColVec b)
   RowVec Beta(RowVec a, RowVec b)
   Matrix Beta(Matrix a, Matrix b)
   Matrix Beta(RowVec a, Matrix b)
   Matrix Beta(Matrix a, RowVec b)
   Matrix Beta(ColVec a, Matrix b)
   Matrix Beta(Matrix a, ColVec b)

**Parameters:**

* ``a``: The first argument of the beta function. This is a scalar, an array, a vector, or a matrix, depending on the overload.
* ``b``: The second argument of the beta function. This is a scalar, an array, a vector, or a matrix, depending on the overload.
  When both a and b are collections, their sizes must be compatible (see the returns section).

**Returns:**

The result depends on the overload:
* double, Complex: the value of B(a, b).
* double[], ColVec, RowVec (with a scalar): a collection of the same type and size as the collection input, where each element is the beta function evaluated with the scalar.
* double[], ColVec, RowVec (with two collections of the same type): a collection where each element is B(a[i], b[i]).
* Matrix (with two matrices): a matrix of the same size, where each element is B(a[i,j], b[i,j]). An exception is thrown if the sizes differ.
* Matrix (with a Matrix and a RowVec): the RowVec is repeated for every row of the matrix, and the beta function is applied element by element.
* Matrix (with a Matrix and a ColVec): the ColVec is repeated for every column of the matrix, and the beta function is applied element by element.

.. admonition:: Example

   Compute the beta function of two numbers:
   
   .. code-block:: csharp
   
      // Beta function of real numbers
      double a = Beta(2, 3);       // 1/12 = 0.0833...
      double b = Beta(0.5, 0.5);   // π = 3.1416...
      
      // Output the results
      Console.WriteLine($"B(2,3) = {a}, B(0.5,0.5) = {b}");
   
   

Ouput

   
   .. code-block::
   
      B(2,3) = 0.08333333333333322, B(0.5,0.5) = 3.141592653590063
   
.. admonition:: Example

   Compute the beta function of every element of a vector:
   
   .. code-block:: csharp
   
      // Create a vector
      ColVec a = [1, 2, 3];
      
      // B(1,2), B(2,2), B(3,2)
      ColVec R = Beta(a, 2);   // [0.5, 0.1667, 0.0833]
      
      // Output the result
      Console.WriteLine($"The beta values are: {R}");
   
   

Ouput

   
   .. code-block::
   
      The beta values are: 
         0.5000
         0.1667
         0.0833
      
.. admonition:: Example

   Compute the beta function of two arrays element by element:
   
   .. code-block:: csharp
   
      // Create the arrays
      double[] a = { 1, 2, 3 };
      double[] b = { 1, 2, 3 };
      
      // B(1,1), B(2,2), B(3,3)
      double[] R = Beta(a, b);   // [1, 0.1667, 0.0333]
      
      // Output the result
      Console.WriteLine(string.Join(", ", R));
   
   

Ouput

   
   .. code-block::
   
      1.0000000000000004, 0.16666666666666657, 0.03333333333333333
   
.. admonition:: Example

   Combine a column vector with a matrix:
   
   .. code-block:: csharp
   
      // Create a column vector and a matrix
      ColVec a = [1, 2];
      Matrix B = new double[,]{{1, 2}, {3, 4}};
      
      // Row i of the result uses a[i] as the first argument
      Matrix R = Beta(a, B);   
      
      // Output the result
      Console.WriteLine($"The beta values are: {R}");
   
   

Ouput

   
   .. code-block::
   
      The beta values are: 
         1.0000    0.5000
         0.0833    0.0500
      
