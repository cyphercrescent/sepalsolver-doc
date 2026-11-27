

Zeros
=====

   Generates a one-dimensional  0r two-dimensional array of zeros with specified dimensions.
   This method creates a vector of M rows or matrix of M rows and N columns, where every element is initialized to zero.

.. code-block:: csharp
   double[] Zeros(int N)
   double[,] Zeros(int M, int N)
   double[,] Zeros(int[] S)

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   The number of equal columns and rows in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with zeros.

.. admonition:: Example 

   Create a 3x4 matrix of zeros:
   
   .. code-block:: csharp
       // Generate 4 by 3 matrix 
       Matrix zeros = Zeros(3, 4);
   
       // Display matrix
       Console.WriteLine(zeros);
   
   

Ouput

   
   .. terminal::
   
      
       0   0   0   0 
       0   0   0   0 
       0   0   0   0 
      
