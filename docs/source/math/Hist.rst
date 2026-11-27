

Hist
====

   Generates a histogram representation of a data vector.
   This method bins the input values into intervals and returns the histogram data,
   including counts per bin, positions (typically bin centers), bin size, and min/max of the data range.
   Suitable for visualizing data distributions.

.. code-block:: csharp

   (List<int> Counts, List<double> Positions, double BinSize, double Vmin, double Vmax) Hist(ColVec V, int bin)

*Parameters:*
   *V*:   A column vector (ColVec) containing the numerical data to be analyzed.
   *bin*:   The number of bins to divide the data range into. More bins provide finer granularity.

returns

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

   
   .. code-block:: text

      Bin Counts: 43, 50, 37, 48, 45, 57, 44, 50, 59, 53, 56, 43, 49, 51, 39, 55, 50, 57, 59, 55
      Bin Centers: 0.2576453491067577, 0.7570820764030542, 1.2565188036993509, 1.7559555309956474, 2.255392258291944, 2.75482898558824, 3.254265712884537, 3.7537024401808337, 4.25313916747713, 4.752575894773426, 5.252012622069723, 5.75144934936602, 6.250886076662316, 6.750322803958613, 7.2497595312549095, 7.749196258551206, 8.248632985847504, 8.7480697131438, 9.247506440440096, 9.746943167736394
