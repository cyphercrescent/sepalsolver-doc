Ode85s
======

Solves stiff ordinary differential equations (ODE) using Adaptive Diagonally Implicit Runge-Kutta of 8th and 5th Order Local Truncation Error (Ode85s).

**Parameters:**

* ``dydx``: A function that represents the ODE.
  | double dydx(double t, double y);
  | ColVec dydx(double t, ColVec y);
  * t: time.
  * y: state.
  * Returns: evaluation of the ODE.
* ``initcon``: Initial condition for the state y (scalar or array).
* ``tspan``: A two-element array specifying the time interval for integration: [t0, tf].
* ``options``: Optional parameters for the ODE solver (RelTol, AbsTol, MaxStep, Stats, etc.).

**Returns:**

A tuple (T, Y) containing computed time points and corresponding state solutions.

**Remarks:**

This high-order method uses an ESDIRK scheme designed for stringent accuracy tolerances, providing an 8th-order local truncation error step with an embedded 5th-order error estimator.

**Throws:**

Thrown when ``dydx`` is null.

**Throws:**

Thrown when ``tspan`` has fewer than two elements.

