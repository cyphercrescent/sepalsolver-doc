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
* Counts: Number of elements in each bin
* Positions: Center positions of each bin
* BinSize: Width of each bin
* Vmin: Minimum value in the dataset
* Vmax: Maximum value in the dataset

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

   
   .. terminal::
   
      Bin Counts: 44, 50, 55, 47, 64, 54, 41, 56, 39, 60, 45, 59, 50, 47, 54, 51, 38, 42, 51, 53
      Bin Centers: 0.25098436029730115, 0.7499379406989118, 1.2488915211005225, 1.7478451015021332, 2.246798681903744, 2.7457522623053547, 3.2447058427069653, 3.7436594231085762, 4.242613003510186, 4.741566583911797, 5.240520164313407, 5.739473744715019, 6.238427325116629, 6.73738090551824, 7.23633448591985, 7.735288066321461, 8.234241646723072, 8.733195227124684, 9.232148807526293, 9.731102387927905
   
