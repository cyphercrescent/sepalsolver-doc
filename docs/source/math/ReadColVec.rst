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
   
         0.9470
         0.2675
         0.1548
         0.2909
         0.0003
         0.3585
         0.2361
         0.8375
         0.7677
         0.8383
      
