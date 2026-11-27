

Kron
====

   Computes the Kronecker product of two matrices.
   This method generates a block matrix by multiplying each element of matrix X by the entire matrix Y, preserving the structure of X.

.. code-block:: csharp
   Matrix Kron(Matrix X, Matrix Y)

*Parameters:*
   *X*:   The first matrix (left operand) of the Kronecker product.
   *Y*:   The second matrix (right operand) of the Kronecker product.

returns

   A Matrix representing the Kronecker product of X and Y.

.. admonition:: Example 

   Compute the Kronecker product of two 2x2 matrices:
   
   .. code-block:: csharp
       // create a 2 by 2 matrix
       Matrix A = new double[,]{{1, 2},{3, 4}};;
         
       // create a 2 by 2 matrix
       Matrix B = new double[,]{{0, 5},{6, 7}};
   
       // Compute Kronecker product
       Matrix result = Kron(A, B);
   
       // Display result
       Console.WriteLine(result);
   
   

Ouput

   
   .. terminal::
   
      
       0   5   0  10 
       6   7  12  14 
       0  15   0  20 
      18  21  24  28 
      
