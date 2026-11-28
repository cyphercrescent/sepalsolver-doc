Num2Str
=======

Converts a double-precision floating-point number to its string representation.
This method transforms the numeric input into a human-readable string format, suitable for display or formatting purposes.

.. code-block:: csharp

   string Num2Str(double num)
   string Num2Str(int num)
   string Num2Str(Complex num)

**Parameters:**

* ``num``: The <c>double</c> value to be converted.

**Returns:**

A <c>string</c> that represents the given double-precision number.

.. admonition:: Example

   Convert a double value to a string:
   
   .. code-block:: csharp
   
      double pi = 3.14159;
      string result = Num2Str(pi);
      
      Console.WriteLine($"Pi as string: {result}");
   
   

Ouput

   
   .. code-block::
   
      Pi as string:    3.1416
   
