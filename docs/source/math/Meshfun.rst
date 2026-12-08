Meshfun
=======

Applies a scalar function of 2 variables to each elements of a column and row vectors.
This method maps a user-defined function across every element in the input array or matrix and produces a transformed array or matrix of the same size.

.. code-block:: csharp

   Matrix Meshfun(Func<double, double, double> fun, ColVec X, RowVec Y)
   Matrix Meshfun(Func<double, double, double> fun, RowVec X, ColVec Y)
   Matrix Meshfun(Func<double, double, double> fun, double[] X, double[] Y)

**Parameters:**

* ``fun``: A binary function that defines how each pair of elements should be transformed.
* ``X``: The input column vector whose elements will be used as the first argument to the function.
* ``Y``: The input row vector whose elements will be used as the second argument to the function.

**Returns:**

A new matrix with each element equal to the result of applying the function to the corresponding elements of X and Y.

.. admonition:: Example

   Create a mesh grid and apply a function to it:
   
   .. code-block:: csharp
   
      // Create column and row vectors
      ColVec x = new([1.0, 2.0, 3.0]);
      RowVec y = new([4.0, 5.0, 6.0]);
      
      // Apply transformation
      Matrix result = Meshfun((a, b) => a * b, x, y);
      
      // Display result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
       4   5   6 
       8  10  12 
      12  15  18 
      
.. admonition:: Example

   Apply the square root function to a column vector:
   
   .. code-block:: csharp
   
      // Create column vector
      double[] X = [ 1.0, 9.0, 16];
      double[] Y = [4.0, 5.0, 6.0];
      
      // Apply transformation
      var result = Meshfun((x,y)=>Hypot(x,y), X, Y);
      
      // Display result
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
         4.1231    9.8489   16.4924
         5.0990   10.2956   16.7631
         6.0828   10.8167   17.0880
      
