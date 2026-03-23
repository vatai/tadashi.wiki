# Extending Tadashi with a new App

We well use a Makefile project as a typical example. A small part of this could
be abstracted away into another Base class, but there is enough potential
diversity in Makefile projects that each one should be treated separately.

## Inheriting from the App class

You should override the following method of the `App` base clase:

- `__init__`
- `codegen_init_args`
- `compile_cmd`
- `run_cmd`
- `extract_runtime`

- `source`
- `translator`
- `compiler_options`
- `ephemeral`
- `populate_scops`
- `run_args`

## Modifying the Makefile
