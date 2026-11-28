Ode43i
======

Solves inmplicit ordinary differential equations (ODE) using Adaptive Diagonally Implicit RungeKutta of 4th and 3rd Order Method (Ode43i).

**Parameters:**

* ``fun``: A function that represents the implicit ODE.
  | double fun(double t, double y, double yp);
  | ColVec fun(double t, ColVec y, ColVec yp);
  * t: time.
  * y: state.
  * yp: derivative of the state.
  * Returns: the residual of the implicit ODE.
* ``initcon``: A tuple containing two elements:
  * y0:  initial state.
  * yp0: initial rate of change.
* ``tspan``: A two-element array [t0, tf] specifying the time interval for integration.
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

This method uses Adaptive Diagonally Implicit RungeKutta of 4th and 3rd Order Method (Ode43i) to solve the ODE. It is an adaptive step size method that adjusts the step size to achieve the desired accuracy.
For best results, the function should be smooth within the integration interval.

.. admonition:: Example

    Solve the ODE :math:`~ty^2y'^3 - y^3y'^2 + t(t^2 + 1)y' - t^2y = 0~` with initial condition :math:`~y(1) = \sqrt{1.5}~`.
      
   .. code-block:: csharp
   
      // import libraries
      using System;
      using SepalSolver.Math;
      
      //define ODE
      static double fun(double t, double y, double yp) =>
         t* y * y* yp * yp* yp - y* y * y* yp * yp + t* (t * t + 1) * yp - t* t * y;
         
      var opts = Odeset(Stats: true);
      double t0 = 1, y0 = Sqrt(t0 * t0 + 0.5), yp0 = 0;
      (y0, yp0) = decic(fun, t0, y0, 1, yp0, 0);
      (ColVec T, Matrix Y) = Ode43i(fun, (y0, yp0), [t0, 10], opts);
      
      // Compare with exact solution
      ColVec Y_exact = T.Select(t => Sqrt(t * t + 0.5)).ToList();
      Console.WriteLine(Hcart(Y, Y_exact));
      
      //Plotting
      Plot(T, Y, "*"); hold = true;
      Plot(T, Y_exact, "-o"); hold = false;
      Title("Implicit differential (weissinger) equation with ODE43i");
      Xlabel("Time t");
      Ylabel("Solution y");
      SaveAs("Weissinger-Ode43i.png");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead
      Line 19: The name 'hold' does not exist in the current context
      Line 20: The name 'hold' does not exist in the current context
   
   .. figure:: images/Weissinger-Ode43i.png
      :align: center
      :alt: Weissinger-Ode43i.png
   
**Throws:**

Thrown when the ``dydx`` is null.

**Throws:**

Thrown when the ``tspan`` array has less than two elements.

