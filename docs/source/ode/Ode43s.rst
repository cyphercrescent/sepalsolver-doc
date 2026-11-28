Ode43s
======

Solves stiff ordinary differential equations (ODE) using Adaptive Diagonally Implicit RungeKutta of 4th and 3rd Order Method (Ode45s).

**Parameters:**

* ``dydx``: A function that represents the ODE.
  | double dydx(double t, double y);
  | ColVec dydx(double t, ColVec y);
  * t: time.
  * y: state.
  * Returns: evaluation of the ODE.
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

This method uses Adaptive Diagonally Implicit RungeKutta of 4th and 5th Order Method (Ode45s) to solve the ODE. It is an adaptive step size method that adjusts the step size to achieve the desired accuracy.
For best results, the function should be smooth within the integration interval.

.. admonition:: Example

    Solve the ODE :math:`~d^2y/dt^2 = 10^{5}((1 - y^2)y' - y)~` with initial condition :math:`~y(0) = [2, 0]~` over the interval :math:`[0, 6.3]`.
    First we have to convert this to a system of first order differential equations, 
    .. math::
       \begin{array}{rcl}
             y' &=& v \\
             v' &=& 10^{5}((1 - y^2)v - y)
        \end{array}
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using SepalSolver.Math;
      
      //define ODE
      static ColVec vdp2(double t, ColVec y)
      {
           double[] dy;
           return dy = [y[1], 1e5*((1 - y[0] * y[0]) * y[1] - y[0])];
      }
      //Solve ODE
      (ColVec T, Matrix Y) = Ode45s(vdp2, [2, 0], [0, 6.3]);
      // Plot the result
      Plot(T, Y);
      Xlabel("Time t"); Ylabel("Soluton y");
      Legend(["y_1", "y_2"], Alignment.UpperLeft);
      Title("Solution of van der Pol Equation (μ = 1e5) with ODE45s");
      SaveAs("Van-der-Pol-(μ=1e5)-Ode45s");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead
      Line 12: The name 'Ode45s' does not exist in the current context
      Line 16: The name 'Alignment' does not exist in the current context
   
   .. figure:: images/Van-der-Pol-(μ=1e5)-Ode45s
      :align: center
      :alt: Van-der-Pol-(μ=1e5)-Ode45s
   
   <figure>
   .. figure:: images/Van-der-Pol-(μ=1e5)-Ode45s.png
      :align: center
      :alt: Van-der-Pol-(μ=1e5)-Ode45s.png
   </figure>

**Throws:**

Thrown when the ``dydx`` is null.

**Throws:**

Thrown when the ``tspan`` array has less than two elements.

