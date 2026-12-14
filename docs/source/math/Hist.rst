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
   
      Bin Counts: 52, 43, 49, 49, 51, 57, 35, 57, 61, 59, 51, 50, 51, 39, 44, 44, 52, 59, 50, 47
      Bin Centers: 0.2533055268475626, 0.7530316452711078, 1.252757763694653, 1.7524838821181983, 2.2522100005417434, 2.7519361189652884, 3.2516622373888335, 3.7513883558123786, 4.251114474235925, 4.750840592659469, 5.250566711083015, 5.75029282950656, 6.250018947930105, 6.7497450663536505, 7.249471184777196, 7.749197303200741, 8.248923421624285, 8.74864954004783, 9.248375658471376, 9.74810177689492
   
