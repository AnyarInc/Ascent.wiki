Modular Mass-Spring-Damper

By building these components in a modular manner, we can assemble any number of masses, springs, and dampers and solve the system without the need of matrix methods and state-space modeling.

This code is also in the examples folder of the Ascent repository: modular-spring-damper

### The Body class
The `asc::state_t` is by default a `std::vector<double>`, it can easily be redefined to `std::vector<float>` or to another container such as `std::deque<double>`. However, changing the container from a vector will affect design choices and speed.

The `state` input to the Body class is the entire state of all parameters to be integrated.

An `asc::Param` is a single parameter within the state. It contains a reference to an element within the `std::vector`, which means that the state vector must have enough memory reserved at the time of initializing all `asc::Params`. If the vector reallocates, then all the `asc::Param`s will become invalid. In most cases it is recommended to use the `reserve` method to reserve a large amount of memory and therefore avoid reallocation. Use `reserve` and not `resize` because `resize` will allocate memory.

``` C++
struct Body
{
   Body(asc::state_t& state) : s(state), v(state) {}

   asc::Param s; // position
   asc::Param v; // velocity
   double m{}; // mass
   double f{}; // force

   void operator()(const asc::state_t&, asc::state_t& D, const double)
   {
      s(D) = v;

      if (m > 0.0)
         v(D) = f / m;
      else
         v(D) = 0.0;

      f = 0.0;
   }
};
```

`D` is the derivative state vector.

The code `s(D) = v;` is assigning velocity to the derivative of position.

The code `v(D) = f / m` is assigning force / mass to the derivative of velocity (i.e. acceleration).