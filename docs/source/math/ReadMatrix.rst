ReadMatrix
==========

Reads a two-dimensional elements in matrix from a file.
This method loads space-separated integers from each line of the specified file and constructs a matrix representation.

.. code-block:: csharp

   Matrix ReadMatrix(string filename)

**Parameters:**

* ``filename``: The path to the input file containing the matrix data.

**Returns:**

A two-dimensional integer array containing the values read from the file.

.. admonition:: Example

   Read a matrix from a file named "matrix.txt":
   
   .. code-block:: csharp
   
      string path = "matrix.txt";
      
      // Load matrix
      Matrix matrix = ReadMatrix(path);
      
      // Display contents
      Console.WriteLine(matrix)
   
   

Ouput

   
   .. code-block::
   
      12  18   3 
      15  25  30 
      
