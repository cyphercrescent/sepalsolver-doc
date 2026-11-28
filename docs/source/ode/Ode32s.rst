Ode32s
======

Solves stiff ordinary differential equations (ODE) using Adaptive Diagonally Implicit Runge-Kutta of 3rd and 2nd Order Local Truncation Error (Ode32s).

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

This method uses the 3-stage ESDIRK2(1)3 / TR-BDF2 scheme with an embedded 1st-order estimator (Local Truncation Error order 3 for primary step, order 2 for error estimator).

**Throws:**

Thrown when ``dydx`` is null.

**Throws:**

Thrown when ``tspan`` has fewer than two elements.

