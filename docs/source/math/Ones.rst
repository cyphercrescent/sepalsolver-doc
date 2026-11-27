

Ones
====

   Generates a two-dimensional array of ones with specified dimensions.
   This method creates a matrix of M rows and N columns, where every element is initialized to 1.0.

.. code-block:: csharp
   double[] Ones(int M)
   double[,] Ones(int M, int N)
   double[,] Ones(int[] S) 

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with ones.

.. admonition:: Example 

   Create a 2x3 matrix of ones:
   
   .. code-block:: csharp
       //Generate Matrix 2 by 3 with all the element has 1.0
       Matrix ones = Ones(2, 3);
   
       // Display matrix
       Console.WriteLine(ones);
       
   
   

Ouput

   
   .. terminal::
   
      
       1   1   1 
       1   1   1 
      
