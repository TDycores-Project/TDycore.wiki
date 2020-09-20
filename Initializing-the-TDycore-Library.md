Because the TDycore library uses MPI, PETSc, and other subsystems, we have defined a function to initialize these various subsystems at the beginning of any TDycore-based driver/program:

```
PetscErrorCode TDyInit(int argc, char* argv[]);
```

Call this function where you would ordinarily call `MPI_Init` or `PetscInitialize`. Similarly, we have defined a finalization function to be called at the end of a TDycore-based program:

```
PetscErrorCode TDyFinalize(void);
```

Use this instead of `MPI_Finalize` or `PetscFinalize`. This ensures that all TDycore subsystems properly free their resources.