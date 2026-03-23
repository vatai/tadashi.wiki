# Extending Tadashi with a new App

We well use a Makefile project as a typical example. A small part of this could
be abstracted away into another Base class, but there is enough potential
diversity in Makefile projects that each one should be treated separately.

## Inheriting from the App class

You should override the following method of the `App` base clase:

- `__init__()` probably needs the most explanation/care: it should end with a
  call to the base constructor `super().__init__(...)`, and need to implement
  and forward the base constructor's parameters:
  - `source`: this is probably the main job of the app specific constructor; you
    probably will have a default value for this, but it should be overridable
    because the transformed app will have a different source (probably with some
    suffix attached to the filename).
  - The rest, `translator`, `compiler_options`, `ephemeral`, `populate_scops`
    should just be forwarded. Figuring out the source is probably.
  - Of course you can expand the list of parameters with app specific ones,
    e.g. `run_args`. All such arguments should be returned by
    `codegen_init_args()` as a dictionary.
- `codegen_init_args()`: see above, return the dictionary of all "non-standard"
  constructor arguments. E.g., `{"run_args": self.run_args}`.
- `compile_cmd()`: This is more-or-less self evident. One important detail is,
  that we need to pass the source filename somehow, so a possible implementation
  would be returning `["make", "-j", f"SOURCE={self.source}"]` (see the next
  [Section](## Modifying the Makefile)).
- `run_cmd()`: The command which will be called to run the app/benchmark, e.g.,
  `["./binary", *self.run_args]`.
- `extract_runtime()`: A function that parses the `proc.stdout.decode()` or
  `proc.stderr.decode()` of the `CompletedProcess` object returned by running
  `run_cmd()` from which you want to obtain the runtime (or equivalent) as a
  `float`.

## Modifying the Makefile

Let's assume the target file you want to transform with Tadashi is
`foo.c`. Hopefully, there is an rule with an explicit list of source files
listed in the Makefile as dependencies for the final binary, and `foo.c` is
among them, which should look something like this:

```
binary: foo.c bar.c
```

Basically we need to make the Makefile take 2 arguments: an "input" source
filename, and an "output" binary filename. So we should modify the above
Makefile as follows

```
SOURCE=foo.c
EXEC=binary

$(EXEC): $(SOURCE) bar.c
```

This doesn't change the Makefile's default behaviour but you can change the
valuse of these variables by calling `make SOURCE=foo-tr.c EXEC=binary-tr`.
This needs to be considered in the `run_cmd()` method where we need to pass the
appropriate variables here (e.g., `f"make SOURCE={self.source}"`).
