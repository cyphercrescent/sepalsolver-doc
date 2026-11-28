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
   
      Bin Counts: 44, 47, 52, 62, 54, 43, 49, 49, 50, 51, 36, 59, 68, 39, 49, 43, 45, 47, 51, 62
      Bin Centers: 0.2519423678144801, 0.7517564146888063, 1.2515704615631322, 1.7513845084374584, 2.2511985553117846, 2.7510126021861105, 3.2508266490604365, 3.7506406959347625, 4.250454742809088, 4.750268789683415, 5.250082836557741, 5.749896883432067, 6.249710930306393, 6.749524977180719, 7.249339024055045, 7.7491530709293714, 8.248967117803698, 8.748781164678023, 9.248595211552349, 9.748409258426676
   
