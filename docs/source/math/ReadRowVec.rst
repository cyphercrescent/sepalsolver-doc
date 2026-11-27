

ReadRowVec
==========

   Reads a row vector of numbers from a file.
   This method parses a single line of space-separated values from the specified file and constructs a one-dimensional matrix representation.

.. code-block:: csharp
   RowVec ReadRowVec(string filename)

*Parameters:*
   *filename*:   The path to the input file containing the row vector data.

returns

   A one-dimensional matrix representing the row vector read from the file.

.. admonition:: Example 

   Read a row vector from a file named "rowvector_dat.txt":
   
   .. code-block:: csharp
       // import libraries 
       using System;
       using static SepalSolver.Math;
         
       string path = "rowvector_dat.txt";
    
       // Load row vector
       RowVec rowVec = ReadRowVec(path);
    
       // Display contents
       Console.WriteLine(rowVec);
   
   

Ouput

   
   .. terminal::
   
      
         0.4387    0.3816    0.7655    0.7952    0.1869
      
