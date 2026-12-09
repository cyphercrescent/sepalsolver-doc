Prod
====

Computes the product of the elements of a matrix, a vector, or a range of a matrix.
This method multiplies the selected elements together and returns the result; for the Matrix overload, the dim argument selects whether the product is taken over all elements or along a dimension.

.. code-block:: csharp

   dynamic Prod(Matrix A, int dim = 0)
   double Prod(ColVec A)
   double Prod(RowVec A)
   double Prod(Matrix A, Range range)

**Parameters:**

* ``A``: The matrix or vector whose elements are to be multiplied.
* ``dim``: The dimension along which to compute the product. The default value is 0.
  * 0: multiplies all elements of the matrix and returns a single value.
  * 1: multiplies down each column and returns one value per column.
  * 2: multiplies across each row and returns one value per row.
* ``range``: The range of elements of A to be multiplied (for example, 0..3).

**Returns:**

The result depends on the overload:
* Prod(Matrix A, int dim): a dynamic value. A double when dim is 0, a RowVec when dim is 1, and a ColVec when dim is 2.
* Prod(ColVec A), Prod(RowVec A): a double containing the product of all elements of the vector.
* Prod(Matrix A, Range range): a double containing the product of the elements of A selected by the range.

.. admonition:: Example

   Compute the product of all elements of a matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{1, 2, 3}, {4, 5, 6}};
      
      // Product of all elements
      double total = Prod(A);   
      
      // Output the result
      Console.WriteLine($"The product is: {total}");
   
   

Ouput

   
   .. code-block::
   
      ⚠️ Runtime Error: Cannot implicitly convert type 'SepalSolver.RowVec' to 'double'
   
.. admonition:: Example

   Compute the product along the columns or along the rows of a matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{1, 2, 3}, {4, 5, 6}};
      
      // Product down each column
      RowVec colProd = Prod(A, 1);   
      
      // Product across each row
      ColVec rowProd = Prod(A, 2);  
      
      // Output the results
      Console.WriteLine($"Column products: {colProd}");
      Console.WriteLine($"Row products: {rowProd}");
   
   

Ouput

   
   .. code-block::
   
      ⚠️ Runtime Error: Cannot implicitly convert type 'SepalSolver.ColVec' to 'SepalSolver.RowVec'
   
