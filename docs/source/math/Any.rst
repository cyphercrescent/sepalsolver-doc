Any
===

Determines whether any value in a one-dimensional or two-dimensional array is true.
This method checks each element in the input array and returns true if at least one value is true; otherwise, false.

.. code-block:: csharp

   bool Any(bool[] A)
   bool Any(bool[,] A)
   bool Any(BitArray A)

**Parameters:**

* ``A``: The array of Boolean values to evaluate.

**Returns:**

True, if at least one element in the array is true; otherwise, false.

.. admonition:: Example

   Check if any value in an array or matrix is true
   
   .. code-block:: csharp
   
      bool[] flags = { false, false, true };
      
      // Evaluate
      bool result = Any(flags);
      
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      True
   
