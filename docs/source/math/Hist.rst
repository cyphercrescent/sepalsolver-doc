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
   
      Bin Counts: 52, 42, 40, 52, 49, 43, 56, 58, 52, 52, 49, 48, 58, 45, 64, 43, 60, 43, 36, 58
      Bin Centers: 0.26704793135286664, 0.7658522570937781, 1.2646565828346896, 1.7634609085756012, 2.2622652343165126, 2.761069560057424, 3.259873885798336, 3.758678211539247, 4.257482537280159, 4.75628686302107, 5.255091188761981, 5.753895514502893, 6.252699840243805, 6.751504165984716, 7.250308491725628, 7.749112817466539, 8.24791714320745, 8.746721468948362, 9.245525794689273, 9.744330120430185
   
