

NaNs
====

   Generates a two-dimensional array of NaN with specified dimensions.
   This method creates a matrix of M rows and N columns, where every element is initialized to 1.0.

.. code-block:: csharp
   double[] NaNs(int M)
   double[,] NaNs(int M, int N)
   double[,] NaNs(int[] S) 

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with ones.

.. admonition:: Example 

   Create a 2x3 matrix of ones:
   
   .. code-block:: csharp
       //Generate Matrix 2 by 3 with all the element has NaN
       Matrix nans = NaNs(2, 3);
   
       // Display matrix
       Console.WriteLine(nans);
       
   
   

Ouput

   
   .. terminal::
   
      
            NaN       NaN       NaN
            NaN       NaN       NaN
      
