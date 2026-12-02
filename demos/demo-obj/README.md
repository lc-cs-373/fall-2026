# CS 373 - Demo: OBJ

## Running a lesson

```bash
cd .../languages-ng/src/OBJ/python
plcc-rep .../fall-2026/demos/demo-obj/01_class_new
```

It prints the result of every line, including the name for each `define`.
The comment beside a line says what it should print. A line marked
`no binding for ...` is meant to fail, and the run continues.

To try your own lines with everything the lesson defined, add `-` after the
file. `plcc-rep` runs the file, then gives you a `>>>` prompt. Ctrl-D ends it.

```bash
plcc-rep .../fall-2026/demos/demo-obj/01_class_new -
```

## The lessons

File                  | What it shows
-|-
`01_class_new`        | classes, `new`, fields
`02_methods`          | methods, an `init` method, calls between methods
`03_static`           | static members
`04_inheritance`      | `extends`: a subclass has its superclass's members
`05_overriding`       | overriding, and a method written once for every subclass
`06_classexp`         | what a class can see
`07_newexp`           | what an object and its methods can see
`08_deshadowing`      | `this`, `myclass`, `super`, `superclass`, `!@`
`09_this_vs_self`     | `this` vs. `self`
`10_dynamic_dispatch` | which method a call finds
