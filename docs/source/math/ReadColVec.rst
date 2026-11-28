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
   
         0.2804
         0.8706
         0.0778
         0.4693
         0.9507
         0.3027
         0.5253
         0.5354
         0.3185
         0.7755
      
