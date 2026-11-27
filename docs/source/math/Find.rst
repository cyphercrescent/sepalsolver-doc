

Find
====

   Returns the indices of true values in a Boolean array or matrix, up to a maximum of k matches.
   This method scans the input array and collects the positions of all values that evaluate to true, up to the specified limit.

.. code-block:: csharp
   Indexer Find(bool[] A, int k = int.MaxValue)
   Indexer Find(bool[,] A, int k = int.MaxValue)

*Parameters:*
   *A*:   The Boolean array to search for matching true entries.
   *k*:   The maximum number of matching indices to return. Defaults to int.MaxValue if not specified.

returns

   An Indexer object representing the index where the array values are true, up to a maximum of k entries.

.. admonition:: Example 

   Find up to 3 indices where values are true:
   
   .. code-block:: csharp
       
       bool[] mask = { false, true, false, true, true, true };
   
       // Find first 3 matching indices
       Indexer result = Find(mask, 3);
   
       // Display result
       foreach (int i in result)
           Console.Write(i + " ");
   
   

Ouput

   
   .. terminal::
   
      1 3 4 
