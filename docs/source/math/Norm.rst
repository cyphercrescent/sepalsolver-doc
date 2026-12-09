Norm
====

Computes the norm of a matrix or vector, or the norm of each row or column of a matrix.
This method returns the p-norm of its input, where p is given by the argument n (the default is 2).
The Norm overloads return a single value for a whole matrix or vector, RowNorm returns one value per row of a matrix, and ColNorm returns one value per column of a matrix.

.. code-block:: csharp

   double Norm(Matrix x, double n = 2)
   double Norm(ColVec x, double n = 2)
   double Norm(RowVec x, double n = 2)
   ColVec RowNorm(Matrix x, double n = 2)
   RowVec ColNorm(Matrix x, double n = 2)

**Parameters:**

* ``x``: The matrix or vector whose norm is to be computed.
* ``n``: The order of the norm. The default value is 2 (the Euclidean norm).
  For RowNorm and ColNorm, this order is applied to each row or column treated as a vector.

**Returns:**

The result depends on the method:
* Norm: a double containing the norm of the matrix or vector.
* RowNorm: a ColVec with one entry per row of x, where entry i is the norm of row i.
* ColNorm: a RowVec with one entry per column of x, where entry j is the norm of column j.

.. admonition:: Example

   Compute the norm of a vector:
   
   .. code-block:: csharp
   
      // Create a vector
      ColVec v = [3, 4];
      
      // Compute the 2-norm (default)
      double n2 = Norm(v);     
      
      // Compute the 1-norm
      double n1 = Norm(v, 1);   
      
      // Output the results
      Console.WriteLine($"2-norm = {n2}, 1-norm = {n1}");
   
   

Ouput

   
   .. code-block::
   
      2-norm = 5, 1-norm = 7
   
.. admonition:: Example

   Compute the norm of each row and each column of a matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{3, 0}, {4, 5}};
      
      // Norm of each row
      ColVec rowN = RowNorm(A);   
      
      // Norm of each column
      RowVec colN = ColNorm(A);  
      
      // Output the results
      Console.WriteLine($"Row norms: {rowN}");
      Console.WriteLine($"Column norms: {colN}");
   
   

Ouput

   
   .. code-block::
   
      Row norms: 
         3.0000
         6.4031
      
      Column norms: 
       5   5 
      
