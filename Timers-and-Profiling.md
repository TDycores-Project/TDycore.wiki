We use PETSc's [Logging machinery](https://www.mcs.anl.gov/petsc/petsc-current/docs/manualpages/Profiling/index.html) to understand the performance of the dycores. In particular, we've provided some high-level wrappers around the [PetscLogEvent](https://www.mcs.anl.gov/petsc/petsc-current/docs/manualpages/Profiling/PetscLogEvent.html) object that make it very easy to add timers for functions and blocks of code.

## The TDycore Timers Subsystem

The subsystem for timers and profiling is defined almost entirely in `tdytimers.h]`.

When a dycore is initialized, a registry of timers is created with a call to `TDyInitTimers()`. Once this is done, you can manipulate timers with functions/macros as described below. Make sure you include the `tdytimers.h` file wherever you use these timers.

### Function-Level Profiling

The easiest way to use a timer is to instrument a function with a timer using `TDY_START_FUNCTION_TIMER()` and `TDY_STOP_FUNCTION_TIMER()`. These macros automatically create/retrieve a timer for the function and start/stop it as you'd expect. You place the `START` macro at the top of a function, and the `STOP` one at the bottom. For example:

```
void do_some_expensive_things(TDy dy)
{
  TDY_START_FUNCTION_TIMER()
  ... // Do the expensive things
  TDY_STOP_FUNCTION_TIMER()
}
```

There's no need to understand PETSc's logging objects--everything is done for you. These function-level timers are named after the functions in which they appear.

### Manually-Created Timers

Sometimes you want to time something that happens in the middle of a function. You can do this by calling the `TDY_GET_TIMER` function with the `TDY_START_TIMER` and `TDY_STOP_TIMER` macros:

```
void do_various_things(TDy dy)
{
  ... // Stuff happens here

  // Now we want to time a block of code in the middle of the function.
  PetscLogEvent timer = TDY_GET_TIMER("important things");
  TDY_START_TIMER("important things");
  ... // Important things happen here!
  TDY_STOP_TIMER("important things");

  ... // Other stuff happens here

}
```

This is a bit more involved--you need to know that timers are `PetscLogEvent` objects, for example, and you need to name your timers--but not too difficult. As you might have guessed, `TDY_START_FUNCTION_TIMER` and `TDY_STOP_FUNCTION_TIMER` are just wrappers around these constructs.

## Generating Profiling Logs

Adding timers to a code is only part of profiling. You also need to generate profiling reports for runs of interest! Fortunately, this is easy--just add the `-tdytimers` flag to your command line arguments to generate a performance log. This log is named `tdycore_profile.log`. It's a text file containing all performance data collected by PETSc. The timers you've created will show up in the profile just like those embedded in the PETSc library.