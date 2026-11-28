Ode32i
======

Solves implicit ordinary differential equations (ODE) using Adaptive Diagonally Implicit Runge-Kutta of 3rd and 2nd Order Local Truncation Error (Ode32i).

**Parameters:**

* ``fun``: A function that represents the implicit ODE residual: f(t, y, y') = 0.
* ``initcon``: A tuple containing initial state y0 and initial derivative yp0.
* ``tspan``: Time interval [t0, tf].
* ``options``: Solver options configured via Odeset(...).

**Returns:**

A tuple (T, Y, Yp) containing time points, solution values, and derivative values.

**Throws:**

Thrown when ``fun`` is null.

**Throws:**

Thrown when ``tspan`` has fewer than two elements.

