Sum
===

Computes the sum of the elements of a matrix, a vector, or a range of a matrix.
For the Matrix overload, the dim argument selects whether the sum is taken over all elements or along a dimension (see the dim parameter).
For the ColVec and RowVec overloads, the result is the sum of all elements of the vector.
For the (Matrix, Range) overload, the result is the sum of the elements of A selected by the range.

.. code-block:: csharp

   dynamic Sum(Matrix A, int dim = 0)
   double Sum(ColVec A)
   double Sum(RowVec A)
   double Sum(Matrix A, Range range)

**Parameters:**

* ``A``: The matrix or vector whose elements are to be summed.
* ``dim``: The dimension along which to sum. The default value is 0.
  * 0: sums all elements of the matrix and returns a single value.
  * 1: sums down each column and returns one value per column.
  * 2: sums across each row and returns one value per row.
* ``range``: The range of elements of A to be summed (for example, 0..3).

**Returns:**

The result depends on the overload:
* Sum(Matrix A, int dim): a dynamic value. A double when dim is 0, a RowVec when dim is 1, and a ColVec when dim is 2.
* Sum(ColVec A), Sum(RowVec A): a double containing the sum of all elements of the vector.
* Sum(Matrix A, Range range): a double containing the sum of the elements of A selected by the range.

.. admonition:: Example

   Sum all elements of a matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{1, 2, 3}, {4, 5, 6}};
      
      // Sum of all elements
      double total = Sum(A);   // 21
   
   

Ouput

   
   .. code-block::
   
      ⚠️ Runtime Error: Cannot implicitly convert type 'SepalSolver.RowVec' to 'double'
   
.. admonition:: Example

   Sum along the columns or along the rows of a 2 by 3 matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{1, 2, 3}, {4, 5, 6}};
      
      // Sum down each column
      RowVec colSums = Sum(A, 1);   // [5, 7, 9]
      
      // Sum across each row
      ColVec rowSums = Sum(A, 2);   // [6, 15]
   
   

Ouput

   
   .. code-block::
   
      ⚠️ Runtime Error: Cannot implicitly convert type 'SepalSolver.ColVec' to 'SepalSolver.RowVec'
   
.. admonition:: Example

   Sum the elements of a vector:
   
   .. code-block:: csharp
   
      // Create your data
      ColVec C = [1, 2, 3, 4];
      
      // Sum the elements
      double sumC = Sum(C);
      
      // Display the results
      Console.WriteLine($"Sum of column vector: {sumC}");
   
   

Ouput

   
   .. code-block::
   
      Sum of column vector: 10
   
.. admonition:: Example

   Sum only a range of elements of a matrix:
   
   .. code-block:: csharp
   
      // Create a matrix
      Matrix A = new double[,]{{1, 2, 3}, {4, 5, 6}};
      
      // Sum the elements selected by the range
      double partial = Sum(A, 0..3);
      
      // Display the result
      Console.WriteLine($"Sum of selected range: {partial}");
   
   

Ouput

   
   .. code-block::
   
      Sum of selected range: 7
   
