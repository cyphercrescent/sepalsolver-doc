

Meshgrid
========

   Generates coordinate matrices from coordinate vectors.
   This method creates two 2D arrays representing all pairs of x and y coordinates from the input vectors, which is often used for evaluating functions over a grid.

.. code-block:: csharp

   (Matrix X, Matrix Y) Meshgrid(ColVec x, ColVec y)
   (Matrix X, Matrix Y) Meshgrid(ColVec x)

*Parameters:*
   *x*:   The vector representing X-axis values.
   *y*:   The vector representing Y-axis values.

returns

   A tuple (X, Y):
   * X: first 2D array contains copies of the x vector arranged in rows.
   * Y: second 2D array contains copies of the y vector arranged in columns.

.. admonition:: Example 

   Generate a 2D grid from x = [1, 2, 3] and y = [10, 20]
   
   .. code-block:: csharp

       // Define input vectors
       ColVec x =new double[]{ 1, 2, 3 };
       ColVec y = new double[] { 10, 20 };
   
       // Call meshgrid function
       var (X, Y) = Meshgrid(x, y);
   
       // Print result
       for (int i = 0; i < Y.Numel; i++) {
           for (int j = 0; j < X.Numel; j++) {
               Console.Write($"({X[i,j]},{Y[i,j]}) ");
           }
           Console.WriteLine();
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 7: Argument 2: cannot convert from 'SepalSolver.ColVec' to 'SepalSolver.RowVec'
