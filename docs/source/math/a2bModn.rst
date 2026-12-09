a2bModn
=======

Computes a raised to the power b, modulo n (modular exponentiation).
This method uses repeated squaring, so it needs only about log2(b) multiplications instead of b, and every intermediate value is reduced modulo n.

.. code-block:: csharp

   int a2bModn(int a, int b, int n)

**Parameters:**

* ``a``: The base.
* ``b``: The exponent. It must be non-negative.
* ``n``: The modulus. It must be positive.

**Returns:**

The value of (a^b) mod n. When b is 0, the method returns 1.

.. admonition:: Example

   Compute 2^10 modulo 1000:
   
   .. code-block:: csharp
   
      // Compute 2^10 = 1024, reduced modulo 1000
      int result = a2bModn(2, 10, 1000);
      
      // Output the result
      Console.WriteLine($"2^10 mod 1000 = {result}"); 
   
   

Ouput

   
   .. code-block::
   
      2^10 mod 1000 = 24
   
