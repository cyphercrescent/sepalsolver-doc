Ode89
=====

Solves non stiff ordinary differential equations (ODE) using the Jim Verner 8th and 9th order pair method (Ode89).

.. code-block:: csharp

   Ode.Result Ode89(Func<double, double, double> dydx, double initcon, double[] tspan, OdeOptions options = null)
   Ode.Result Ode89(Func<double, ColVec, ColVec> dydx, double[] initcon, double[] tspan, OdeOptions options = null)

**Parameters:**

* ``dydx``: A function that represents the ODE.
  | double dydx(double t, double y);
  | ColVec dydx(double t, ColVec y);
  | double[] dydx(double t, double[] y);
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

This method uses the Jim Verner 8th and 9th order pair method (Ode89) to solve the ODE. It is an adaptive step size method that adjusts the step size to achieve the desired accuracy.
For best results, the function should be smooth within the integration interval.

.. admonition:: Example

    Solve the ODE :math:`~d^2y/dt^2 = (1 - y^2)y' - y~` with initial condition :math:`~y(0) = [2, 0]~` over the interval :math:`[0, 20]`.
    First we have to convert this to a system of first order differential equations, 
    .. math::
       \begin{array}{rcl}
             y' &=& v \\
             v' &=& (1 - y^2)v - y
        \end{array}
   
   .. code-block:: csharp
   
      // import libraries
      using System;
      using SepalSolver.Math;
      
      //define ODE
      static ColVec vdp1(double t, ColVec y)
      {
           double[] dy;
           return dy = [y[1], (1 - y[0] * y[0]) * y[1] - y[0]];
      }
      //Solve ODE
      (ColVec T, Matrix Y, _) = Ode89(vdp1, [2, 0], [0, 20]);
      // Plot the result
      Plot(T, Y, "-o");
      Xlabel("Time t"); Ylabel("Soluton y");
      Legend(["y_1", "y_2"], UpperLeft);
      Title("Solution of van der Pol Equation (μ = 1) with ODE89");
      SaveAs("Van-der-Pol-(μ=1)-Ode89.png");
   
   

Ouput

   
   .. code-block::
   
      ❌ Syntax Error in Documentation:
      Line 3: A 'using namespace' directive can only be applied to namespaces; 'Math' is a type not a namespace. Consider a 'using static' directive instead
   
   .. figure:: images/Van-der-Pol-(μ=1)-Ode89.png
      :align: center
      :alt: Van-der-Pol-(μ=1)-Ode89.png
   
**Throws:**

Thrown when the ``dydx`` is null.

**Throws:**

Thrown when the ``tspan`` array has less than two elements.

