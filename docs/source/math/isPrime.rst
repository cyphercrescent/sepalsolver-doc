isPrime
=======

Determines whether an integer is a prime number.
This method returns true if the integer is greater than 1 and has no divisors other than 1 and itself; otherwise it returns false.
Values less than 2 (including zero and negative numbers) are never prime.

.. code-block:: csharp

   bool isPrime(int P)

**Parameters:**

* ``P``: The integer to be tested.

**Returns:**

true if P is a prime number; otherwise, false.

.. admonition:: Example

   Test whether a few integers are prime:
   
   .. code-block:: csharp
   
      // Test some integers
      bool a = isPrime(7);    // true
      bool b = isPrime(12);   // false
      bool c = isPrime(2);    // true
      bool d = isPrime(1);    // false
      
      // Output the results
      Console.WriteLine($"7: {a}, 12: {b}, 2: {c}, 1: {d}");
   
   

Ouput

   
   .. code-block::
   
      7: True, 12: False, 2: True, 1: False
   
.. admonition:: Example

   Print all prime numbers up to 30:
   
   .. code-block:: csharp
   
      // Loop over the candidates
      for (int k = 1; k <= 30; k++)
      {
          // Print the number if it is prime
          if (isPrime(k))
              Console.Write($"{k} ");
      }
      // Output: 2 3 5 7 11 13 17 19 23 29
   
   

Ouput

   
   .. code-block::
   
      2 3 5 7 11 13 17 19 23 29 
   
