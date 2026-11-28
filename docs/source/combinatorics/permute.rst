permute
=======

Generates all possible permutations of elements within a specified range of an integer array or input of row vector using recursive backtracking.
This function computes all distinct arrangements of elements from index l to index r (inclusive) in the input array.
The total number of permutations generated is (r-l+1)! where the factorial accounts for all possible arrangements of the elements in the specified range.
Elements outside the range [l,r] remain fixed in their original positions across all permutations.

.. code-block:: csharp

List<int[]> permute(int[] str, int l, int r)
Matrix permute(RowVec str, int l, int r)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``str``: The input integer array or row vector containing the elements to be permuted. The array must not be null and should contain at least one element.
  Duplicate values in the array are treated as distinct elements and will generate separate permutations.
* ``l``: The left boundary index (inclusive) specifying the start of the range to permute. Must be a non-negative integer and should be less than or equal to r.
  If l equals r, only one permutation (the original array) is returned. Must be within the bounds of the input array.
* ``r``: The right boundary index (inclusive) specifying the end of the range to permute. Must be a non-negative integer and should be greater than or equal to l.
  Must be within the bounds of the input array (r < str.Length). Elements at positions greater than r remain unchanged.

**Returns:**

A list of integer arrays where each array represents one unique permutation of elements within the specified range [l,r].
Each returned array has the same length as the input array, with elements outside [l,r] remaining in their original positions.
The total number of permutations returned is (r-l+1)!.

.. admonition:: Example

   Generate all permutations of elements in positions 1 to 3 of a 5-element array:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
        
      // Create input array
      int[] str = new int[] {1, 2, 3, 4, 5};
      int l = 1;  // start permuting from index 1
      int r = 3;  // end permuting at index 3
      
      // Generate all permutations
      List<int[]> permutations = permute(str, l, r);
      
      // Output the results
      Console.WriteLine($"Original array: [{string.Join(", ", str)}]");
      Console.WriteLine($"Permuting indices {l} to {r}:");
      for (int i = 0; i &lt; permutations.Count; i++)
      {
          Console.WriteLine($"  [{string.Join(", ", permutations[i])}]");
      }
      Console.WriteLine($"Total permutations: {permutations.Count}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 16: Syntax error, ',' expected
   
.. admonition:: Example

   Generate all permutations of elements in positions 1 to 3 of a 5-element row vector:
   
   .. code-block:: csharp
   
      // Create input row vector
      RowVec items = new double[] {1.0, 2.0, 3.0, 4.0, 5.0};
      int l = 1;  // start permuting from index 1
      int r = 3;  // end permuting at index 3
      
      // Generate all permutations
      Matrix permutations = permute(items, l, r);
      
      // Output the results
      Console.WriteLine($"Original vector: [{string.Join(", ", items.ToArray())}]");
      Console.WriteLine($"Permuting indices {l} to {r}:");
      Console.WriteLine("Result Matrix:");
      Console.WriteLine(permutations.ToString());
      Console.WriteLine($"Matrix dimensions: {permutations.Rows} × {permutations.Cols}");
   
   

Ouput

   
   .. code-block::
   
      Original vector: [1, 2, 3, 4, 5]
      Permuting indices 1 to 3:
      Result Matrix:
      
       1   2   3   4   5 
       1   2   4   3   5 
       1   3   2   4   5 
       1   3   4   2   5 
       1   4   3   2   5 
       1   4   2   3   5 
      
      Matrix dimensions: 6 × 5
   
