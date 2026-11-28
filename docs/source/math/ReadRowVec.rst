ReadRowVec
==========

Reads a row vector of numbers from a file.
This method parses a single line of space-separated values from the specified file and constructs a one-dimensional matrix representation.

.. code-block:: csharp

   RowVec ReadRowVec(string filename)

**Parameters:**

* ``filename``: The path to the input file containing the row vector data.

**Returns:**

A one-dimensional matrix representing the row vector read from the file.

.. admonition:: Example

   Read a row vector from a file named "rowvector_dat.txt":
   
   .. code-block:: csharp
   
      string path = "rowvec.txt";
      
      // Load row vector
      RowVec rowVec = ReadRowVec(path);
      
      // Display contents
      Console.WriteLine(rowVec);
   
   

Ouput

   
   .. code-block::
   
         0.4465    0.8535    0.6626    0.7821    0.2531
      
