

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
      
