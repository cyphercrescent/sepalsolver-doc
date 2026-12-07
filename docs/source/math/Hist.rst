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
   
      Bin Counts: 58, 40, 56, 44, 50, 50, 41, 52, 51, 64, 44, 50, 49, 52, 53, 58, 44, 43, 58, 43
      Bin Centers: 0.25013244378091304, 0.7500791733392791, 1.250025902897645, 1.749972632456011, 2.249919362014377, 2.749866091572743, 3.2498128211311093, 3.749759550689475, 4.249706280247841, 4.749653009806207, 5.249599739364573, 5.749546468922938, 6.2494931984813045, 6.749439928039671, 7.249386657598037, 7.749333387156403, 8.249280116714768, 8.749226846273135, 9.2491735758315, 9.749120305389866
   
