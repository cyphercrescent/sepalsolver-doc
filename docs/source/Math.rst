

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

   
   .. terminal::
   
      Bin Counts: 60, 50, 57, 51, 48, 53, 45, 53, 49, 48, 54, 50, 54, 43, 45, 50, 57, 49, 39, 45
      Bin Centers: 0.2504374685593514, 0.7491115392122413, 1.2477856098651312, 1.746459680518021, 2.2451337511709113, 2.7438078218238013, 3.242481892476691, 3.741155963129581, 4.239830033782471, 4.738504104435361, 5.237178175088251, 5.735852245741141, 6.234526316394031, 6.733200387046921, 7.231874457699811, 7.730548528352701, 8.22922259900559, 8.727896669658481, 9.22657074031137, 9.725244810964261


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

   
   .. terminal::
   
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      Abs(val) = 12.34
      Abs(z) = 5
      Abs(v) = 
         1.0000
         2.5000
         7.2000
      
      Abs(A) = 
         1.5000    2.0000
         3.2000    4.8000
      
      Abs(S) = 
       (0,0)            5.0000
       (1,1)            5.0000
       (2,2)            5.0000
       (3,3)            5.0000
       (4,4)            5.0000
       (5,5)            5.0000
       (6,6)            5.0000
       (7,7)            5.0000
       (8,8)            5.0000
       (9,9)            5.0000
       (10,10)          5.0000
       (11,11)          5.0000
       (12,12)          5.0000
       (13,13)          5.0000
       (14,14)          5.0000
       (15,15)          5.0000
       (16,16)          5.0000
       (17,17)          5.0000
       (18,18)          5.0000
       (19,19)          5.0000
       (20,20)          5.0000
       (21,21)          5.0000
       (22,22)          5.0000
       (23,23)          5.0000
       (24,24)          5.0000
       (25,25)          5.0000
       (26,26)          5.0000
       (27,27)          5.0000
       (28,28)          5.0000
       (29,29)          5.0000
       (30,30)          5.0000
       (31,31)          5.0000
       (32,32)          5.0000
       (33,33)          5.0000
       (34,34)          5.0000
       (35,35)          5.0000
       (36,36)          5.0000
       (37,37)          5.0000
       (38,38)          5.0000
       (39,39)          5.0000
       (40,40)          5.0000
       (41,41)          5.0000
       (42,42)          5.0000
       (43,43)          5.0000
       (44,44)          5.0000
       (45,45)          5.0000
       (46,46)          5.0000
       (47,47)          5.0000
       (48,48)          5.0000
       (49,49)          5.0000
       (50,50)          5.0000
       (51,51)          5.0000
       (52,52)          5.0000
       (53,53)          5.0000
       (54,54)          5.0000
       (55,55)          5.0000
       (56,56)          5.0000
       (57,57)          5.0000
       (58,58)          5.0000
       (59,59)          5.0000
       (60,60)          5.0000
       (61,61)          5.0000
       (62,62)          5.0000
       (63,63)          5.0000
       (64,64)          5.0000
       (65,65)          5.0000
       (66,66)          5.0000
       (67,67)          5.0000
       (68,68)          5.0000
       (69,69)          5.0000
       (70,70)          5.0000
       (71,71)          5.0000
       (72,72)          5.0000
       (73,73)          5.0000
       (74,74)          5.0000
       (75,75)          5.0000
       (76,76)          5.0000
       (77,77)          5.0000
       (78,78)          5.0000
       (79,79)          5.0000
       (80,80)          5.0000
       (81,81)          5.0000
       (82,82)          5.0000
       (83,83)          5.0000
       (84,84)          5.0000
       (85,85)          5.0000
       (86,86)          5.0000
       (87,87)          5.0000
       (88,88)          5.0000
       (89,89)          5.0000
       (90,90)          5.0000
       (91,91)          5.0000
       (92,92)          5.0000
       (93,93)          5.0000
       (94,94)          5.0000
       (95,95)          5.0000
       (96,96)          5.0000
       (97,97)          5.0000
       (98,98)          5.0000
       (99,99)          5.0000
       (100,100)        5.0000
       (101,101)        5.0000
       (102,102)        5.0000
       (103,103)        5.0000
       (104,104)        5.0000
       (105,105)        5.0000
       (106,106)        5.0000
       (107,107)        5.0000
       (108,108)        5.0000
       (109,109)        5.0000
       (110,110)        5.0000
       (111,111)        5.0000
       (112,112)        5.0000
       (113,113)        5.0000
       (114,114)        5.0000
       (115,115)        5.0000
       (116,116)        5.0000
       (117,117)        5.0000
       (118,118)        5.0000
       (119,119)        5.0000
       (120,120)        5.0000
       (121,121)        5.0000
       (122,122)        5.0000
       (123,123)        5.0000
       (124,124)        5.0000
       (125,125)        5.0000
       (126,126)        5.0000
       (127,127)        5.0000
       (128,128)        5.0000
       (129,129)        5.0000
       (130,130)        5.0000
       (131,131)        5.0000
       (132,132)        5.0000
       (133,133)        5.0000
       (134,134)        5.0000
       (135,135)        5.0000
       (136,136)        5.0000
       (137,137)        5.0000
       (138,138)        5.0000
       (139,139)        5.0000
       (140,140)        5.0000
       (141,141)        5.0000
       (142,142)        5.0000
       (143,143)        5.0000
       (144,144)        5.0000
       (145,145)        5.0000
       (146,146)        5.0000
       (147,147)        5.0000
       (148,148)        5.0000
       (149,149)        5.0000
       (150,150)        5.0000
       (151,151)        5.0000
       (152,152)        5.0000
       (153,153)        5.0000
       (154,154)        5.0000
       (155,155)        5.0000
       (156,156)        5.0000
       (157,157)        5.0000
       (158,158)        5.0000
       (159,159)        5.0000
       (160,160)        5.0000
       (161,161)        5.0000
       (162,162)        5.0000
       (163,163)        5.0000
       (164,164)        5.0000
       (165,165)        5.0000
       (166,166)        5.0000
       (167,167)        5.0000
       (168,168)        5.0000
       (169,169)        5.0000
       (170,170)        5.0000
       (171,171)        5.0000
       (172,172)        5.0000
       (173,173)        5.0000
       (174,174)        5.0000
       (175,175)        5.0000
       (176,176)        5.0000
       (177,177)        5.0000
       (178,178)        5.0000
       (179,179)        5.0000
       (180,180)        5.0000
       (181,181)        5.0000
       (182,182)        5.0000
       (183,183)        5.0000
       (184,184)        5.0000
       (185,185)        5.0000
       (186,186)        5.0000
       (187,187)        5.0000
       (188,188)        5.0000
       (189,189)        5.0000
       (190,190)        5.0000
       (191,191)        5.0000
       (192,192)        5.0000
       (193,193)        5.0000
       (194,194)        5.0000
       (195,195)        5.0000
       (196,196)        5.0000
       (197,197)        5.0000
       (198,198)        5.0000
       (199,199)        5.0000
       (200,200)        5.0000
       (201,201)        5.0000
       (202,202)        5.0000
       (203,203)        5.0000
       (204,204)        5.0000
       (205,205)        5.0000
       (206,206)        5.0000
       (207,207)        5.0000
       (208,208)        5.0000
       (209,209)        5.0000
       (210,210)        5.0000
       (211,211)        5.0000
       (212,212)        5.0000
       (213,213)        5.0000
       (214,214)        5.0000
       (215,215)        5.0000
       (216,216)        5.0000
       (217,217)        5.0000
       (218,218)        5.0000
       (219,219)        5.0000
       (220,220)        5.0000
       (221,221)        5.0000
       (222,222)        5.0000
       (223,223)        5.0000
       (224,224)        5.0000
       (225,225)        5.0000
       (226,226)        5.0000
       (227,227)        5.0000
       (228,228)        5.0000
       (229,229)        5.0000
       (230,230)        5.0000
       (231,231)        5.0000
       (232,232)        5.0000
       (233,233)        5.0000
       (234,234)        5.0000
       (235,235)        5.0000
       (236,236)        5.0000
       (237,237)        5.0000
       (238,238)        5.0000
       (239,239)        5.0000
       (240,240)        5.0000
       (241,241)        5.0000
       (242,242)        5.0000
       (243,243)        5.0000
       (244,244)        5.0000
       (245,245)        5.0000
       (246,246)        5.0000
       (247,247)        5.0000
       (248,248)        5.0000
       (249,249)        5.0000
       (250,250)        5.0000
       (251,251)        5.0000
       (252,252)        5.0000
       (253,253)        5.0000
       (254,254)        5.0000
       (255,255)        5.0000
       (256,256)        5.0000
       (257,257)        5.0000
       (258,258)        5.0000
       (259,259)        5.0000
       (260,260)        5.0000
       (261,261)        5.0000
       (262,262)        5.0000
       (263,263)        5.0000
       (264,264)        5.0000
       (265,265)        5.0000
       (266,266)        5.0000
       (267,267)        5.0000
       (268,268)        5.0000
       (269,269)        5.0000
       (270,270)        5.0000
       (271,271)        5.0000
       (272,272)        5.0000
       (273,273)        5.0000
       (274,274)        5.0000
       (275,275)        5.0000
       (276,276)        5.0000
       (277,277)        5.0000
       (278,278)        5.0000
       (279,279)        5.0000
       (280,280)        5.0000
       (281,281)        5.0000
       (282,282)        5.0000
       (283,283)        5.0000
       (284,284)        5.0000
       (285,285)        5.0000
       (286,286)        5.0000
       (287,287)        5.0000
       (288,288)        5.0000
       (289,289)        5.0000
       (290,290)        5.0000
       (291,291)        5.0000
       (292,292)        5.0000
       (293,293)        5.0000
       (294,294)        5.0000
       (295,295)        5.0000
       (296,296)        5.0000
       (297,297)        5.0000
       (298,298)        5.0000
       (299,299)        5.0000
       (300,300)        5.0000
       (301,301)        5.0000
       (302,302)        5.0000
       (303,303)        5.0000
       (304,304)        5.0000
       (305,305)        5.0000
       (306,306)        5.0000
       (307,307)        5.0000
       (308,308)        5.0000
       (309,309)        5.0000
       (310,310)        5.0000
       (311,311)        5.0000
       (312,312)        5.0000
       (313,313)        5.0000
       (314,314)        5.0000
       (315,315)        5.0000
       (316,316)        5.0000
       (317,317)        5.0000
       (318,318)        5.0000
       (319,319)        5.0000
       (320,320)        5.0000
       (321,321)        5.0000
       (322,322)        5.0000
       (323,323)        5.0000
       (324,324)        5.0000
       (325,325)        5.0000
       (326,326)        5.0000
       (327,327)        5.0000
       (328,328)        5.0000
       (329,329)        5.0000
       (330,330)        5.0000
       (331,331)        5.0000
       (332,332)        5.0000
       (333,333)        5.0000
       (334,334)        5.0000
       (335,335)        5.0000
       (336,336)        5.0000
       (337,337)        5.0000
       (338,338)        5.0000
       (339,339)        5.0000
       (340,340)        5.0000
       (341,341)        5.0000
       (342,342)        5.0000
       (343,343)        5.0000
       (344,344)        5.0000
       (345,345)        5.0000
       (346,346)        5.0000
       (347,347)        5.0000
       (348,348)        5.0000
       (349,349)        5.0000
       (350,350)        5.0000
       (351,351)        5.0000
       (352,352)        5.0000
       (353,353)        5.0000
       (354,354)        5.0000
       (355,355)        5.0000
       (356,356)        5.0000
       (357,357)        5.0000
       (358,358)        5.0000
       (359,359)        5.0000
       (360,360)        5.0000
       (361,361)        5.0000
       (362,362)        5.0000
       (363,363)        5.0000
       (364,364)        5.0000
       (365,365)        5.0000
       (366,366)        5.0000
       (367,367)        5.0000
       (368,368)        5.0000
       (369,369)        5.0000
       (370,370)        5.0000
       (371,371)        5.0000
       (372,372)        5.0000
       (373,373)        5.0000
       (374,374)        5.0000
       (375,375)        5.0000
       (376,376)        5.0000
       (377,377)        5.0000
       (378,378)        5.0000
       (379,379)        5.0000
       (380,380)        5.0000
       (381,381)        5.0000
       (382,382)        5.0000
       (383,383)        5.0000
       (384,384)        5.0000
       (385,385)        5.0000
       (386,386)        5.0000
       (387,387)        5.0000
       (388,388)        5.0000
       (389,389)        5.0000
       (390,390)        5.0000
       (391,391)        5.0000
       (392,392)        5.0000
       (393,393)        5.0000
       (394,394)        5.0000
       (395,395)        5.0000
       (396,396)        5.0000
       (397,397)        5.0000
       (398,398)        5.0000
       (399,399)        5.0000
       (400,400)        5.0000
       (401,401)        5.0000
       (402,402)        5.0000
       (403,403)        5.0000
       (404,404)        5.0000
       (405,405)        5.0000
       (406,406)        5.0000
       (407,407)        5.0000
       (408,408)        5.0000
       (409,409)        5.0000
       (410,410)        5.0000
       (411,411)        5.0000
       (412,412)        5.0000
       (413,413)        5.0000
       (414,414)        5.0000
       (415,415)        5.0000
       (416,416)        5.0000
       (417,417)        5.0000
       (418,418)        5.0000
       (419,419)        5.0000
       (420,420)        5.0000
       (421,421)        5.0000
       (422,422)        5.0000
       (423,423)        5.0000
       (424,424)        5.0000
       (425,425)        5.0000
       (426,426)        5.0000
       (427,427)        5.0000
       (428,428)        5.0000
       (429,429)        5.0000
       (430,430)        5.0000
       (431,431)        5.0000
       (432,432)        5.0000
       (433,433)        5.0000
       (434,434)        5.0000
       (435,435)        5.0000
       (436,436)        5.0000
       (437,437)        5.0000
       (438,438)        5.0000
       (439,439)        5.0000
       (440,440)        5.0000
       (441,441)        5.0000
       (442,442)        5.0000
       (443,443)        5.0000
       (444,444)        5.0000
       (445,445)        5.0000
       (446,446)        5.0000
       (447,447)        5.0000
       (448,448)        5.0000
       (449,449)        5.0000
       (450,450)        5.0000
       (451,451)        5.0000
       (452,452)        5.0000
       (453,453)        5.0000
       (454,454)        5.0000
       (455,455)        5.0000
       (456,456)        5.0000
       (457,457)        5.0000
       (458,458)        5.0000
       (459,459)        5.0000
       (460,460)        5.0000
       (461,461)        5.0000
       (462,462)        5.0000
       (463,463)        5.0000
       (464,464)        5.0000
       (465,465)        5.0000
       (466,466)        5.0000
       (467,467)        5.0000
       (468,468)        5.0000
       (469,469)        5.0000
       (470,470)        5.0000
       (471,471)        5.0000
       (472,472)        5.0000
       (473,473)        5.0000
       (474,474)        5.0000
       (475,475)        5.0000
       (476,476)        5.0000
       (477,477)        5.0000
       (478,478)        5.0000
       (479,479)        5.0000
       (480,480)        5.0000
       (481,481)        5.0000
       (482,482)        5.0000
       (483,483)        5.0000
       (484,484)        5.0000
       (485,485)        5.0000
       (486,486)        5.0000
       (487,487)        5.0000
       (488,488)        5.0000
       (489,489)        5.0000
       (490,490)        5.0000
       (491,491)        5.0000
       (492,492)        5.0000
       (493,493)        5.0000
       (494,494)        5.0000
       (495,495)        5.0000
       (496,496)        5.0000
       (497,497)        5.0000
       (498,498)        5.0000
       (499,499)        5.0000
       (500,500)        5.0000
       (501,501)        5.0000
       (502,502)        5.0000
       (503,503)        5.0000
       (504,504)        5.0000
       (505,505)        5.0000
       (506,506)        5.0000
       (507,507)        5.0000
       (508,508)        5.0000
       (509,509)        5.0000
       (510,510)        5.0000
       (511,511)        5.0000
       (512,512)        5.0000
       (513,513)        5.0000
       (514,514)        5.0000
       (515,515)        5.0000
       (516,516)        5.0000
       (517,517)        5.0000
       (518,518)        5.0000
       (519,519)        5.0000
       (520,520)        5.0000
       (521,521)        5.0000
       (522,522)        5.0000
       (523,523)        5.0000
       (524,524)        5.0000
       (525,525)        5.0000
       (526,526)        5.0000
       (527,527)        5.0000
       (528,528)        5.0000
       (529,529)        5.0000
       (530,530)        5.0000
       (531,531)        5.0000
       (532,532)        5.0000
       (533,533)        5.0000
       (534,534)        5.0000
       (535,535)        5.0000
       (536,536)        5.0000
       (537,537)        5.0000
       (538,538)        5.0000
       (539,539)        5.0000
       (540,540)        5.0000
       (541,541)        5.0000
       (542,542)        5.0000
       (543,543)        5.0000
       (544,544)        5.0000
       (545,545)        5.0000
       (546,546)        5.0000
       (547,547)        5.0000
       (548,548)        5.0000
       (549,549)        5.0000
       (550,550)        5.0000
       (551,551)        5.0000
       (552,552)        5.0000
       (553,553)        5.0000
       (554,554)        5.0000
       (555,555)        5.0000
       (556,556)        5.0000
       (557,557)        5.0000
       (558,558)        5.0000
       (559,559)        5.0000
       (560,560)        5.0000
       (561,561)        5.0000
       (562,562)        5.0000
       (563,563)        5.0000
       (564,564)        5.0000
       (565,565)        5.0000
       (566,566)        5.0000
       (567,567)        5.0000
       (568,568)        5.0000
       (569,569)        5.0000
       (570,570)        5.0000
       (571,571)        5.0000
       (572,572)        5.0000
       (573,573)        5.0000
       (574,574)        5.0000
       (575,575)        5.0000
       (576,576)        5.0000
       (577,577)        5.0000
       (578,578)        5.0000
       (579,579)        5.0000
       (580,580)        5.0000
       (581,581)        5.0000
       (582,582)        5.0000
       (583,583)        5.0000
       (584,584)        5.0000
       (585,585)        5.0000
       (586,586)        5.0000
       (587,587)        5.0000
       (588,588)        5.0000
       (589,589)        5.0000
       (590,590)        5.0000
       (591,591)        5.0000
       (592,592)        5.0000
       (593,593)        5.0000
       (594,594)        5.0000
       (595,595)        5.0000
       (596,596)        5.0000
       (597,597)        5.0000
       (598,598)        5.0000
       (599,599)        5.0000
       (600,600)        5.0000
       (601,601)        5.0000
       (602,602)        5.0000
       (603,603)        5.0000
       (604,604)        5.0000
       (605,605)        5.0000
       (606,606)        5.0000
       (607,607)        5.0000
       (608,608)        5.0000
       (609,609)        5.0000
       (610,610)        5.0000
       (611,611)        5.0000
       (612,612)        5.0000
       (613,613)        5.0000
       (614,614)        5.0000
       (615,615)        5.0000
       (616,616)        5.0000
       (617,617)        5.0000
       (618,618)        5.0000
       (619,619)        5.0000
       (620,620)        5.0000
       (621,621)        5.0000
       (622,622)        5.0000
       (623,623)        5.0000
       (624,624)        5.0000
       (625,625)        5.0000
       (626,626)        5.0000
       (627,627)        5.0000
       (628,628)        5.0000
       (629,629)        5.0000
       (630,630)        5.0000
       (631,631)        5.0000
       (632,632)        5.0000
       (633,633)        5.0000
       (634,634)        5.0000
       (635,635)        5.0000
       (636,636)        5.0000
       (637,637)        5.0000
       (638,638)        5.0000
       (639,639)        5.0000
       (640,640)        5.0000
       (641,641)        5.0000
       (642,642)        5.0000
       (643,643)        5.0000
       (644,644)        5.0000
       (645,645)        5.0000
       (646,646)        5.0000
       (647,647)        5.0000
       (648,648)        5.0000
       (649,649)        5.0000
       (650,650)        5.0000
       (651,651)        5.0000
       (652,652)        5.0000
       (653,653)        5.0000
       (654,654)        5.0000
       (655,655)        5.0000
       (656,656)        5.0000
       (657,657)        5.0000
       (658,658)        5.0000
       (659,659)        5.0000
       (660,660)        5.0000
       (661,661)        5.0000
       (662,662)        5.0000
       (663,663)        5.0000
       (664,664)        5.0000
       (665,665)        5.0000
       (666,666)        5.0000
       (667,667)        5.0000
       (668,668)        5.0000
       (669,669)        5.0000
       (670,670)        5.0000
       (671,671)        5.0000
       (672,672)        5.0000
       (673,673)        5.0000
       (674,674)        5.0000
       (675,675)        5.0000
       (676,676)        5.0000
       (677,677)        5.0000
       (678,678)        5.0000
       (679,679)        5.0000
       (680,680)        5.0000
       (681,681)        5.0000
       (682,682)        5.0000
       (683,683)        5.0000
       (684,684)        5.0000
       (685,685)        5.0000
       (686,686)        5.0000
       (687,687)        5.0000
       (688,688)        5.0000
       (689,689)        5.0000
       (690,690)        5.0000
       (691,691)        5.0000
       (692,692)        5.0000
       (693,693)        5.0000
       (694,694)        5.0000
       (695,695)        5.0000
       (696,696)        5.0000
       (697,697)        5.0000
       (698,698)        5.0000
       (699,699)        5.0000
       (700,700)        5.0000
       (701,701)        5.0000
       (702,702)        5.0000
       (703,703)        5.0000
       (704,704)        5.0000
       (705,705)        5.0000
       (706,706)        5.0000
       (707,707)        5.0000
       (708,708)        5.0000
       (709,709)        5.0000
       (710,710)        5.0000
       (711,711)        5.0000
       (712,712)        5.0000
       (713,713)        5.0000
       (714,714)        5.0000
       (715,715)        5.0000
       (716,716)        5.0000
       (717,717)        5.0000
       (718,718)        5.0000
       (719,719)        5.0000
       (720,720)        5.0000
       (721,721)        5.0000
       (722,722)        5.0000
       (723,723)        5.0000
       (724,724)        5.0000
       (725,725)        5.0000
       (726,726)        5.0000
       (727,727)        5.0000
       (728,728)        5.0000
       (729,729)        5.0000
       (730,730)        5.0000
       (731,731)        5.0000
       (732,732)        5.0000
       (733,733)        5.0000
       (734,734)        5.0000
       (735,735)        5.0000
       (736,736)        5.0000
       (737,737)        5.0000
       (738,738)        5.0000
       (739,739)        5.0000
       (740,740)        5.0000
       (741,741)        5.0000
       (742,742)        5.0000
       (743,743)        5.0000
       (744,744)        5.0000
       (745,745)        5.0000
       (746,746)        5.0000
       (747,747)        5.0000
       (748,748)        5.0000
       (749,749)        5.0000
       (750,750)        5.0000
       (751,751)        5.0000
       (752,752)        5.0000
       (753,753)        5.0000
       (754,754)        5.0000
       (755,755)        5.0000
       (756,756)        5.0000
       (757,757)        5.0000
       (758,758)        5.0000
       (759,759)        5.0000
       (760,760)        5.0000
       (761,761)        5.0000
       (762,762)        5.0000
       (763,763)        5.0000
       (764,764)        5.0000
       (765,765)        5.0000
       (766,766)        5.0000
       (767,767)        5.0000
       (768,768)        5.0000
       (769,769)        5.0000
       (770,770)        5.0000
       (771,771)        5.0000
       (772,772)        5.0000
       (773,773)        5.0000
       (774,774)        5.0000
       (775,775)        5.0000
       (776,776)        5.0000
       (777,777)        5.0000
       (778,778)        5.0000
       (779,779)        5.0000
       (780,780)        5.0000
       (781,781)        5.0000
       (782,782)        5.0000
       (783,783)        5.0000
       (784,784)        5.0000
       (785,785)        5.0000
       (786,786)        5.0000
       (787,787)        5.0000
       (788,788)        5.0000
       (789,789)        5.0000
       (790,790)        5.0000
       (791,791)        5.0000
       (792,792)        5.0000
       (793,793)        5.0000
       (794,794)        5.0000
       (795,795)        5.0000
       (796,796)        5.0000
       (797,797)        5.0000
       (798,798)        5.0000
       (799,799)        5.0000
       (800,800)        5.0000
       (801,801)        5.0000
       (802,802)        5.0000
       (803,803)        5.0000
       (804,804)        5.0000
       (805,805)        5.0000
       (806,806)        5.0000
       (807,807)        5.0000
       (808,808)        5.0000
       (809,809)        5.0000
       (810,810)        5.0000
       (811,811)        5.0000
       (812,812)        5.0000
       (813,813)        5.0000
       (814,814)        5.0000
       (815,815)        5.0000
       (816,816)        5.0000
       (817,817)        5.0000
       (818,818)        5.0000
       (819,819)        5.0000
       (820,820)        5.0000
       (821,821)        5.0000
       (822,822)        5.0000
       (823,823)        5.0000
       (824,824)        5.0000
       (825,825)        5.0000
       (826,826)        5.0000
       (827,827)        5.0000
       (828,828)        5.0000
       (829,829)        5.0000
       (830,830)        5.0000
       (831,831)        5.0000
       (832,832)        5.0000
       (833,833)        5.0000
       (834,834)        5.0000
       (835,835)        5.0000
       (836,836)        5.0000
       (837,837)        5.0000
       (838,838)        5.0000
       (839,839)        5.0000
       (840,840)        5.0000
       (841,841)        5.0000
       (842,842)        5.0000
       (843,843)        5.0000
       (844,844)        5.0000
       (845,845)        5.0000
       (846,846)        5.0000
       (847,847)        5.0000
       (848,848)        5.0000
       (849,849)        5.0000
       (850,850)        5.0000
       (851,851)        5.0000
       (852,852)        5.0000
       (853,853)        5.0000
       (854,854)        5.0000
       (855,855)        5.0000
       (856,856)        5.0000
       (857,857)        5.0000
       (858,858)        5.0000
       (859,859)        5.0000
       (860,860)        5.0000
       (861,861)        5.0000
       (862,862)        5.0000
       (863,863)        5.0000
       (864,864)        5.0000
       (865,865)        5.0000
       (866,866)        5.0000
       (867,867)        5.0000
       (868,868)        5.0000
       (869,869)        5.0000
       (870,870)        5.0000
       (871,871)        5.0000
       (872,872)        5.0000
       (873,873)        5.0000
       (874,874)        5.0000
       (875,875)        5.0000
       (876,876)        5.0000
       (877,877)        5.0000
       (878,878)        5.0000
       (879,879)        5.0000
       (880,880)        5.0000
       (881,881)        5.0000
       (882,882)        5.0000
       (883,883)        5.0000
       (884,884)        5.0000
       (885,885)        5.0000
       (886,886)        5.0000
       (887,887)        5.0000
       (888,888)        5.0000
       (889,889)        5.0000
       (890,890)        5.0000
       (891,891)        5.0000
       (892,892)        5.0000
       (893,893)        5.0000
       (894,894)        5.0000
       (895,895)        5.0000
       (896,896)        5.0000
       (897,897)        5.0000
       (898,898)        5.0000
       (899,899)        5.0000
       (900,900)        5.0000
       (901,901)        5.0000
       (902,902)        5.0000
       (903,903)        5.0000
       (904,904)        5.0000
       (905,905)        5.0000
       (906,906)        5.0000
       (907,907)        5.0000
       (908,908)        5.0000
       (909,909)        5.0000
       (910,910)        5.0000
       (911,911)        5.0000
       (912,912)        5.0000
       (913,913)        5.0000
       (914,914)        5.0000
       (915,915)        5.0000
       (916,916)        5.0000
       (917,917)        5.0000
       (918,918)        5.0000
       (919,919)        5.0000
       (920,920)        5.0000
       (921,921)        5.0000
       (922,922)        5.0000
       (923,923)        5.0000
       (924,924)        5.0000
       (925,925)        5.0000
       (926,926)        5.0000
       (927,927)        5.0000
       (928,928)        5.0000
       (929,929)        5.0000
       (930,930)        5.0000
       (931,931)        5.0000
       (932,932)        5.0000
       (933,933)        5.0000
       (934,934)        5.0000
       (935,935)        5.0000
       (936,936)        5.0000
       (937,937)        5.0000
       (938,938)        5.0000
       (939,939)        5.0000
       (940,940)        5.0000
       (941,941)        5.0000
       (942,942)        5.0000
       (943,943)        5.0000
       (944,944)        5.0000
       (945,945)        5.0000
       (946,946)        5.0000
       (947,947)        5.0000
       (948,948)        5.0000
       (949,949)        5.0000
       (950,950)        5.0000
       (951,951)        5.0000
       (952,952)        5.0000
       (953,953)        5.0000
       (954,954)        5.0000
       (955,955)        5.0000
       (956,956)        5.0000
       (957,957)        5.0000
       (958,958)        5.0000
       (959,959)        5.0000
       (960,960)        5.0000
       (961,961)        5.0000
       (962,962)        5.0000
       (963,963)        5.0000
       (964,964)        5.0000
       (965,965)        5.0000
       (966,966)        5.0000
       (967,967)        5.0000
       (968,968)        5.0000
       (969,969)        5.0000
       (970,970)        5.0000
       (971,971)        5.0000
       (972,972)        5.0000
       (973,973)        5.0000
       (974,974)        5.0000
       (975,975)        5.0000
       (976,976)        5.0000
       (977,977)        5.0000
       (978,978)        5.0000
       (979,979)        5.0000
       (980,980)        5.0000
       (981,981)        5.0000
       (982,982)        5.0000
       (983,983)        5.0000
       (984,984)        5.0000
       (985,985)        5.0000
       (986,986)        5.0000
       (987,987)        5.0000
       (988,988)        5.0000
       (989,989)        5.0000
       (990,990)        5.0000
       (991,991)        5.0000
       (992,992)        5.0000
       (993,993)        5.0000
       (994,994)        5.0000
       (995,995)        5.0000
       (996,996)        5.0000
       (997,997)        5.0000
       (998,998)        5.0000
       (999,999)        5.0000
      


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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
         0.6448    0.9387    0.7859
         0.6711    0.8439    0.3477
         0.9734    0.2525    0.4206
      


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

   
   .. terminal::
   
      
         8.0247    6.0646    5.7149
         3.4300    6.8885    5.0127
      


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

   
   .. terminal::
   
      
        11.1357   12.2865   13.0625
        15.3264   17.2930   12.8393
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
      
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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

   
   .. terminal::
   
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
