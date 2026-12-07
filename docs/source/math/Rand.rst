Rand
====

Generates a one-dimensional or two-dimensional matrix of random double-precision values between 0.0 (inclusive) and 1.0 (exclusive).
This method creates a matrix with M rows and N columns, where each element is independently sampled from a uniform distribution.

.. code-block:: csharp

   double[] Rand(int N)
   double[,] Rand(int M, int N)
   double[,] Rand(int[] Size)

**Parameters:**

* ``M``: The number of rows in the output matrix.
* ``N``: The number of columns in the output matrix.
* ``Size``: A vector of two integer elements.

**Returns:**

An array (vector) of size M or matrix of size M x N populated with random values in the range [0.0, 1.0).

.. admonition:: Example

   Create a 3x3 matrix of random doubles:
   
   .. code-block:: csharp
   
      Matrix randomMatrix = Rand(3, 3);
      
      // Print matrix contents
      Console.WriteLine(randomMatrix);
   
   

Ouput

   
   .. code-block::
   
         0.3394    0.8505    0.1660
         0.3486    0.9634    0.6321
         0.4928    0.9346    0.0101
      
