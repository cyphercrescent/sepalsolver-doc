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
   
      Bin Counts: 66, 45, 48, 48, 40, 50, 53, 38, 45, 48, 55, 43, 54, 46, 45, 62, 58, 51, 47, 58
      Bin Centers: 0.25052755625257644, 0.7489864597621059, 1.2474453632716354, 1.7459042667811648, 2.244363170290694, 2.7428220738002236, 3.241280977309753, 3.739739880819282, 4.238198784328811, 4.736657687838341, 5.235116591347871, 5.7335754948574, 6.232034398366929, 6.730493301876459, 7.228952205385988, 7.7274111088955175, 8.225870012405046, 8.724328915914576, 9.222787819424106, 9.721246722933635
   
