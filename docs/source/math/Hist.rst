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
   
      Bin Counts: 58, 36, 45, 58, 53, 45, 52, 42, 57, 52, 53, 66, 45, 43, 45, 43, 51, 59, 52, 45
      Bin Centers: 0.2627456839665782, 0.7619964239112865, 1.2612471638559948, 1.7604979038007031, 2.2597486437454117, 2.75899938369012, 3.258250123634828, 3.7575008635795366, 4.256751603524245, 4.756002343468953, 5.2552530834136615, 5.75450382335837, 6.253754563303078, 6.753005303247787, 7.252256043192495, 7.751506783137203, 8.25075752308191, 8.750008263026618, 9.249259002971327, 9.748509742916035
   
