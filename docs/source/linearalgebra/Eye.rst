Eye
===

Creates an identity matrix of size N x N with ones on the main diagonal and zeros elsewhere.
This function generates a square matrix where all diagonal elements are 1.0 and all off-diagonal elements are 0.0.

.. code-block:: csharp

Matrix Eye(int N)
Matrix Eye(int[] Size)
Matrix Eye(int M, int N)

Ouput

.. code-block::

❌ Syntax Error in Documentation:
Line 1: ; expected
Line 2: ; expected
Line 3: ; expected

**Parameters:**

* ``N``: The size of the square identity matrix. Must be a positive integer greater than zero.

**Returns:**

A square Matrix of size N x N with ones on the main diagonal and zeros elsewhere, representing the identity matrix.

.. admonition:: Example

   Create a 3x3 identity matrix:
   
   .. code-block:: csharp
   
      // Create a 3x3 identity matrix
      int N = 3;
      
      // Generate the identity matrix
      Matrix result = Eye(N);
      
      // Output the result
      Console.WriteLine($"3x3 Identity matrix:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      3x3 Identity matrix:
      
       1   0   0 
       0   1   0 
       0   0   1 
      
.. admonition:: Example

   Create a 4x4 identity matrix:
   
   .. code-block:: csharp
   
      // Create a 4x4 identity matrix
      int size = 4;
      
      // Generate the identity matrix
      Matrix result = Eye(size);
      
      // Output the result
      Console.WriteLine($"4x4 Identity matrix:\n{result}")
   
   

Ouput

   
   .. code-block::
   
      4x4 Identity matrix:
      
       1   0   0   0 
       0   1   0   0 
       0   0   1   0 
       0   0   0   1 
      
