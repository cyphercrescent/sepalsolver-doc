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
   
      Bin Counts: 47, 45, 52, 46, 44, 51, 47, 48, 53, 52, 44, 48, 54, 48, 50, 48, 56, 55, 57, 55
      Bin Centers: 0.28500151780673705, 0.7827803059662268, 1.2805590941257166, 1.7783378822852063, 2.2761166704446962, 2.773895458604186, 3.271674246763676, 3.7694530349231656, 4.267231823082655, 4.765010611242145, 5.262789399401635, 5.760568187561125, 6.258346975720615, 6.756125763880104, 7.253904552039594, 7.751683340199084, 8.249462128358573, 8.747240916518063, 9.245019704677553, 9.742798492837043
   
