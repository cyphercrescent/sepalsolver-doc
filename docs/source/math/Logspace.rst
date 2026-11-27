

Logspace
========

   Generates a logarithmically spaced array of double values between powers of 10.
   This method creates a one-dimensional array with N values spaced evenly on a logarithmic scale, ranging from <c>10^a</c> to <c>10^b</c>, inclusive.

.. code-block:: csharp
   double[] Logspace(double a, double b, int N = 100)

*Parameters:*
   *a*:   The base-10 exponent of the starting value (10^a).
   *b*:   The base-10 exponent of the ending value (10^b).
   *N*:   The number of points to generate. Default is 100.

returns

   An array of N values logarithmically spaced between 10^a and 10^b.

.. admonition:: Example 

   Generate 5 values from 10⁰ to 10²:
   
   .. code-block:: csharp
       // Generate logarithmically space between 1 and 100 inclusive
       RowVec freqs = Logspace(0, 2, 5);
   
       // Display result,
       Console.WriteLine(freqs);
   
   

Ouput

   
   .. terminal::
   
      
         1.0000    3.1623   10.0000   31.6228  100.0000
      
