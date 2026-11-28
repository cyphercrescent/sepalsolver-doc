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
   
      Bin Counts: 59, 44, 61, 57, 47, 48, 44, 40, 47, 60, 32, 60, 42, 64, 41, 51, 57, 55, 44, 47
      Bin Centers: 0.2798512880106889, 0.777556179477986, 1.2752610709452832, 1.7729659624125804, 2.2706708538798774, 2.7683757453471745, 3.266080636814472, 3.763785528281769, 4.261490419749066, 4.759195311216363, 5.25690020268366, 5.754605094150957, 6.252309985618255, 6.750014877085552, 7.247719768552849, 7.745424660020146, 8.243129551487442, 8.740834442954739, 9.238539334422036, 9.736244225889333
   
