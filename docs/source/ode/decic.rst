decic
=====

Compute consistent initial conditions for ODE32I, ODE43I and ODE85I.

**Parameters:**

* ``fun``: The function that represents the implicit ODE. The function should accept three doubles (time, state, and its derivative) and return a double representing the derivative of the state.
* ``t0``: An array of time points at which the solution is desired. The first element is the initial time, and the last element is the final time.
* ``y0``: The initial value of the dependent variable (state).
* ``ytruth``: An array of intergers indicating which component of y0 is fixed and which is not.
* ``yp0``: The initial time derivative of the dependent variable (state).
* ``yptruth``: An array of intergers indicating which component yp0 is fixed and which is not.
* ``options``: Optional parameters for the ODE solver, such as relative tolerance, absolute tolerance, and maximum step size. If not provided, default options will be used.

**Returns:**

A tuple containing two elements:
* double y0: modified initial state.
* double yp0: modified initial rate of change.

**Remarks:**

decic changes as few components of the guess as possible. You can specify that certain components are to be held fixed by setting ytruth(i) = 1 if no change is permitted
in the guess for Y0(i) and 0 otherwise.An empty array for yptruth is interpreted as allowing changes in all entries.yptruth is handled similarly.
You cannot fix more than length(Y0) components.Depending on the problem, it may not be possible to fix this many.It also may not be possible to fix certain components of Y0 or YP0.
It is recommended that you fix no more components than necessary.

.. admonition:: Example

    Determine the consistent initial condition for the implicit ODE :math:`~ty^2y'^3 - y^3y'^2 + t(t^2 + 1)y' - t^2y = 0~` with initial condition :math:`~y(0) = \sqrt{1.5}~`.
      
   .. code-block:: csharp
   
      //define ODE
      static double fun(double t, double y, double yp) =>
         t * y * y * yp * yp * yp - y * y * y * yp * yp + t * (t * t + 1) * yp - t * t * y;
         var opts = Odeset(Stats: true);
         double t0 = 1, y0 = Sqrt(t0 * t0 + 1 / 2.0), yp0 = 0;
         (y0, yp0) = decic(fun, t0, y0, 1, yp0, 0);
          
      // print result to console
      Console.WriteLine($"y0 = {y0}");
      Console.WriteLine($"yp0 = {yp0}");
   
   

Ouput

   
   .. code-block::
   
      y0 = 1.224744871391589
      yp0 = 0.8164965809290651
   
**Throws:**

Thrown when the ``dydx`` is null.

**Throws:**

Thrown when the ``tspan`` array has less than two elements.

