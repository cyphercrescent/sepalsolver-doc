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
   
      Bin Counts: 44, 45, 53, 56, 42, 55, 41, 47, 53, 63, 54, 50, 56, 47, 48, 48, 44, 48, 45, 61
      Bin Centers: 0.2683567068685286, 0.76642237030081, 1.2644880337330913, 1.7625536971653726, 2.260619360597654, 2.758685024029935, 3.2567506874622167, 3.7548163508944983, 4.252882014326779, 4.7509476777590605, 5.249013341191342, 5.7470790046236235, 6.245144668055905, 6.743210331488187, 7.241275994920468, 7.739341658352749, 8.23740732178503, 8.735472985217312, 9.233538648649594, 9.731604312081874
   
