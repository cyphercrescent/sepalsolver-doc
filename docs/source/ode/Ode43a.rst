Ode43a
======

Solves semi-explicit differential-algebraic equations (DAEs) of the form M(t, y) * y' = f(t, y)
using an adaptive explicit Runge-Kutta method of 4th and 3th order (Ode43a).

**Parameters:**

* ``fun``: A function representing the right-hand side of the DAE.
  | ColVec fun(double t, ColVec y);
  * t: time.
  * y: state.
  * Returns: right-hand side of the DAE.
* ``Mass``: A function defining the mass matrix M(t, y). This matrix may be time- and state-dependent.
  | Matrix Mass(double t, ColVec y);
  * t: time.
  * y: state.
  * Returns: the mass of the DAE.
* ``initcon``: An array of doubles representing the initial conditions for the state vector y.
  The length must match the dimension of the system.
* ``tspan``: A two-element array specifying the time interval for integration: [t0, tf].
* ``options``: Optional parameters for the ODE solver, such as:
  * RelTol: relative tolerance,
  * AbsTol: absolute tolerance,
  * MaxStep: maximum step size,
  * Stats: Statistics toggle.
  Use Odeset(...) to configure

**Returns:**

A tuple (T, Y) where:
* T: Column vector of time points at which the solution was computed.
* Y: Matrix of solution values; each row corresponds to the state at the respective time in T.

**Remarks:**

This method uses Adaptive Diagonally Implicit RungeKutta of 4th and 5th Order Method (Ode43a) to solve the ODE. It is an adaptive step size method that adjusts the step size to achieve the desired accuracy.
For best results, the function should be smooth within the integration interval.

.. admonition:: Example

   Solve the Ascher Linear DAE:
   .. math::
   
      \begin{bmatrix} 
           1 & -t \\  0 & 0            
      \end{bmatrix} 
      \begin{bmatrix}
          y'(t)\\ z'(t)             
      \end{bmatrix} 
          =
      \begin{bmatrix}
          -1 & 1 + t \\
          \beta & -1-\beta t              
      \end{bmatrix}
      \begin{bmatrix}
          y(t) \\
          z(t)
      \end{bmatrix}
      +
      \begin{bmatrix}
          0\\
          \sin(t)
      \end{bmatrix}
   
   With initial condition :math:`y(0) = 1, z(0) = \beta`.
   
   .. code-block:: csharp
   
      using SepalSolver.Math;
      
      double beta = 50;
      ColVec AscherLinear(double t, ColVec y) => new double[]
      {
          -y[0] + (1 + t)*y[1],
          beta*y[0] - (1 + beta*t)*y[1] + Sin(t)
      };
      
      Matrix Mass(double t, ColVec y) => new double[,]{{1, -t}, {0, 0} };
      
      double[] y0 = [1, beta], tspan = [0, 2];
      var opts = Odeset(Stats: true, RelTol: 1e-5);
      (ColVec T, Matrix Y) = Ode43a(AscherLinear, Mass, y0, tspan, opts);
      Plot(T, Y);
      Title("AscherLinearDAE Ode43a");
      Xlabel("Time t");
      Ylabel("Solution y");
      SaveAs("AscherLinearDAE.png");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 1: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead
   
   .. figure:: images/AscherLinearDAE.png
      :align: center
      :alt: AscherLinearDAE.png
   
**Throws:**

Thrown when the ``fun`` or ``Mass`` function is null.

**Throws:**

Thrown when ``initcon`` or ``tspan`` is improperly sized.

