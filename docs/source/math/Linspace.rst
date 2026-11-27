

Linspace
========

   Generates a linearly spaced array of double values between two endpoints.
   This method produces a one-dimensional array of N evenly spaced values from a to b, inclusive. If N is 1, the array contains just a.

.. code-block:: csharp
   double[] Linspace(double a, double b, int N = 100)

*Parameters:*
   *a*:   The starting value of the range.
   *b*:   The ending value of the range.
   *N*:   The number of evenly spaced points to generate. Default is 100.

returns

   An array containing N linearly spaced values between a and b.

.. admonition:: Example 

   Generate 10 points from -1 to 1:
   
   .. code-block:: csharp
       //Generate point from -1 to 1
       RowVec line = Linspace(-1.0, 1.0, 10);
   
       // Display result
       Console.WriteLine(line);
   
   

Ouput

   
   .. terminal::
   
      
        -1.0000   -0.7778   -0.5556   -0.3333   -0.1111    0.1111    0.3333    0.5556    0.7778    1.0000
      
   <terminal>
   -1.0000   -0.7778   -0.5556   -0.3333   -0.1111    0.1111    0.3333    0.5556    0.7778    1.0000
   </terminal>
