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
   
      Bin Counts: 56, 42, 49, 56, 44, 52, 48, 40, 56, 41, 54, 58, 51, 55, 44, 36, 68, 55, 54, 41
      Bin Centers: 0.2908808763897614, 0.7885283675402568, 1.2861758586907523, 1.7838233498412477, 2.281470840991743, 2.7791183321422386, 3.276765823292734, 3.7744133144432297, 4.272060805593725, 4.769708296744221, 5.267355787894716, 5.765003279045211, 6.262650770195707, 6.760298261346202, 7.257945752496697, 7.755593243647193, 8.253240734797687, 8.750888225948183, 9.248535717098678, 9.746183208249175
   
