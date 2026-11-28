

Hist
====

   Generates a histogram representation of a data vector.
   This method bins the input values into intervals and returns the histogram data,
   including counts per bin, positions (typically bin centers), bin size, and min/max of the data range.
   Suitable for visualizing data distributions.

.. code-block:: csharp

   (List<int> Counts, List<double> Positions, double BinSize, double Vmin, double Vmax) Hist(ColVec V, int bin)

*Parameters:*
   *V*:   A column vector (ColVec) containing the numerical data to be analyzed.
   *bin*:   The number of bins to divide the data range into. More bins provide finer granularity.

returns

   A tuple (Counts, Positions, BinSize, Vmin, Vmax):
   * Counts: Number of elements in each bin
   * Positions: Center positions of each bin
   * BinSize: Width of each bin
   * Vmin: Minimum value in the dataset
   * Vmax: Maximum value in the dataset

.. admonition:: Example 

   Create a histogram of 1,000 samples drawn from a normal distribution.
   
   .. code-block:: csharp

       // Generate sample data
       var rand = new Random();
       var data = Enumerable.Range(0, 1000).Select(_ => rand.NextDouble() * 10).ToList();
       var vector = new ColVec(data);
   
       // Compute histogram
       var result = Hist(vector, 20);
   
       Console.WriteLine("Bin Counts: " + string.Join(", ", result.Counts));
       Console.WriteLine("Bin Centers: " + string.Join(", ", result.Positions));
   
   

Ouput

   
   .. code-block:: text

      Bin Counts: 57, 56, 41, 56, 49, 42, 52, 50, 45, 60, 43, 43, 45, 49, 62, 53, 46, 55, 50, 46
      Bin Centers: 0.2659282134545904, 0.7630561255358014, 1.2601840376170124, 1.7573119496982235, 2.2544398617794346, 2.7515677738606454, 3.2486956859418563, 3.745823598023067, 4.2429515101042785, 4.740079422185489, 5.2372073342667, 5.734335246347912, 6.231463158429122, 6.728591070510333, 7.225718982591545, 7.722846894672755, 8.219974806753966, 8.717102718835177, 9.214230630916388, 9.711358542997598


Meshgrid
========

   Generates coordinate matrices from coordinate vectors.
   This method creates two 2D arrays representing all pairs of x and y coordinates from the input vectors, which is often used for evaluating functions over a grid.

.. code-block:: csharp

   (Matrix X, Matrix Y) Meshgrid(ColVec x, ColVec y)
   (Matrix X, Matrix Y) Meshgrid(ColVec x)

*Parameters:*
   *x*:   The vector representing X-axis values.
   *y*:   The vector representing Y-axis values.

returns

   A tuple (X, Y):
   * X: first 2D array contains copies of the x vector arranged in rows.
   * Y: second 2D array contains copies of the y vector arranged in columns.

