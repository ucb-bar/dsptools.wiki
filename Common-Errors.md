# Verilator not installed
If Verilator is not installed, running `sbt test` will fail on `dsptools.numbers.BlackBoxFloatSpec`.

# `implicits` object not imported
Doing operations like `a+b` may fail with mysterious error messages like
```[error] found : T [error] required: String```
If `dsptools.numbers.implicits._` (the _ at the end is important!) is not imported, then the implicit conversion that converts `a+b` to `Ring[T].plus(a,b)` won't be in scope and the compiler assumes `a+b` means `a.toString + b`, which is not what you want.