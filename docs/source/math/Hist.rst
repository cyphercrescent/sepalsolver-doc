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
   
      Bin Counts: 51, 55, 53, 46, 44, 56, 47, 56, 44, 48, 53, 44, 38, 59, 43, 55, 55, 52, 46, 55
      Bin Centers: 0.25231791444351503, 0.7521713522489892, 1.2520247900544637, 1.7518782278599379, 2.2517316656654125, 2.751585103470887, 3.251438541276361, 3.7512919790818353, 4.251145416887309, 4.750998854692783, 5.250852292498258, 5.750705730303732, 6.2505591681092065, 6.750412605914681, 7.250266043720155, 7.75011948152563, 8.249972919331103, 8.749826357136579, 9.249679794942052, 9.749533232747527
   
