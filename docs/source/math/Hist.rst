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
   
      Bin Counts: 51, 50, 54, 46, 45, 56, 45, 58, 65, 60, 39, 50, 57, 63, 40, 43, 43, 49, 48, 38
      Bin Centers: 0.2627008898571226, 0.7615182112817339, 1.2603355327063455, 1.759152854130957, 2.257970175555568, 2.7567874969801793, 3.2556048184047905, 3.754422139829402, 4.253239461254013, 4.752056782678625, 5.250874104103236, 5.749691425527848, 6.248508746952459, 6.74732606837707, 7.246143389801682, 7.744960711226293, 8.243778032650905, 8.742595354075515, 9.241412675500127, 9.74022999692474
   
