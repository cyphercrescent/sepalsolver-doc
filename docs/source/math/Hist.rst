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
   
      Bin Counts: 57, 55, 52, 48, 43, 47, 50, 47, 43, 57, 55, 41, 45, 54, 58, 45, 59, 35, 49, 60
      Bin Centers: 0.26305077844753855, 0.7621103514015931, 1.261169924355648, 1.7602294973097026, 2.2592890702637574, 2.758348643217812, 3.2574082161718665, 3.7564677891259213, 4.255527362079976, 4.75458693503403, 5.253646507988085, 5.75270608094214, 6.251765653896194, 6.750825226850249, 7.2498847998043034, 7.748944372758358, 8.248003945712412, 8.747063518666467, 9.246123091620522, 9.745182664574576
   
