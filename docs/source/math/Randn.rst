

Randn
=====

   Generates an array (Vector) or matrix of normally distributed random double values.
   This method creates a vector of size M or M * N matrix with each element independently sampled from a normal distribution characterized by the specified <c>mean</c> and <c>standard deviation</c>.

.. code-block:: csharp
   double[] Randn(int N, double mean = 0, double std = 1)
   double[,] Randn(int M, int N, double mean = 0, double standardDeviation = 1)
   double[,] Randn(int[] Size, double mean = 0, double std = 1) => Randn(Size[0], Size[1], mean, std);

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *mean*:   The mean (μ) of the normal distribution. Default is 0.
   *standardDeviation*:   The standard deviation (σ) of the normal distribution. Default is 1.

returns

   An array (vector) of size M or matrix of dimensions M x N filled with normally distributed random values.

.. admonition:: Example 

   Create a 2x3 matrix sampled from N(5, 2²):
   
   .. code-block:: csharp
       Matrix randval = Randn(2, 3, 5.0, 2.0);
   
       // Display result
       Console.WriteLine(randval)
   
   

Ouput

   
   .. terminal::
   
      
         7.9181    2.5595    2.3250
         7.9838    3.7797    3.1218
      
