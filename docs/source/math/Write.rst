Write
=====

Writes a matrix to a file.
This method serializes the matrix in space-separated format, with each row written on a new line in the target file.

.. code-block:: csharp

   void Write(Matrix A, string filename)

**Parameters:**

* ``A``: The matrix object to be written to the file.
* ``filename``: The path to the output file where the matrix will be saved.

**Returns:**

This method does not return a value (being a void method)

.. admonition:: Example

   Write a matrix to a file named "matrixA.txt":
   
   .. code-block:: csharp
   
      string path = "matrix.txt";
      
      // Create a matrix
      Matrix M = new double[,]{{12, 18, 3}, {15, 25, 30}};
      
      // Write to file
      Write(M, path);
   
.. admonition:: Example

   Since ColVec and RowVec inherrited from a the matrix class, 
   we can use the same method to write them to textfile:
   
   .. code-block:: csharp
   
      // Create your data
      ColVec C = Rand(10);
      RowVec R = Rand(5);
      
      // Write to file
      Write(C, "colvec.txt");
      Write(R, "rowvec.txt");
   
