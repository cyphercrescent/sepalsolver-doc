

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
   
      Bin Counts: 48, 53, 54, 42, 42, 56, 48, 48, 56, 56, 52, 60, 41, 40, 52, 48, 42, 63, 46, 53
      Bin Centers: 0.2501273029723944, 0.7494363759686185, 1.2487454489648426, 1.7480545219610668, 2.247363594957291, 2.7466726679535154, 3.2459817409497393, 3.7452908139459633, 4.244599886942187, 4.743908959938412, 5.243218032934636, 5.74252710593086, 6.241836178927084, 6.741145251923308, 7.240454324919532, 7.739763397915756, 8.23907247091198, 8.738381543908204, 9.237690616904429, 9.736999689900651
