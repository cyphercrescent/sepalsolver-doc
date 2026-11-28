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

   
   .. terminal::
   
      Bin Counts: 46, 54, 38, 48, 55, 53, 54, 51, 53, 44, 44, 45, 63, 46, 50, 52, 53, 50, 49, 52
      Bin Centers: 0.2525775105845153, 0.7509020251545588, 1.2492265397246023, 1.7475510542946457, 2.245875568864689, 2.7442000834347327, 3.2425245980047763, 3.7408491125748196, 4.239173627144863, 4.737498141714907, 5.235822656284951, 5.734147170854994, 6.232471685425038, 6.730796199995081, 7.229120714565124, 7.727445229135168, 8.22576974370521, 8.724094258275255, 9.222418772845298, 9.720743287415342
   
