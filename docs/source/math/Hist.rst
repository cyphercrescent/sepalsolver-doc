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
   
      Bin Counts: 57, 40, 52, 58, 50, 52, 51, 55, 50, 45, 43, 43, 59, 56, 50, 45, 58, 51, 42, 43
      Bin Centers: 0.2582023803615937, 0.7576114896260202, 1.2570205988904466, 1.7564297081548732, 2.2558388174193, 2.7552479266837264, 3.254657035948153, 3.754066145212579, 4.253475254477006, 4.7528843637414315, 5.252293473005858, 5.751702582270285, 6.251111691534711, 6.750520800799138, 7.249929910063565, 7.749339019327991, 8.248748128592418, 8.748157237856844, 9.247566347121271, 9.746975456385696
   
