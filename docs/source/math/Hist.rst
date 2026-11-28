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
   
      Bin Counts: 44, 53, 36, 45, 55, 55, 49, 54, 43, 37, 50, 52, 51, 51, 48, 53, 58, 63, 43, 60
      Bin Centers: 0.26192595577101613, 0.7613050002519346, 1.2606840447328531, 1.7600630892137716, 2.25944213369469, 2.7588211781756087, 3.258200222656527, 3.7575792671374453, 4.256958311618364, 4.756337356099283, 5.255716400580201, 5.755095445061119, 6.254474489542038, 6.753853534022956, 7.253232578503875, 7.7526116229847934, 8.251990667465712, 8.75136971194663, 9.250748756427548, 9.750127800908468
   
