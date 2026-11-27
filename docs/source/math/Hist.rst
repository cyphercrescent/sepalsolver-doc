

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
   
      Bin Counts: 61, 69, 51, 39, 60, 50, 53, 61, 42, 50, 41, 59, 47, 41, 36, 47, 50, 48, 47, 48
      Bin Centers: 0.24988631028366762, 0.7492726359480956, 1.2486589616125234, 1.7480452872769514, 2.247431612941379, 2.7468179386058074, 3.246204264270235, 3.745590589934663, 4.244976915599091, 4.744363241263519, 5.2437495669279475, 5.743135892592375, 6.242522218256803, 6.741908543921231, 7.2412948695856585, 7.740681195250087, 8.240067520914513, 8.739453846578941, 9.23884017224337, 9.738226497907798
