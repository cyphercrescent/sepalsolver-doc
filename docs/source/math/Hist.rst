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
   
      Bin Counts: 59, 40, 59, 54, 58, 55, 44, 43, 49, 53, 52, 64, 57, 48, 48, 41, 37, 47, 46, 46
      Bin Centers: 0.2560455571487837, 0.7552502269180424, 1.2544548966873013, 1.75365956645656, 2.2528642362258187, 2.752068905995077, 3.251273575764336, 3.750478245533595, 4.249682915302854, 4.748887585072112, 5.248092254841372, 5.74729692461063, 6.246501594379889, 6.745706264149148, 7.244910933918407, 7.744115603687665, 8.243320273456924, 8.742524943226183, 9.241729612995442, 9.7409342827647
   
