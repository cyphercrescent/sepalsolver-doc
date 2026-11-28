ReadColVec
==========

Reads a column vector of numbers from a file.
This method parses multiple lines of input from the specified file, with each line representing a single value in the column vector.

.. code-block:: csharp

   ColVec ReadColVec(string filename)

**Parameters:**

* ``filename``: The path to the input file containing the column vector data.

**Returns:**

A one-dimensional matrix representing the column vector read from the file.

.. admonition:: Example

   Read a column vector from a file named "colvector_dat.txt":
   
   .. code-block:: csharp
   
      string path = "colvec.txt";
      
      // Load column vector
      ColVec colVec = ReadColVec(path);
      
      // Output result
      Console.WriteLine(colVec);
   
   

Ouput

   
   .. code-block::
   
         0.4762
         0.9586
         0.3243
         0.6957
         0.5307
         0.8686
         0.7029
         0.4853
         0.7331
         0.4428
      
