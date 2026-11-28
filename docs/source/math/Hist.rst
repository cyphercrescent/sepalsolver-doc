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
   
      Bin Counts: 52, 48, 38, 51, 56, 41, 51, 40, 41, 37, 59, 63, 49, 58, 50, 59, 61, 43, 46, 57
      Bin Centers: 0.26219057114919586, 0.7606568551742272, 1.2591231391992588, 1.7575894232242901, 2.2560557072493217, 2.7545219912743533, 3.2529882752993844, 3.751454559324416, 4.2499208433494475, 4.748387127374479, 5.246853411399511, 5.745319695424542, 6.243785979449573, 6.7422522634746045, 7.240718547499636, 7.739184831524668, 8.2376511155497, 8.73611739957473, 9.234583683599762, 9.733049967624794
   
