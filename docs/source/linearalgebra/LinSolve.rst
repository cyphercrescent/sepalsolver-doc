LinSolve
========

Solves a system of linear equations.
This method finds the unknown X that satisfies A * X = B, where A is the coefficient matrix and B holds the right-hand side.
With a vector b, the result is the solution vector of a single system. With a matrix B, each column of B is treated as a separate right-hand side and the corresponding column of the result is its solution.

.. code-block:: csharp

   ColVec LinSolve(Matrix A, ColVec b)
   Matrix LinSolve(Matrix A, Matrix B)

**Parameters:**

* ``A``: The coefficient matrix of the system. It is expected to be square and nonsingular (invertible).
* ``b``: The right-hand side vector. It must have the same number of rows as A.
* ``B``: The right-hand side matrix, where each column is one right-hand side. It must have the same number of rows as A.

**Returns:**

The solution of the system:
* LinSolve(Matrix A, ColVec b): a ColVec x such that A * x = b.
* LinSolve(Matrix A, Matrix B): a Matrix X such that A * X = B, with one column per column of B.

.. admonition:: Example

   Solve a system of two linear equations (2x + y = 5 and x + 3y = 10):
   
   .. code-block:: csharp
   
      // Create the coefficient matrix and the right-hand side
      Matrix A = new double[,]{{2, 1}, {1, 3}};
      ColVec b = [5, 10];
      
      // Solve A * x = b
      ColVec x = LinSolve(A, b);   
      
      // Output the result
      Console.WriteLine($"The solution is: {x}");
   
   

Ouput

   
   .. code-block::
   
      The solution is: 
       5 
      10 
      
.. admonition:: Example

   Solve the same system for several right-hand sides at once:
   
   .. code-block:: csharp
   
      // Create the coefficient matrix
      Matrix A = new double[,]{{2, 1}, {1, 3}};
      
      // Each column of B is one right-hand side
      Matrix B = new double[,]{{5, 3}, {10, 4}};
      
      // Solve A * X = B
      Matrix X = LinSolve(A, B);  
      
      // Output the result
      Console.WriteLine($"The solution is: {X}");
   
   

Ouput

   
   .. code-block::
   
      The solution is: 
       1   1 
       3   1 
      
