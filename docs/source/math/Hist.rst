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
   
      Bin Counts: 61, 41, 55, 48, 39, 63, 42, 44, 48, 48, 53, 57, 40, 45, 59, 60, 50, 43, 52, 52
      Bin Centers: 0.25385280056396814, 0.7534866514588716, 1.2531205023537753, 1.7527543532486787, 2.252388204143582, 2.7520220550384855, 3.251655905933389, 3.751289756828293, 4.250923607723196, 4.7505574586181, 5.250191309513003, 5.749825160407907, 6.24945901130281, 6.749092862197714, 7.248726713092617, 7.748360563987521, 8.247994414882424, 8.747628265777328, 9.247262116672232, 9.746895967567134
   
