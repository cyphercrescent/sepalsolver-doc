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
   
      Bin Counts: 55, 55, 48, 68, 35, 47, 47, 43, 47, 52, 62, 50, 58, 49, 50, 47, 35, 51, 47, 54
      Bin Centers: 0.25438548029147656, 0.7538405202226925, 1.2532955601539086, 1.7527506000851247, 2.252205640016341, 2.7516606799475567, 3.2511157198787726, 3.750570759809989, 4.250025799741205, 4.749480839672421, 5.2489358796036365, 5.748390919534853, 6.247845959466069, 6.747300999397285, 7.246756039328501, 7.746211079259717, 8.245666119190933, 8.74512115912215, 9.244576199053364, 9.744031238984581
   
