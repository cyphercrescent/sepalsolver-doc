

Randt
=====

   Generates a matrix of random double values from a triangular distribution.
   This method creates an M x N matrix where each element is independently sampled from a triangular distribution defined by minimum bound value, mode of distribution likely, and maximum bound value.

.. code-block:: csharp
   double[] Randt(int N, double min = 0.0, double likely = 0.5, double max = 1.0)
   double[,] Randt(int M, int N, double min = 0.0, double likely = 0.5, double max = 1.0)
   double[,] Randt(int[] Size, double min = 0.0, double likely = 0.5, double max = 1.0) => RandTri(Size[0], Size[1], min, likely, max)

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *min*:   The minimum value of the triangular distribution (lower bound).
   *likely*:   The most likely (mode) value of the triangular distribution.
   *max*:   The maximum value of the triangular distribution (upper bound).

returns

   An array (vector) of dimension M or matrix of dimensions M x N populated with random values drawn from the specified triangular distribution.

.. admonition:: Example 

   Create a 2x3 matrix sampled from a triangular distribution between 10 and 20 with a peak at 15:
   
   .. code-block:: csharp
       Matrix triMatrix = Randt(2, 3, 10, 15, 20);
   
       // Display result// Display result
       Console.WriteLine(triMatrix);
   
   

Ouput

   
   .. terminal::
   
      
        14.3392   14.4453   15.2477
        13.9548   14.8591   12.8302
      
   <terminal>
   13.2676   15.2280   17.8264
   13.2270   11.4989   17.5193
   </terminal>
