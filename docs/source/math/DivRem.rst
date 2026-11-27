

DivRem
======

   Computes the quotient and remainder of integer division.
   This method performs an integer division of a dividend, a by a divisor, b and returns both the quotient and remainder as a tuple.

.. code-block:: csharp

   (int, int) DivRem(int a, int b)

*Parameters:*
   *a*:   The dividend—value to be divided.
   *b*:   The divisor—value by which to divide.

returns

   A tuple containing the integer quotient and remainder:(quotient, remainder).

.. admonition:: Example 

   Divide 17 by 5 and get both the quotient and remainder:
   
   .. code-block:: csharp

       // Perform division
       (int q, int r) = DivRem(17, 5);
   
       Console.WriteLine($"Quotient: {q}, Remainder: {r}");
   
   

Ouput

   
   .. code-block:: text

      Quotient: 3, Remainder: 2
