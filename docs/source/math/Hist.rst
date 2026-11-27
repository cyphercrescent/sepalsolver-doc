

Hist
====

   Generates a histogram representation of a data vector.
   This method bins the input values into intervals and returns the histogram data,
   including counts per bin, positions (typically bin centers), bin size, and min/max of the data range.
   Suitable for visualizing data distributions.

.. code-block:: csharp
   (List<int> Counts, List<double> Positions, double BinSize, double Vmin, double Vmax) Hist(ColVec V, int bin)

*Parameters:*
   *V*:   A column vector (ColVec) containing the numerical data to be analyzed.
   *bin*:   The number of bins to divide the data range into. More bins provide finer granularity.

returns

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
   
      Bin Counts: 45, 60, 46, 40, 47, 49, 61, 50, 49, 45, 36, 41, 56, 52, 54, 55, 43, 63, 59, 49
      Bin Centers: 0.25585331281931545, 0.7550159332911209, 1.2541785537629262, 1.7533411742347316, 2.252503794706537, 2.7516664151783425, 3.250829035650148, 3.7499916561219533, 4.249154276593758, 4.748316897065564, 5.24747951753737, 5.746642138009175, 6.245804758480981, 6.7449673789527855, 7.244129999424591, 7.743292619896397, 8.242455240368203, 8.741617860840009, 9.240780481311814, 9.73994310178362
