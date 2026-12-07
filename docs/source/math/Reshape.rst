Reshape
=======

Reshapes a one-dimensional array of input into a matrix with specified dimensions.
This method returns a output with the given dimensions, populated with the data from the input array.

.. code-block:: csharp

   Matrix Reshape(double[] data, int[] Size)
   Matrix Reshape(double[] data, int M)
   Matrix Reshape(List<double> data, int[] Size)
   Matrix Reshape(Matrix data, int[] Size)
   Matrix Reshape(double[] data, int M, int N)
   Matrix Reshape(List<double> data, int M, int N)
   Matrix Reshape(Matrix data, int M, int N)
   Matrix Reshape(Matrix data, int M)
   Matrix Reshape(ColVec data, int M)

**Parameters:**

* ``data``: The one-dimensional or multi-dimensional array to be reshaped.
* ``Size``: An array containing the dimensions [rows, columns] for the new matrix.
* ``M``: The number of rows in the resulting matrix. When N is omitted, the number of columns is computed as the total number of elements divided by M..
* ``N``: The number of columns in the resulting matrix.

**Returns:**

A output with the specified dimensions.

.. admonition:: Example

   Reshape a one-dimensional array into a 2x3 matrix
   
   .. code-block:: csharp
   
      // Reshape array
      double[] data = [ 1, 2, 3, 4, 5, 6 ];
      int[] size = [ 2, 3 ];
      var result = Reshape(data, size);
      Console.WriteLine(result);
   
   

Ouput

   
   .. code-block::
   
       1   2   3 
       4   5   6 
      
