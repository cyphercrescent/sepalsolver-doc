

ReadMatrix
==========

   Reads a two-dimensional elements in matrix from a file.
   This method loads space-separated integers from each line of the specified file and constructs a matrix representation.

.. code-block:: csharp
   Matrix ReadMatrix(string filename)

*Parameters:*
   *filename*:   The path to the input file containing the matrix data.

returns

   A two-dimensional integer array containing the values read from the file.

.. admonition:: Example 

   Read a matrix from a file named "matrix_dat.txt":
   
   .. code-block:: csharp
    
       string path = "matrix_dat.txt";
   
       // Load matrix
       Matrix matrix = ReadMatrix(path);
   
       // Display contents
       Console.WriteLine(matrix)
   
   

Ouput

   
   .. terminal::
   
      
         0.8147    0.0975    0.1576    0.1419    0.6557    0.7577    0.7060
         0.9058    0.2785    0.9706    0.4218    0.0357    0.7431    0.0318
         0.1270    0.5469    0.9572    0.9157    0.8491    0.3922    0.2769
         0.9134    0.9575    0.4854    0.7922    0.9340    0.6555    0.0462
         0.6324    0.9649    0.8003    0.9595    0.6787    0.1712    0.0971
      
