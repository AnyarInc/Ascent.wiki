Ascent has a built in `asc::Module` class, which provides virtual function calls for building complex, modular simulations.

Modular simulations are easy to compose, connect and disconnect during a simulation.

Understanding the purpose of the virtual functions is critical to building a robust and efficient simulation engine.

Ascent does not provide a modular simulator class, but rather provides the structure to build custom simulation engines.

`Module` has the following virtual functions for building simulation loops:
- `link()`
- `init()`
- `operator()()`
- `apply()`
- `propagate(Propagator<double>& propagator, const double dt)`
- `postprop()`
- `postcalc()`

> By default these functions do nothing (except for propagate) and therefore not all must be implemented to build a working simulation engine.

