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
   
      Bin Counts: 39, 48, 43, 45, 52, 42, 50, 65, 52, 52, 42, 46, 49, 60, 52, 53, 51, 54, 58, 47
      Bin Centers: 0.2560414217876324, 0.7556757932371818, 1.2553101646867313, 1.7549445361362808, 2.25457890758583, 2.7542132790353797, 3.253847650484929, 3.753482021934478, 4.253116393384028, 4.752750764833578, 5.252385136283126, 5.752019507732676, 6.251653879182226, 6.751288250631775, 7.250922622081324, 7.750556993530874, 8.250191364980424, 8.749825736429973, 9.249460107879521, 9.749094479329072
   
