Der
===

Computes the numerical derivative of a function at a point, or the Jacobian matrix of a vector-valued function.
This method approximates derivatives using central finite differences, so no analytical derivative of the function is needed.
For the scalar overload, derivatives of order 1 to 4 are supported. For the vector overload, the Jacobian matrix is computed.

.. code-block:: csharp

   double Der(Func&lt;double, double&gt; fun, double x, int n = 1)
   Matrix Der(Func&lt;ColVec, ColVec&gt; fun, ColVec x)

**Parameters:**

* ``fun``: The function to be differentiated.
  For the scalar overload, this is a function that takes a double and returns a double.
  For the vector overload, this is a function that takes a ColVec and returns a ColVec.
* ``x``: The point at which the derivative is evaluated. This is a double for the scalar overload and a ColVec for the vector overload.
* ``n``: The order of the derivative (1 to 4). The default value is 1.
  Any other value throws an ArgumentOutOfRangeException.

**Returns:**

The result depends on the overload:
* double: the approximate n-th derivative of fun at x.
* Matrix: the Jacobian matrix of fun evaluated at x. Entry (i, j) is the partial derivative of the i-th output of fun with respect to the j-th element of x.
The scalar overload uses central differences with second-order accuracy O(h^2), so the result is an approximation.

.. admonition:: Example

   Compute the first derivative of f(x) = x³ at x = 2:
   
   .. code-block:: csharp
   
      // Define the function
      Func&lt;double, double&gt; f = x => x * x * x;
      
      // Compute the first derivative at x = 2
      double d1 = Der(f, 2.0);
      
      // Output the result
      Console.WriteLine($"f'(2) = {d1}");   // approximately 12
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 2: Invalid token ',' in a member declaration
      Line 2: Member definition, statement, or end-of-file expected
      Line 2: Invalid token '&' in a member declaration
   
.. admonition:: Example

   Compute higher-order derivatives of f(x) = x³ at x = 2:
   
   .. code-block:: csharp
   
      // Define the function
      Func&lt;double, double&gt; f = x => x * x * x;
      
      // Compute the second and third derivatives at x = 2
      double d2 = Der(f, 2.0, 2);   
      double d3 = Der(f, 2.0, 3);   
      
      // Output the results
      Console.WriteLine($"f''(2) = {d2}, f'''(2) = {d3}");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 2: Invalid token ',' in a member declaration
      Line 2: Member definition, statement, or end-of-file expected
      Line 2: Invalid token '&' in a member declaration
   
.. admonition:: Example

   Compute the Jacobian of F(x, y) = [x*y, x + y] at the point (2, 3):
   <code>
      // Define the vector-valued function
      Func&lt;ColVec, ColVec&gt; F = v => new double[] { v[0] * v[1], v[0] + v[1] };
   
      // Define the point of evaluation
      ColVec x = [2, 3];
   
      // Compute the Jacobian
      Matrix J = Der(F, x);
   
      // Output the result
      Console.WriteLine($"The Jacobian is: {J}");