.. admonition:: Example 

   Generate a 2D grid from x = [1, 2, 3] and y = [10, 20]
   
   .. code-block:: csharp

       // Define input vectors
       ColVec x =new double[]{ 1, 2, 3 };
       ColVec y = new double[] { 10, 20 };
   
       // Call meshgrid function
       var (X, Y) = Meshgrid(x, y);
   
       // Print result
       for (int i = 0; i < Y.Numel; i++) {
           for (int j = 0; j < X.Numel; j++) {
               Console.Write($"({X[i,j]},{Y[i,j]}) ");
           }
           Console.WriteLine();
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 7: Argument 2: cannot convert from 'SepalSolver.ColVec' to 'SepalSolver.RowVec'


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

   
   .. code-block:: text

         0.8147    0.0975    0.1576    0.1419    0.6557    0.7577    0.7060
         0.9058    0.2785    0.9706    0.4218    0.0357    0.7431    0.0318
         0.1270    0.5469    0.9572    0.9157    0.8491    0.3922    0.2769
         0.9134    0.9575    0.4854    0.7922    0.9340    0.6555    0.0462
         0.6324    0.9649    0.8003    0.9595    0.6787    0.1712    0.0971
      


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

   
   .. code-block:: text

         0.4387    0.3816    0.7655    0.7952    0.1869
      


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

   
   .. code-block:: text

         0.8235
         0.6948
         0.3171
         0.9502
         0.0344
      


WriteMatrix
===========

   Writes a two-dimensional matrix of integers to a file.
   This method serializes the matrix in space-separated format, with each row written on a new line in the target file.

.. code-block:: csharp

   void WriteMatrix(Matrix A, string filename)

*Parameters:*
   *A*:   The matrix object to be written to the file.
   *filename*:   The path to the output file where the matrix will be saved.

returns

   This method does not return a value (being a void method)

.. admonition:: Example 

   Write a matrix to a file named "matrixA.txt":
   
   .. code-block:: csharp

       // import libraries 
       using System;
       using static SepalSolver.Math;
         
       string path = "matrixA.txt";
   
       // Create a matrix
       Matrix A = new double[,]{{12, 18, 3}, {15, 25, 30}};
   
       // Write to file
       WriteMatrix(A, path);


All
===

   Determines whether all values in a one-dimensional or two-dimensional array are true.
   This method checks each element in the input array and returns true only if all values are true; otherwise, false.

.. code-block:: csharp

   bool All(bool[] A)
   bool All(bool[,] A)

*Parameters:*
   *A*:   The array of Boolean values to evaluate.

returns

   True, if all elements in the array are true; otherwise, false.

.. admonition:: Example 

   Check if all values in a Boolean array or matrix are true:
   
   .. code-block:: csharp

       // import libraries 
       using System;
       using static SepalSolver.Math;
       
       bool[] flags = { true, true, true };
   
       // Evaluate
       bool result = All(flags);
   
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      True


Any
===

   Determines whether any value in a one-dimensional or two-dimensional array is true.
   This method checks each element in the input array and returns true if at least one value is true; otherwise, false.

.. code-block:: csharp

   bool Any(bool[] A)
   bool Any(bool[,] A)

*Parameters:*
   *A*:   The array of Boolean values to evaluate.

returns

   True, if at least one element in the array is true; otherwise, false.

.. admonition:: Example 

   Check if any value in an array or matrix is true
   
   .. code-block:: csharp

       bool[] flags = { false, false, true };
   
       // Evaluate
       bool result = Any(flags);
   
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      True


Find
====

   Returns the indices of true values in a Boolean array or matrix, up to a maximum of k matches.
   This method scans the input array and collects the positions of all values that evaluate to true, up to the specified limit.

.. code-block:: csharp

   Indexer Find(bool[] A, int k = int.MaxValue)
   Indexer Find(bool[,] A, int k = int.MaxValue)

*Parameters:*
   *A*:   The Boolean array to search for matching true entries.
   *k*:   The maximum number of matching indices to return. Defaults to int.MaxValue if not specified.

returns

   An Indexer object representing the index where the array values are true, up to a maximum of k entries.

.. admonition:: Example 

   Find up to 3 indices where values are true:
   
   .. code-block:: csharp

       bool[] mask = { false, true, false, true, true, true };
   
       // Find first 3 matching indices
       Indexer result = Find(mask, 3);
   
       // Display result
       foreach (int i in result)
           Console.Write(i + " ");
   
   

Ouput

   
   .. code-block:: text

      1 3 4 


DivRem
======

   Computes the quotient and remainder of integer division.
   This method performs an integer division of a dividend, a by a divisor, b and returns both the quotient and remainder as a tuple.

.. code-block:: csharp

   (int, int) DivRem(int a, int b)

*Parameters:*
   *a*:   The dividend—value to be divided.
   *b*:   The divisor—value by which to divide.

returns

   A tuple containing the integer quotient and remainder:(quotient, remainder).

.. admonition:: Example 

   Divide 17 by 5 and get both the quotient and remainder:
   
   .. code-block:: csharp

       // Perform division
       (int q, int r) = DivRem(17, 5);
   
       Console.WriteLine($"Quotient: {q}, Remainder: {r}");
   
   

Ouput

   
   .. code-block:: text

      Quotient: 3, Remainder: 2


Num2Str
=======

   Converts a double-precision floating-point number to its string representation.
   This method transforms the numeric input into a human-readable string format, suitable for display or formatting purposes.

.. code-block:: csharp

   string Num2Str(double num)
   string Num2Str(int num)
   string Num2Str(Complex num)

*Parameters:*
   *num*:   The <c>double</c> value to be converted.

returns

   A <c>string</c> that represents the given double-precision number.

.. admonition:: Example 

   Convert a double value to a string:
   
   .. code-block:: csharp

       double pi = 3.14159;
       string result = Num2Str(pi);
   
       Console.WriteLine($"Pi as string: {result}");
   
   

Ouput

   
   .. code-block:: text

      Pi as string:    3.1416


Arrayfun
========

   Applies a scalar function to each element of a column vector or row vector or matrix.
   This method maps a user-defined function across every element in the input array or matrix and produces a transformed array or matrix of the same size.

.. code-block:: csharp

   ColVec Arrayfun(Func<double, double> fun, ColVec X)
   ColVec Arrayfun(Func<double, double, double> fun, ColVec X, ColVec Y)
   RowVec Arrayfun(Func<double, double> fun, RowVec X)
   RowVec Arrayfun(Func<double, double, double> fun, RowVec X, RowVec Y)
   Matrix Arrayfun(Func<double, double> fun, Matrix X)
   Matrix Arrayfun(Func<double, double, double> fun, Matrix X, Matrix Y)

*Parameters:*
   *fun*:   A unary function that defines how each element should be transformed.
   *X*:   The input column vector or row vector or matrix whose elements will be transformed.
   *Y*:   The second column vector or row vector or matrix of input values.

returns

   A new array or matrix with each element equal to function of inputed values where variable x is the corresponding element in variable X.

.. admonition:: Example 

   Apply the square root function to a column vector:
   
   .. code-block:: csharp

       // Create column vector
       ColVec vec = new double[] { 1.0, 9.0, 16 64.0 };
   
       // Apply transformation
       ColVec result = Arrayfun(Sqrt, vec);
   
       // Display result
       for (int i = 0; i < result.Rows; i++)
           Console.WriteLine(result[i, 0]);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 2: Syntax error, ',' expected


Meshfun
=======

   Applies a scalar function of 2 variables to each elements of a column and row vectors.
   This method maps a user-defined function across every element in the input array or matrix and produces a transformed array or matrix of the same size.

.. code-block:: csharp

   Matrix Meshfun(Func<double, double, double> fun, ColVec X, RowVec Y)
   Matrix Meshfun(Func<double, double, double> fun, RowVec X, ColVec Y)
   Matrix Meshfun(Func<double, double, double> fun, double[] X, double[] Y)

*Parameters:*
   *fun*:   A binary function that defines how each pair of elements should be transformed.
   *X*:   The input column vector whose elements will be used as the first argument to the function.
   *Y*:   The input row vector whose elements will be used as the second argument to the function.

returns

   A new matrix with each element equal to the result of applying the function to the corresponding elements of X and Y.

.. admonition:: Example 

   Create a mesh grid and apply a function to it:
   
   .. code-block:: csharp

       // Create column and row vectors
       ColVec x = new([1.0, 2.0, 3.0]);
       RowVec y = new([4.0, 5.0, 6.0]);
   
       // Apply transformation
       Matrix result = Meshfun((a, b) => a * b, x, y);
   
       // Display result
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

       4   5   6 
       8  10  12 
      12  15  18 
      

.. admonition:: Example 

   Apply the square root function to a column vector:
   
   .. code-block:: csharp

       // Create column vector
       double[] X = [ 1.0, 9.0, 16 64.0];
       double[] Y = [4.0, 5.0, 6.0];
   
       // Apply transformation
       var result = Meshfun((x,y)=>Hypot(x,y), X, Y);
   
       // Display result
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 2: Syntax error, ',' expected


Reshape
=======

   Reshapes a one-dimensional array of input into a matrix with specified dimensions.
   This method returns a output with the given dimensions, populated with the data from the input array.

.. code-block:: csharp

   Matrix Reshape(double[] data, int[] Size)
   Matrix Reshape(List<double> data, int[] Size)
   Matrix Reshape(Matrix data, int[] Size)

*Parameters:*
   *data*:   The one-dimensional or multi-dimensional array to be reshaped.
   *Size*:   An array containing the dimensions [rows, columns] for the new matrix.

returns

   A output with the specified dimensions.

.. admonition:: Example 

   Reshape a one-dimensional array into a 2x3 matrix
   
   .. code-block:: csharp

       // Reshape array
       double[] data = [ 1, 2, 3, 4, 5, 6 ];
       int[] size = [ 2, 3 ];
       var result = Reshape(data, size);
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

       1   2   3 
       4   5   6 
      


Hypot
=====

   Calculates the length of the hypotenuse of a right-angled triangle given the lengths of the other two sides.This method computes z = Sqrt(Pow(x, 2) + Pow(y, 2)) by avoiding underflow and overflow.

   .. math::

      \text{hypot}(x,y) = \sqrt{x^2 + y^2}
   

.. code-block:: csharp

   double Hypot(double x, double y)
   ColVec Hypot(ColVec x, double y)
   ColVec Hypot(double x, ColVec y)
   RowVec Hypot(RowVec x, double y)
   RowVec Hypot(double x, RowVec y)
   Matrix Hypot(Matrix x, double y)
   Matrix Hypot(double x, Matrix y)
   ColVec Hypot(ColVec x, ColVec y)
   RowVec Hypot(RowVec x, RowVec y)
   Matrix Hypot(Matrix x, Matrix y)
   Matrix Hypot(RowVec x, ColVec y)
   Matrix Hypot(ColVec x, RowVec y)
   Matrix Hypot(RowVec x, Matrix y)
   Matrix Hypot(Matrix x, RowVec y)
   Matrix Hypot(Matrix x, ColVec y)
   Matrix Hypot(ColVec x, Matrix y)

*Parameters:*
   *x*:   The length of one side of the triangle.
   *y*:   The length of the other side of the triangle.

returns

   The length of the hypotenuse.

.. admonition:: Example 

   Compute the hypotenus of a triangle with sides 3 and 4
   
   .. code-block:: csharp

       // Compute the hypotenus
       var hypotenuse = Hypot(3, 4);
       Console.WriteLine(hypotenuse);
   
   

Ouput

   
   .. code-block:: text

      5

.. admonition:: Example 

   Compute the hypotenus of a triangle with sides :math:`[2,3,4,5]` and :math:`[7,6]^T`
   
   .. code-block:: csharp

       // Compute the hypotenus
       RowVec X = new([2,3,4,5]);
       ColVec Y = new([7,6]);
       var hypotenuse = Hypot(X, Y);
       Console.WriteLine(hypotenuse); 
   
   

Ouput

   
   .. code-block:: text

         7.2801    7.6158    8.0623    8.6023
         6.3246    6.7082    7.2111    7.8102
      


Abs
===

   Calculates the absolute value of an input.
   This method returns the absolute value of the given input, which is the non-negative value of the input without regard to its sign.

.. code-block:: csharp

   int Abs(int x)
   double Abs(double x)
   double Abs(Complex x)
   Matrix Abs(Matrix x)
   ColVec Abs(ColVec x)
   RowVec Abs(RowVec x)
   SparseMatrix Abs(SparseMatrix x)
   SparseColVec Abs(SparseColVec x)
   SparseRowVec Abs(SparseRowVec x)

*Parameters:*
   *x*:   The scalar, complex number, vector, or matrix to evaluate.

returns

   The computed absolute value, complex magnitude, or transformed collection.

.. admonition:: Example 

   
   .. code-block:: csharp

    // 1. Scalar &amp; Complex
    double val = -12.34;
    Console.WriteLine($"Abs(val) = {Abs(val)}");
   
    Complex z = new(3, -4);
    Console.WriteLine($"Abs(z) = {Abs(z)}");
   
    // 2. Dense Vector &amp; Matrix
    ColVec v = new([ -1.0, 2.5, -7.2 ]);
    Console.WriteLine($"Abs(v) = {Abs(v)}");
   
    Matrix A = new([
        [-1.5,  2.0],
        [ 3.2, -4.8]
    ]);
    Console.WriteLine($"Abs(A) = {Abs(A)}");
   
    // 3. Sparse Matrix
    SparseMatrix S = SparseMatrix.Eye(1000) * -5.0;
    Console.WriteLine($"Abs(S) = {Abs(S)}");
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 12: The call is ambiguous between the following methods or properties: 'SepalSolver.Matrix.Matrix(System.Collections.Generic.List<double[]>)' and 'SepalSolver.Matrix.Matrix(System.ReadOnlySpan<double[]>)'


Flatten
=======

*Parameters:*
   *A*:   2D array to be flattened

returns



Zeros
=====

   Generates a one-dimensional  0r two-dimensional array of zeros with specified dimensions.
   This method creates a vector of M rows or matrix of M rows and N columns, where every element is initialized to zero.

.. code-block:: csharp

   double[] Zeros(int N)
   double[,] Zeros(int M, int N)
   double[,] Zeros(int[] S)

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   The number of equal columns and rows in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with zeros.

.. admonition:: Example 

   Create a 3x4 matrix of zeros:
   
   .. code-block:: csharp

       // Generate 4 by 3 matrix 
       Matrix zeros = Zeros(3, 4);
   
       // Display matrix
       Console.WriteLine(zeros);
   
   

Ouput

   
   .. code-block:: text

       0   0   0   0 
       0   0   0   0 
       0   0   0   0 
      


Ones
====

   Generates a two-dimensional array of ones with specified dimensions.
   This method creates a matrix of M rows and N columns, where every element is initialized to 1.0.

.. code-block:: csharp

   double[] Ones(int M)
   double[,] Ones(int M, int N)
   double[,] Ones(int[] S) 

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with ones.

.. admonition:: Example 

   Create a 2x3 matrix of ones:
   
   .. code-block:: csharp

       //Generate Matrix 2 by 3 with all the element has 1.0
       Matrix ones = Ones(2, 3);
   
       // Display matrix
       Console.WriteLine(ones);
       
   
   

Ouput

   
   .. code-block:: text

       1   1   1 
       1   1   1 
      


NaNs
====

   Generates a two-dimensional array of NaN with specified dimensions.
   This method creates a matrix of M rows and N columns, where every element is initialized to 1.0.

.. code-block:: csharp

   double[] NaNs(int M)
   double[,] NaNs(int M, int N)
   double[,] NaNs(int[] S) 

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   An array of vector of size M or matrix of size M by N filled with ones.

.. admonition:: Example 

   Create a 2x3 matrix of ones:
   
   .. code-block:: csharp

       //Generate Matrix 2 by 3 with all the element has NaN
       Matrix nans = NaNs(2, 3);
   
       // Display matrix
       Console.WriteLine(nans);
       
   
   

Ouput

   
   .. code-block:: text

            NaN       NaN       NaN
            NaN       NaN       NaN
      


Repmat
======

   Replicates a scalar value across a one-dimensional array or two-dimensional matrix of specified size.
   This method returns a vector of size M or matrix of size M x N in which every element is initialized to the scalar value <c>A</c>.
   
   .. code-block:: csharp

      double[] Repmat(double A, int M)
      double[,] Repmat(double A, int M, int N)
      double[,] Repmat(double A, int[] S)
      Matrix Repmat(Matrix A, int M, int N)
      Matrix Repmat(Matrix A, int[] S)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: ; expected
      Line 4: ; expected
      Line 5: ; expected

*Parameters:*
   *A*:   The scalar value or matrix to replicate.
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *S*:   Array of integer rows and columns in the resulting matrix.

returns

   A matrix of dimensions M x N where all values are equal to A.

.. admonition:: Example 

   Create a 2x4 matrix filled with the value 3.14:
   
   .. code-block:: csharp

       // Replicate all elements of a matrix same.
       Matrix replicated = Repmat(pi, 2, 4);
   
       // Display matrix
       Console.WriteLine(replicated);
       
   
   

Ouput

   
   .. code-block:: text

         3.1416    3.1416    3.1416    3.1416
         3.1416    3.1416    3.1416    3.1416
      


Repelem
=======

   Replicates each element of a matrix a specified number of times along both axes.
   This method expands the input matrix by repeating each element M times row-wise (vertically) and N times column-wise (horizontally), returning the result as a new Matrix with repetitive elements.

.. code-block:: csharp

   Matrix Repelem(Matrix A, int M, int N)

*Parameters:*
   *A*:   The input matrix whose elements will be replicated.
   *M*:   The number of times to repeat each element along the row (vertical) direction.
   *N*:   The number of times to repeat each element along the column (horizontal) direction.

returns

   A new Matrix instance containing the expanded result with replicated elements.

.. admonition:: Example 

   Create a 4x6 matrix by replicating a 2x2 matrix:
   
   .. code-block:: csharp

       // Create a 2 by 2 matrix
       Matrix A  = new double[,]{{1, 2},{3,4}};
   
       // Apply element-wise replication
       Matrix expanded = Repelem(A, 2, 3);
   
       // Display result
       Console.WriteLine(expanded);
   
   

Ouput

   
   .. code-block:: text

       1   1   1   2   2   2 
       1   1   1   2   2   2 
       3   3   3   4   4   4 
       3   3   3   4   4   4 
      


Kron
====

   Computes the Kronecker product of two matrices.
   This method generates a block matrix by multiplying each element of matrix X by the entire matrix Y, preserving the structure of X.

.. code-block:: csharp

   Matrix Kron(Matrix X, Matrix Y)

*Parameters:*
   *X*:   The first matrix (left operand) of the Kronecker product.
   *Y*:   The second matrix (right operand) of the Kronecker product.

returns

   A Matrix representing the Kronecker product of X and Y.

.. admonition:: Example 

   Compute the Kronecker product of two 2x2 matrices:
   
   .. code-block:: csharp

       // create a 2 by 2 matrix
       Matrix A = new double[,]{{1, 2},{3, 4}};;
         
       // create a 2 by 2 matrix
       Matrix B = new double[,]{{0, 5},{6, 7}};
   
       // Compute Kronecker product
       Matrix result = Kron(A, B);
   
       // Display result
       Console.WriteLine(result);
   
   

Ouput

   
   .. code-block:: text

       0   5   0  10 
       6   7  12  14 
       0  15   0  20 
      18  21  24  28 
      


Rand
====

   Generates a one-dimensional or two-dimensional matrix of random double-precision values between 0.0 (inclusive) and 1.0 (exclusive).
   This method creates a matrix with M rows and N columns, where each element is independently sampled from a uniform distribution.

.. code-block:: csharp

   double[] Rand(int N)
   double[,] Rand(int M, int N)
   double[,] Rand(int[] Size)

*Parameters:*
   *M*:   The number of rows in the output matrix.
   *N*:   The number of columns in the output matrix.
   *Size*:   A vector of two integer elements.

returns

   An array (vector) of size M or matrix of size M x N populated with random values in the range [0.0, 1.0).

.. admonition:: Example 

   Create a 3x3 matrix of random doubles:
   
   .. code-block:: csharp

       Matrix randomMatrix = Rand(3, 3);
   
       // Print matrix contents
       Console.WriteLine(randomMatrix);
   
   

Ouput

   
   .. code-block:: text

         0.7150    0.5224    0.7410
         0.8622    0.2624    0.8735
         0.2048    0.7475    0.6339
      


Randn
=====

   Generates an array (Vector) or matrix of normally distributed random double values.
   This method creates a vector of size M or M * N matrix with each element independently sampled from a normal distribution characterized by the specified <c>mean</c> and <c>standard deviation</c>.

.. code-block:: csharp

   double[] Randn(int N, double mean = 0, double std = 1)
   double[,] Randn(int M, int N, double mean = 0, double standardDeviation = 1)
   double[,] Randn(int[] Size, double mean = 0, double std = 1) => Randn(Size[0], Size[1], mean, std);

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *mean*:   The mean (μ) of the normal distribution. Default is 0.
   *standardDeviation*:   The standard deviation (σ) of the normal distribution. Default is 1.

returns

   An array (vector) of size M or matrix of dimensions M x N filled with normally distributed random values.

.. admonition:: Example 

   Create a 2x3 matrix sampled from N(5, 2²):
   
   .. code-block:: csharp

       Matrix randval = Randn(2, 3, 5.0, 2.0);
   
       // Display result
       Console.WriteLine(randval)
   
   

Ouput

   
   .. code-block:: text

         3.2927    1.5270    6.5420
         2.6876    6.3359    9.1726
      


Randt
=====

   Generates a matrix of random double values from a triangular distribution.
   This method creates an M x N matrix where each element is independently sampled from a triangular distribution defined by minimum bound value, mode of distribution likely, and maximum bound value.

.. code-block:: csharp

   double[] Randt(int N, double min = 0.0, double likely = 0.5, double max = 1.0)
   double[,] Randt(int M, int N, double min = 0.0, double likely = 0.5, double max = 1.0)
   double[,] Randt(int[] Size, double min = 0.0, double likely = 0.5, double max = 1.0) => RandTri(Size[0], Size[1], min, likely, max)

*Parameters:*
   *M*:   The number of rows in the resulting matrix.
   *N*:   The number of columns in the resulting matrix.
   *min*:   The minimum value of the triangular distribution (lower bound).
   *likely*:   The most likely (mode) value of the triangular distribution.
   *max*:   The maximum value of the triangular distribution (upper bound).

returns

   An array (vector) of dimension M or matrix of dimensions M x N populated with random values drawn from the specified triangular distribution.

.. admonition:: Example 

   Create a 2x3 matrix sampled from a triangular distribution between 10 and 20 with a peak at 15:
   
   .. code-block:: csharp

       Matrix triMatrix = Randt(2, 3, 10, 15, 20);
   
       // Display result// Display result
       Console.WriteLine(triMatrix);
   
   

Ouput

   
   .. code-block:: text

        12.7237   16.1557   12.1555
        16.3891   12.7132   12.5621
      
   <terminal>
   13.2676   15.2280   17.8264
   13.2270   11.4989   17.5193
   </terminal>


Linspace
========

   Generates a linearly spaced array of double values between two endpoints.
   This method produces a one-dimensional array of N evenly spaced values from a to b, inclusive. If N is 1, the array contains just a.

.. code-block:: csharp

   double[] Linspace(double a, double b, int N = 100)

*Parameters:*
   *a*:   The starting value of the range.
   *b*:   The ending value of the range.
   *N*:   The number of evenly spaced points to generate. Default is 100.

returns

   An array containing N linearly spaced values between a and b.

.. admonition:: Example 

   Generate 10 points from -1 to 1:
   
   .. code-block:: csharp

       //Generate point from -1 to 1
       RowVec line = Linspace(-1.0, 1.0, 10);
   
       // Display result
       Console.WriteLine(line);
   
   

Ouput

   
   .. code-block:: text

        -1.0000   -0.7778   -0.5556   -0.3333   -0.1111    0.1111    0.3333    0.5556    0.7778    1.0000
      
   <terminal>
   -1.0000   -0.7778   -0.5556   -0.3333   -0.1111    0.1111    0.3333    0.5556    0.7778    1.0000
   </terminal>


Logspace
========

   Generates a logarithmically spaced array of double values between powers of 10.
   This method creates a one-dimensional array with N values spaced evenly on a logarithmic scale, ranging from <c>10^a</c> to <c>10^b</c>, inclusive.

.. code-block:: csharp

   double[] Logspace(double a, double b, int N = 100)

*Parameters:*
   *a*:   The base-10 exponent of the starting value (10^a).
   *b*:   The base-10 exponent of the ending value (10^b).
   *N*:   The number of points to generate. Default is 100.

returns

   An array of N values logarithmically spaced between 10^a and 10^b.

.. admonition:: Example 

   Generate 5 values from 10⁰ to 10²:
   
   .. code-block:: csharp

       // Generate logarithmically space between 1 and 100 inclusive
       RowVec freqs = Logspace(0, 2, 5);
   
       // Display result,
       Console.WriteLine(freqs);
   
   

Ouput

   
   .. code-block:: text

         1.0000    3.1623   10.0000   31.6228  100.0000
      


Interp1
=======

   Performs one-dimensional linear interpolation.
   This method estimates the output value at a query point <c>x</c> by linearly interpolating between known data points in <c>X</c> and corresponding values in <c>Y</c>.

.. code-block:: csharp

   double Interp1(ColVec X, ColVec Y, double x)
   ColVec Interp1(ColVec X, ColVec Y, ColVec x)
   double Interp1(RowVec X, RowVec Y, double x)
   RowVec Interp1(RowVec X, RowVec Y, RowVec x)
   RowVec Interp1(ColVec X, Matrix Y, double x)
   ColVec Interp1(RowVec X, Matrix Y, double x)
   double Interp2(ColVec X, RowVec Y, Matrix Z, double x, double y)

*Parameters:*
   *X*:   A column vector containing the known x-coordinates, which must be sorted in ascending order.
   *Y*:   A column vector containing the corresponding y-values.
   *x*:   The x-value at which to evaluate the interpolated result.

returns

   A scalar value representing the linearly interpolated value at the given point x.

.. admonition:: Example 

   Estimate a y-value at x = 1.5 from lookup data using linear interpolation:

   .. math::

      \begin{array}{rl}
      &X = 0.0,   1.0,   2.0,   3.0 \\
      &Y = 0.0,   10.0,  20.0,  30.0 \\   
      \end{array}
   
   .. code-block:: csharp

       // import libraries 
       using System;
       using static SepalSolver.Math;
    
       ColVec X = new double[]{ 0.0, 1.0, 2.0, 3.0 };
       ColVec Y = new double[]{ 0.0, 10.0, 20.0, 30.0 };
   
       double x = 1.5;
       double y = Interp1(X, Y, x);
   
       Console.WriteLine($"Interpolated value at x=1.5: {y}");
   
   

Ouput

   
   .. code-block:: text

      Interpolated value at x=1.5: 15


Hcart
=====

   Horizontally concatenates a scalar with a row vector. Also concatenates a matrix with a matrix. The two matrices must have equal row count.
   This method concatenate a scalar value to a vector or matrix to a matrix and other combination returning a new vector or matrix with an additional leading element.
   
   .. code-block:: csharp

      RowVec Hcart(double a, RowVec B)
      RowVec Hcart(RowVec A, double b)
      RowVec Hcart(RowVec A, RowVec B
      RowVec Hcart(RowVec A, params RowVec[] RowVecs)
      Matrix Hcart(Matrix A, Matrix B)
      Matrix Hcart(Matrix A, params Matrix[] Matrices)
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 1: ; expected
      Line 2: ; expected
      Line 3: Syntax error, ',' expected
      Line 4: Syntax error, ',' expected
      Line 4: Type expected
      Line 4: ) expected
      Line 4: Identifier expected
      Line 4: Syntax error, ',' expected
      Line 4: ; expected
      Line 5: ; expected
      Line 6: ; expected

*Parameters:*
   *a, b*:   The scalar value to prepend.
   *A, B*:   The input array (row or column vector) or matrix to which a will be prepended.

returns

   A vector or matrix consisting of concatenated values.

.. admonition:: Example 

   Concatenate the value 1.0 to a row vector:
   
   .. code-block:: csharp

       // Create a row vector
       RowVec B = new double[] { 2.0, 3.0, 4.0 };
       
       // Concatenate the scaler value and the vector together.
       RowVec result = Hcart(1.0, B);
       
       // Output the result
       console.writeline($"The concatenated matrix is: {rows}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context
      Line 8: The name 'rows' does not exist in the current context

.. admonition:: Example 

   Horizontally concatenate two 2x2 matrices:
   
   .. code-block:: csharp

       // Create a 2 by 2 matrix
       Matrix A = new double[,] {
           { 1, 2 },
           { 3, 4 }
       };
       
       // Create a 2 by 2 matrix
       Matrix B = new double[,] {
           { 5, 6 },
           { 7, 8 }
       };
       Concatenate the two matrix together
       Matrix result = Hcart(A, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 13: ; expected
      Line 13: ; expected
      Line 14: ; expected


Vcart
=====

   Vertically concatenates a scalar with a column vector or concatenates a matrix with a matrix. The two matrices must equal column count.
   concatenate a scalar value to a vector or matrix to a matrix and other combination returning a new vector or matrix with an additional leading element. 

.. code-block:: csharp

   ColVec Vcart(double a, ColVec B)
   ColVec Vcart(ColVec A, double b)
   ColVec Vcart(ColVec A, ColVec B)
   ColVec Vcart(ColVec A, params ColVec[] ColVecs)
   Matrix Vcart(Matrix A, Matrix B)
   Matrix Vcart(Matrix A, params Matrix[] Matrices)

*Parameters:*
   *a, b*:   The scalar value to be placed at the top or below of the resulting vector.
   *A, B*:   The input column vector or matrix whose elements will appear before or after a.

returns

   A vector or matrix consisting of a followed by the entries of B.

.. admonition:: Example 

   Prepend a scalar to a column vector:
   
   .. code-block:: csharp

       // Create a vector
       ColVec B = new double[] { 2.0, 3.0, 4.0 };
       
       // Concatenate the scalar value and the vector together
       ColVec result = Vcart(1.0, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 8: The name 'console' does not exist in the current context

.. admonition:: Example 

   Vertically concatenate two 2x2 matrices:
   
   .. code-block:: csharp

       // Create 2 by 2 matrix
       Matrix A = new Matrix(new double[,] {
           { 1, 2 },
           { 3, 4 }
       });
       // Create 2 by 2 matrix
       Matrix B = new Matrix(new double[,] {
           { 5, 6 },
           { 7, 8 }
       });
   
       //Concatenate the two matrices
       Matrix result = Vcart(A, B);
   
       // Output the result
       console.writeline($"The concatenated matrix is: {result}")
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 17: The name 'console' does not exist in the current context


Pow
===

   Raises a real or complex numbers or elements in a vector or matrix to the power of another.
   This method computes the result of raising x to the power n, returning x^n.

.. code-block:: csharp

   Pow(double x, double n)
   Pow(Complex x, double n)
   Pow(double x, Complex n)
   Pow(Complex x, Complex n)

*Parameters:*
   *x*:   The base value.
   *n*:   The exponent value (can be negative, fractional, or zero).

returns

   A value(s) representing x raised to the power n.

.. admonition:: Example 

   Compute 2 raised to the power 3:
   
   .. code-block:: csharp

       // Raise 2 to the power of 3
       double result = Pow(2.0, 3.0);
       Console.WriteLine($"2³ = {result}");
   
   

Ouput

   
   .. code-block:: text

      2³ = 8


Diff
====

   Computes the first-order discrete difference of a one-dimensional or two-dimensional array.
   This method returns a new array where each element is the difference between consecutive elements of the input array X.

.. code-block:: csharp

   double[] Diff(double[] X)
   ColVec Diff(ColVec X) 
   RowVec Diff(RowVec X) 
   double[,] Diff(double[,] X, int dim = 0)
   Matrix Diff(Matrix X, int dim = 0)

*Parameters:*
   *X*:   A one-dimensional or two-dimensional array of double values. Must contain at least two elements.

returns

   A new array of size less than 1 , where each element is the difference X[i+1] - X[i].

.. admonition:: Example 

   Compute differences in a numeric sequence:'[ 1.0, 4.0, 9.0, 16.0]'
   
   .. code-block:: csharp

       // Create a vector
       double[] values = new double[] { 1.0, 4.0, 9.0, 16.0 };
       
       // Calculate the vector differences 
       double[] delta = Diff(values);
   
       foreach (double d in delta)
           Console.Write(d + " ");
   
   

Ouput

   
   .. code-block:: text

      3 5 7 


Fft
===

   Computes the Fast Fourier Transform (FFT) of a real-valued signal using the Cooley-Tukey algorithm.
   The FFT transforms a signal from the time domain to the frequency domain, converting N real samples 
   into N/2+1 complex frequency components. The algorithm has O(N log N) computational complexity.

.. code-block:: csharp

   Complex[] Fft(double[] X, int n = 1)

*Parameters:*
   *X*:   The input real-valued signal array in the time domain. The array length should preferably be a power of 2    for optimal performance, though the algorithm can handle arbitrary lengths through zero-padding.
   *n*:   The normalization factor for the transform. Default value is 1. When n = 1, no normalization is applied.   For other values, the result is divided by n^(length of transform).

returns

   An array of Complex numbers representing the frequency domain coefficients. The length of the output
   is N/2+1 where N is the length of the input array, containing frequencies from 0 Hz to the Nyquist frequency.

.. admonition:: Example 

   Compute the FFT of a simple sine wave signal:
   
   .. code-block:: csharp

       // Create a sine wave signal
       double[] signal = new double[8];
       for (int i = 0; i < signal.Length; i++)
       {
           signal[i] = Sin(2 * pi * i / 8);
       }
       
       // Compute the FFT
       Complex[] result = Fft(signal);
   
       // Output the results
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Bin {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 14: 'Complex' does not contain a definition for 'Imaginary' and no accessible extension method 'Imaginary' accepting a first argument of type 'Complex' could be found (are you missing a using directive or an assembly reference?)

   <terminal>
   Bin 0: 0.000000 + 0.000000i
   Bin 1: 0.000000 + -4.000000i
   Bin 2: 0.000000 + 0.000000i
   Bin 3: 0.000000 + 0.000000i
   Bin 4: 0.000000 + 0.000000i
   </terminal>

.. admonition:: Example 

   Compute the FFT of a DC signal with custom normalization:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Numerics;
       using static SepalSolver.Math;
        
       // Create a constant DC signal
       double[] dcSignal = { 1.0, 1.0, 1.0, 1.0 };
   
       // Compute the FFT with normalization factor of 2
       Complex[] result = Fft(dcSignal, 2);
   
       // Output the results
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Frequency bin {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 10: Cannot implicitly convert type 'SepalSolver.Complex[]' to 'System.Numerics.Complex[]'

   <terminal>
   Frequency bin 0: 0.250000 + 0.000000i
   Frequency bin 1: 0.000000 + 0.000000i
   Frequency bin 2: 0.000000 + 0.000000i
   </terminal>


Ifft
====

   Computes the Inverse Fast Fourier Transform (IFFT) of a frequency domain signal, converting it back to the time domain.
   The IFFT transforms N frequency domain coefficients into N time domain samples using the inverse Cooley-Tukey algorithm.
   This operation is the inverse of the FFT and reconstructs the original signal from its frequency representation.

.. code-block:: csharp

   Complex[] Ifft(double[] X, int n = 1)

*Parameters:*
   *X*:   The input frequency domain coefficients as a real-valued array. Typically represents the magnitude spectrum   or real parts of frequency components. The array length should preferably be a power of 2 for optimal performance.
   *n*:   The normalization factor for the inverse transform. Default value is 1. When n = 1, standard normalization is applied.   The result is scaled by 1/(n * N) where N is the length of the input array.

returns

   An array of Complex numbers representing the reconstructed time domain signal. The length of the output
   matches the input length, containing the time-domain samples as complex values.

.. admonition:: Example 

   Compute the IFFT to reconstruct a time domain signal from frequency coefficients:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Numerics;
       using static SepalSolver.Math;
         
       // Create frequency domain coefficients (representing a DC component)
       double[] freqCoeffs = { 4.0, 0.0, 0.0, 0.0 };
       
       // Compute the IFFT
       Complex[] result = Ifft(freqCoeffs);
   
       // Output the reconstructed time domain signal
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Sample {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 10: Cannot implicitly convert type 'SepalSolver.Complex[]' to 'System.Numerics.Complex[]'

   <terminal>
   Sample 0: 1.000000 + 0.000000i
   Sample 1: 1.000000 + 0.000000i
   Sample 2: 1.000000 + 0.000000i
   Sample 3: 1.000000 + 0.000000i
   </terminal>

.. admonition:: Example 

   Compute the IFFT with custom normalization to reconstruct a scaled signal:
   
   .. code-block:: csharp

       // import libraries
       using System;
       using System.Numerics;
       using static SepalSolver.Math;
        
       // Create frequency domain representation of a simple pattern
       double[] freqData = { 8.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 };
   
       // Compute the IFFT with normalization factor of 2
       Complex[] result = Ifft(freqData, 2);
   
       // Output the reconstructed signal
       for (int i = 0; i < result.Length; i++)
       {
           Console.WriteLine($"Time sample {i}: {result[i].Real:F6} + {result[i].Imaginary:F6}i");
       }
   
   

Ouput

   
   .. code-block:: text

      ❌ Syntax Error in Documentation:
      Line 10: Cannot implicitly convert type 'SepalSolver.Complex[]' to 'System.Numerics.Complex[]'

   <terminal>
   Time sample 0: 0.500000 + 0.000000i
   Time sample 1: 0.500000 + 0.000000i
   Time sample 2: 0.500000 + 0.000000i
   Time sample 3: 0.500000 + 0.000000i
   Time sample 4: 0.500000 + 0.000000i
   Time sample 5: 0.500000 + 0.000000i
   Time sample 6: 0.500000 + 0.000000i
   Time sample 7: 0.500000 + 0.000000i
   </terminal>
