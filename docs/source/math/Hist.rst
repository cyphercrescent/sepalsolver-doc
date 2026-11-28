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
   
      Bin Counts: 47, 42, 44, 42, 64, 57, 53, 78, 43, 53, 49, 51, 42, 49, 50, 46, 52, 42, 51, 45
      Bin Centers: 0.268813677532516, 0.767513168547534, 1.266212659562552, 1.76491215057757, 2.263611641592588, 2.762311132607606, 3.2610106236226244, 3.759710114637642, 4.258409605652661, 4.757109096667679, 5.255808587682697, 5.7545080786977145, 6.253207569712733, 6.751907060727751, 7.250606551742769, 7.749306042757787, 8.248005533772805, 8.746705024787822, 9.245404515802841, 9.744104006817858
   
