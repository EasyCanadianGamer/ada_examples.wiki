# Syntax, Semantics & Programming Model

## Programming Model

Ada supports multiple paradigms, but the three you'll use constantly are:

- **Imperative** — you write step-by-step instructions that change program
  state (assignments, loops, conditionals).
- **Object-Oriented** — via *tagged types*, Ada supports inheritance and
  polymorphism, added formally in Ada 95.
- **Concurrent** — *tasks* and *protected objects* are part of the language
  itself, not an external library (we'll touch on this briefly here; Task B
  will go deeper).

Ada is also **strongly, statically typed** — every object has a fixed type
determined at compile time, and the compiler will stop you from mixing
incompatible types even when other languages would happily (and silently)
convert between them.

---

## Basic Syntax

A few surface-level things that make Ada instantly recognizable:

- **Case-insensitive** — `Put_Line`, `PUT_LINE`, and `put_line` are the same
  identifier. (Convention is Mixed_Case_With_Underscores.)
- **Comments** start with `--` and run to the end of the line (no
  multi-line comment syntax).
- **Blocks are explicitly closed** — `end if;`, `end loop;`,
  `end Procedure_Name;` — nothing is inferred from indentation.
- Every statement ends in a semicolon `;`.

```ada
-- This is a comment
with Ada.Text_IO; use Ada.Text_IO;

procedure Hello is
begin
   Put_Line ("Hello, world!");
end Hello;
```

`with` imports a package (like an `import`/`#include`), and `use` lets you
reference its contents without prefixing (e.g., `Put_Line` instead of
`Ada.Text_IO.Put_Line`).

---

## Data Types & Strong Typing

Ada's type system is one of its defining features. You're not just picking
`Integer` or `Float` — you can define your own constrained types, and the
compiler enforces the constraints for you.

```ada
type Percentage is range 0 .. 100;   -- custom constrained integer type
type Grade is (F, D, C, B, A);       -- enumeration type

Score : Percentage := 95;
Letter : Grade := A;
```

If you try to assign `Score := 150;`, the compiler (or a runtime check)
will catch it — that value is **outside the legal range** of `Percentage`.
This is a big part of why Ada is so reliable: entire categories of bugs
(off-by-one errors, invalid states) get caught before the program runs.

Ada also has **arrays** and **records** (similar to structs):

```ada
type Int_Array is array (1 .. 5) of Integer;
Numbers : Int_Array := (1, 2, 3, 4, 5);

type Point is record
   X : Float;
   Y : Float;
end record;

Origin : Point := (X => 0.0, Y => 0.0);
```

---

## Control Flow (Statements)

**If/elsif/else:**

```ada
if Score >= 90 then
   Put_Line ("A");
elsif Score >= 80 then
   Put_Line ("B");
else
   Put_Line ("Needs improvement");
end if;
```

**Case statement** (must be exhaustive — Ada forces you to handle every
possibility, or explicitly use `others`):

```ada
case Letter is
   when A =>
      Put_Line ("Excellent");
   when B | C =>
      Put_Line ("Good");
   when others =>
      Put_Line ("Keep working at it");
end case;
```

**Loops** — Ada has one core `loop` construct, adapted with keywords:

```ada
-- Counting loop
for I in 1 .. 10 loop
   Put_Line (Integer'Image (I));
end loop;

-- While loop
while Score < 100 loop
   Score := Score + 1;
end loop;

-- Bare loop with explicit exit
loop
   exit when Score = 100;
   Score := Score + 1;
end loop;
```

---

## Subprograms (Procedures & Functions)

Ada distinguishes **procedures** (no return value) from **functions**
(return a value):

```ada
procedure Greet (Name : String) is
begin
   Put_Line ("Hello, " & Name);
end Greet;

function Square (N : Integer) return Integer is
begin
   return N * N;
end Square;
```

Parameters can be explicitly marked as `in` (read-only, default), `out`
(write-only), or `in out` (read-write) — the compiler enforces this,
another spot where Ada catches misuse at compile time instead of runtime.

```ada
procedure Increment (Value : in out Integer) is
begin
   Value := Value + 1;
end Increment;
```

---

## Packages (Modularity)

Packages are Ada's unit of modularity — they separate a **specification**
(the public interface, `.ads` file) from a **body** (the implementation,
`.adb` file). This is similar to a header/implementation split in C, but
built into the language itself.

```ada
-- math_utils.ads (specification)
package Math_Utils is
   function Square (N : Integer) return Integer;
end Math_Utils;
```

```ada
-- math_utils.adb (body)
package body Math_Utils is
   function Square (N : Integer) return Integer is
   begin
      return N * N;
   end Square;
end Math_Utils;
```

Other code then just does `with Math_Utils; use Math_Utils;` to use it.

---

## Exception Handling

Ada has built-in exception handling, similar to try/catch in other
languages:

```ada
begin
   Value := 10 / Divisor;
exception
   when Constraint_Error =>
      Put_Line ("Cannot divide by zero!");
end;
```

Ada raises predefined exceptions automatically for things like
out-of-range values (`Constraint_Error`) or array bounds violations
(`Index_Error`), reinforcing the "catch bugs before they cause damage"
philosophy.

---

## See Our Examples in Action

For working, compilable versions of these concepts, check out our
[[example programs](https://github.com/EasyCanadianGamer/ada_examples)](https://github.com/EasyCanadianGamer/ada_examples) —
`ada_ex` covers basics like variables and loops, and `calc` demonstrates
control flow and exception handling in a small calculator app.