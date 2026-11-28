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

   
   .. terminal::
   
      Bin Counts: 41, 41, 41, 62, 58, 52, 54, 41, 49, 52, 44, 55, 42, 57, 53, 50, 61, 59, 50, 38
      Bin Centers: 0.2791688825103851, 0.7772017733729355, 1.2752346642354861, 1.7732675550980366, 2.2713004459605872, 2.769333336823138, 3.2673662276856885, 3.765399118548239, 4.263432009410789, 4.7614649002733405, 5.259497791135891, 5.757530681998441, 6.255563572860992, 6.753596463723542, 7.251629354586092, 7.7496622454486435, 8.247695136311194, 8.745728027173744, 9.243760918036294, 9.741793808898846
   
