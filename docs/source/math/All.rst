All
===

Determines whether all values in a one-dimensional or two-dimensional array are true.
This method checks each element in the input array and returns true only if all values are true; otherwise, false.

.. code-block:: csharp

   bool All(bool[] A)
   bool All(BitArray A)
   bool All(Logical A)
   bool All(bool[,] A)

**Parameters:**

* ``A``: The array of Boolean values to evaluate.

**Returns:**

True, if all elements in the array are true; otherwise, false.

.. admonition:: Example

   Check if all values in a Boolean array or matrix are true:
   
   .. code-block:: csharp
   
      // import libraries 
      using System;
      using static SepalSolver.Math;
      
      bool[] flags = { true, true, true };
      
      // Evaluate
      bool result = All(flags);
      
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
      True
   
