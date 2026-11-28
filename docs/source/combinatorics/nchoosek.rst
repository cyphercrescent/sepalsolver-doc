nchoosek
========

Computes all possible combinations of n elements from a given list of items, also known as "n choose k" or C(k,n).
This function generates all possible subsets of size n from the input list, where order does not matter.
The total number of combinations returned is given by the binomial coefficient C(k,n) = k! / (n! × (k-n)!) where k is the length of the input list.

.. code-block:: csharp

List<List<int>> nchoosek(List<int> items, int n)
Matrix nchoosek(RowVec items, int n)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected

**Parameters:**

* ``items``: The list of integers or input of row vector from which to select combinations. The list can contain any integers and duplicate values are treated as distinct elements.
  The list must not be null and should contain at least n elements for meaningful results.
* ``n``: The number of elements to select in each combination. Must be a non-negative integer and should not exceed the length of the items list.
  If n equals 0, returns a list containing one empty list. If n exceeds the items length, returns an empty list.

**Returns:**

A list of lists where each inner list contains exactly n integers representing one combination from the input items.
The combinations are returned in lexicographic order based on the indices of the original list. It also return two-dimensional array if the input is a row vector.

.. admonition:: Example

   Generate all combinations of 2 elements from a list of 4 numbers:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using System.Collections.Generic;
      using static SepalSolver.Math;
        
      // Create input list
      List<int> items = new List<int> { 1, 2, 3, 4 };
      int n = 2;
      
      // Compute all combinations
      List<List<int>> combinations = nchoosek(items, n);
      
      // Output the results
      
      // Output the results
      Console.WriteLine($"All combinations of {n} from {string.Join(",", items)}:");
      foreach (var combo in combinations)
      {
          Console.WriteLine($"[{string.Join(", ", combo)}]");
      }
      Console.WriteLine($"Total combinations: {combinations.Count}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 11: Cannot implicitly convert type 'System.Collections.Generic.List<int[]>' to 'System.Collections.Generic.List<System.Collections.Generic.List<int>>'
   
.. admonition:: Example

   Generate all combinations of 3 elements from a row vector with integer values:
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using static SepalSolver.Math;
       
      // Create input row vector with 5 elements
      RowVec items = new double[] {10, 20, 30, 40, 50};
      int n = 3;
      
      // Compute all combinations
      Matrix combinations = nchoosek(items, n);
      
      // Output the results
      Console.WriteLine($"All combinations of {n} from [{string.Join(", ", items.ToArray())}]:");
      Console.WriteLine("Result Matrix:");
      Console.WriteLine(combinations.ToString());
      Console.WriteLine($"Matrix dimensions: {combinations.Rows} × {combinations.Cols}");
   
   

Ouput

   
   .. code-block::
   
      All combinations of 3 from [10, 20, 30, 40, 50]:
      Result Matrix:
      
      10  20  30 
      10  20  40 
      10  20  50 
      10  30  40 
      10  30  50 
      10  40  50 
      20  30  40 
      20  30  50 
      20  40  50 
      30  40  50 
      
      Matrix dimensions: 10 × 3
   
