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
   
      Bin Counts: 56, 57, 56, 55, 48, 40, 62, 51, 42, 48, 35, 55, 58, 31, 46, 44, 46, 54, 61, 55
      Bin Centers: 0.256413490760171, 0.7557222782873009, 1.2550310658144306, 1.7543398533415604, 2.25364864086869, 2.75295742839582, 3.25226621592295, 3.7515750034500797, 4.25088379097721, 4.750192578504339, 5.2495013660314696, 5.7488101535585985, 6.248118941085729, 6.747427728612858, 7.246736516139989, 7.746045303667118, 8.24535409119425, 8.744662878721378, 9.243971666248509, 9.743280453775638
   
