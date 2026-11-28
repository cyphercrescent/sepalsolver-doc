Hist
====

Generates a histogram representation of a data vector.
This method bins the input values into intervals and returns the histogram data,
including counts per bin, positions (typically bin centers), bin size, and min/max of the data range.
Suitable for visualizing data distributions.

.. code-block:: csharp

   (List<int> Counts, List<double> Positions, double BinSize, double Vmin, double Vmax) Hist(ColVec V, int bin)

**Parameters:**

* ``V``: A column vector (ColVec) containing the numerical data to be analyzed.
* ``bin``: The number of bins to divide the data range into. More bins provide finer granularity.

**Returns:**

A tuple (Counts, Positions, BinSize, Vmin, Vmax):
- Counts: Number of elements in each bin
- Positions: Center positions of each bin
- BinSize: Width of each bin
- Vmin: Minimum value in the dataset
- Vmax: Maximum value in the dataset

.. admonition:: Example

   Create a histogram of 1,000 samples drawn from a normal distribution.
   
   .. code-block:: csharp
   
      // Generate sample data
      var rand = new Random();
      var data = Enumerable.Range(0, 1000).Select(_ => rand.NextDouble() * 10).ToList();
      var vector = new ColVec(data);
      
      // Compute histogram
      var result = Hist(vector, 20);
      
      Console.WriteLine("Bin Counts: " + string.Join(", ", result.Counts));
      Console.WriteLine("Bin Centers: " + string.Join(", ", result.Positions));
   
   

Ouput

   
   .. code-block::
   
      Bin Counts: 44, 50, 45, 46, 59, 47, 55, 46, 50, 61, 59, 41, 46, 42, 44, 63, 42, 63, 51, 46
      Bin Centers: 0.2573930184778913, 0.7566828315169016, 1.2559726445559118, 1.755262457594922, 2.254552270633932, 2.7538420836729425, 3.253131896711953, 3.752421709750963, 4.251711522789973, 4.751001335828984, 5.250291148867994, 5.749580961907004, 6.248870774946014, 6.748160587985025, 7.247450401024035, 7.7467402140630455, 8.246030027102057, 8.745319840141066, 9.244609653180078, 9.743899466219087
   
