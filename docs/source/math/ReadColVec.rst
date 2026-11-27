

ReadColVec
==========

   Reads a column vector of numbers from a file.
   This method parses multiple lines of input from the specified file, with each line representing a single value in the column vector.

.. code-block:: csharp
   ColVec ReadColVec(string filename)

*Parameters:*
   *filename*:   The path to the input file containing the column vector data.

returns

   A one-dimensional matrix representing the column vector read from the file.

.. admonition:: Example 

   Read a column vector from a file named "colvector_dat.txt":
   
   .. code-block:: csharp
       // import libraries 
       using System;
       using static SepalSolver.Math;
         
       string path = "colvector_dat.txt";
   
       // Load column vector
       ColVec colVec = ReadColVec(path);
   
       // Output result
       Console.WriteLine(colVec);
   
   

Ouput

   
   .. terminal::
   
      
         0.8235
         0.6948
         0.3171
         0.9502
         0.0344
      
