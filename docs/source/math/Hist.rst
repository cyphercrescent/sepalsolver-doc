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
* Counts: Number of elements in each bin
* Positions: Center positions of each bin
* BinSize: Width of each bin
* Vmin: Minimum value in the dataset
* Vmax: Maximum value in the dataset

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
   
      Bin Counts: 52, 48, 58, 50, 52, 63, 47, 37, 54, 41, 49, 40, 57, 49, 47, 53, 57, 46, 36, 64
      Bin Centers: 0.2585473521907282, 0.7569512519789015, 1.2553551517670745, 1.7537590515552477, 2.2521629513434207, 2.7505668511315937, 3.2489707509197667, 3.7473746507079397, 4.245778550496113, 4.744182450284287, 5.24258635007246, 5.740990249860633, 6.239394149648806, 6.737798049436979, 7.236201949225152, 7.734605849013326, 8.233009748801498, 8.73141364858967, 9.229817548377845, 9.728221448166018
   
