# Review for final exam (exam #3)

## When and where

The final exam will take place on **Monday, December 14, 1:00 pm, in Olin 305.**

The review session is Wednesday, December 9. Bring your questions.

## Exam rules

* **Closed book and closed notes.**

* **Devices off and out of reach.** Before the exam starts, power off every
  personal electronic device and stow it where you cannot reach it: away in a
  bag, or left with me at the front of the room. Read that list broadly: if a
  thing could deliver you an answer, it does not belong within reach. Having one
  within reach is itself a violation, whether or not you use it.

* **Need a device for a medical or accessibility reason?** For example, glucose
  monitoring or hearing assistance. Arrange it with me before the exam and it
  will be accommodated. Do not wait until exam day to raise it.

* **Bring a blue or black pen, or a pencil or two.** Blank paper is provided for
  scratch work.

## What it covers

Assignments A6 and A7, and the material behind them. The final is **not
cumulative**: nothing from Exam 1 or Exam 2 is examined, although the questions
are written in the languages you already know.

* **Types**: the textbook’s Types, TYPE0, and TYPE1 chapters, and what we did in
  class on why types matter, TYPE0, and TYPE1’s type checker.

* **OBJ**: the textbook's OBJ chapter, the demo programs in `demos/demo-obj`,
  the guides in `guides/obj-handout-classes` and `guides/obj-handout-dispatch`,
  assignment A7, and its solutions (`solutions/a7`).

TYPE0, and the comparison of weak and strong typing with static and dynamic
typing, are from class. They are on the exam with less weight than the homework
material.

Terminology and concepts from those chapters and handouts are fair game, even
where the homework did not ask about them.

## What it looks like

* **Around 30–35 points.** Most questions are selected response, such as
  multiple choice, and are worth 1 point each.

* **Two written questions, worth 3 points each, typed.** These might ask you to
  write the typed version of a function, or to explain in your own words what a
  program prints and why. There is no drawing question.

* Written answers are scored 3, 2, 1, or 0. A 3 is effectively correct, and a
  small slip does not cost you the 3 when it is clear you understand the idea. A
  1 means the idea is not there. A 2 is anything in between, and a 0 is blank.

The exam is meant to be finished well inside the time. Most questions ask you to
**work something out by hand**: the type of an expression, which check rejects a
program, or what an OBJ program prints and why.

Very few ask you to recall a fact. Where a question names a language, read that
first.

## What you should be able to do

### Why types (class)

* Say what a type error is, and why a language would want to catch one.

* Place a language in the table from class: weak or strong, and static or
  dynamic. Say why `REF` is weak and dynamic, and `TYPE1` strong and static.

* Say what `TYPE0` adds to `REF`, and what it does with a badly typed program.

### Finding types: TYPE1 (A6)

* Give the type of an expression from its text, without running it, or say which
  check fails.

* Read and write type expressions, including proc types such as
  `[ [ int => bool ], int => int ]`.

* Write the typed version of an untyped procedure, with every annotation filled
  in, and give its type.

* Know where each kind of expression gets its type: literals, `proc`s from their
  annotations, primitives from their fixed types, applications from the return
  type, and variables from their declarations, by static scope.

* Know the three checks an application makes, and what `if`, `let`, `letrec`,
  `set`, and `{ ... }` require.

* Know when two types are equal.

### Rejections and typing rules (A6)

* Explain why `TYPE1` checks every expression, including a branch that never
  runs and the body of a `proc` nobody calls.

* Explain why `TYPE1` rejects some programs that would run fine in `REF`.

* State the typing rule for a construct in English, and say what a wrong rule
  would let through.

* Say in words what a part of `TYPE1`’s checker does, such as how it checks an
  if or an application.

### Using OBJ (A7)

* Predict what a program with statics, fields, methods, inheritance, and
  overriding prints.

* Know the difference between a static, which belongs to the class and is
  shared, and a field, which belongs to each object.

* Read `<e1>e2`, and say where `e2` is evaluated.

### How classes and objects are built (A7)

* Say which chain a name is looked up in, where the lookup starts, and where it
  stops or fails.

* Know how a class’s statics chain to its superclass’s statics, and what is
  never in that chain.

* Know the parts of an object, one per class plus a root, and which parts a
  method can see.

### Reserved words and dynamic dispatch (A7)

* Say what each reserved word is bound to: `this`, `super`, `self`, `myclass`,
  and `superclass`. Use one to reach a name that a closer binding hides.

* Say which method a call finds, and why a plain call and a call through self
  can find different ones.

* Explain dynamic dispatch: how a method written once can use a subclass’s
  override.

### How to study

* **Redo the predict-first questions from A6 and A7 without running anything.**
  Then check yourself against the run, the feedback on your graded A6, and the
  A7 solutions. The exam asks the same kind of questions, with no tool to check
  against.

* **Work types by hand.** Take expressions from the Types chapter, A6, and
  class, and write a type under every subexpression before you check with
  `TYPE1`.

* **Rerun the `OBJ` lessons with your predictions written down first.** Where a
  prediction is wrong, say which chain or part you got wrong, using the figures
  in the two handouts.

* **Reread the core concepts** listed in A6’s and A7’s Purpose sections.

* **Come to the review session** with whatever surprised you along the way.

### What is not on the exam

* Exam 1 and Exam 2 topics, except as the language a question is written in.

* Type checking of `define` and `declare`.

* Writing interpreter code, and which class or method in the code does what.

* Reserved word `!@`.

* Operators `@` and `@@`.

* `display`, `display#`, and `newline` expressions.

* `!<` and `!>` shorthand.
