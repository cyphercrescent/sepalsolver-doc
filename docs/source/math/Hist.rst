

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
   
      Bin Counts: 56, 46, 58, 58, 70, 50, 55, 34, 37, 40, 56, 54, 50, 51, 55, 51, 39, 41, 46, 53
      Bin Centers: 0.28686577240333616, 0.7847699691678927, 1.2826741659324492, 1.7805783626970058, 2.278482559461562, 2.7763867562261186, 3.274290952990675, 3.7721951497552313, 4.270099346519788, 4.768003543284345, 5.265907740048902, 5.7638119368134575, 6.261716133578014, 6.759620330342571, 7.257524527107127, 7.755428723871684, 8.25333292063624, 8.751237117400796, 9.249141314165353, 9.747045510929908
