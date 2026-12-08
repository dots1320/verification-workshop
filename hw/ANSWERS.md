# Homework answers

Yin ZeYan (GitHub: dots1320)

OpenJML 21.0.29, JBMC 6.11.0, Java 21.0.4

## OpenJML

### 1. Absolute

OpenJML reports `ArithmeticOperationRange` at `return -n;` for
`n = Integer.MIN_VALUE` (`-2147483648`). Its absolute value is `2147483648`,
so the Java `int` operation wraps back to `-2147483648`.

I used `requires n > Integer.MIN_VALUE;` so the result can always be
non-negative and equal to `n` or `-n`. Changing only `ensures` leaves the
overflow check in place. To return the exact absolute value for every `int`
input, the implementation would need to negate in a wider type and return it.

### 2. SumX

The original invariant only bounds `i`. OpenJML reports `Postcondition` and
`ArithmeticOperationRange` because it cannot relate `s` to `i`. The program
computes the correct sum for `0 <= x && x <= 1000`.

I added `s == i * (i + 1) / 2` to the loop invariants and kept the given
`decreases x - i`. Each iteration adds the new value of `i` to `s`, and the
loop exits with `i == x`.

The largest upper bound that verifies is `65535`. Its sum is `2147450880`,
which fits in an `int`. At `65536`, the sum is `2147516416`. The final
addition can overflow, causing `ArithmeticOperationRange` and
`LoopInvariant` failures. JML evaluates the specification's multiplication
using mathematical integers. The submitted precondition uses `x <= 1000`.

### 3. Max

I added `1 <= i && i <= a.length` and invariants saying that `m` is at
least every element in `a[0..i)` and occurs in that prefix. The loop
variant is `a.length - i`.

With the original loop, OpenJML verifies that the result occurs in the array,
but cannot prove it is at least every element. I suspected that
`i < a.length - 1` skips the last element, so the method can miss the
maximum when it is at the end.

### 4. BinarySearch

OpenJML reports `ArithmeticOperationRange` and `Postcondition` in
`midpoint`. For `midpoint(1073741824, 1073741824)`, the sum wraps to
`-2147483648` and the method returns `-1073741824`. The smallest array
whose largest index can overflow when doubled has length `2^30 + 1`.
Searching for `1` in an all-zero array of that length would reach
`lo = hi = 1073741824` and then try to access a negative index.

With `pure` in place, OpenJML can verify `search` using the contract of
`midpoint`. Removing `pure` adds an `Assignable` failure and two
`LoopInvariant` failures in `search`. With the default frame condition
`\everything`, the call could modify the array and invalidate the facts
known about its elements.

After restoring `pure`, I used `lo + (hi - lo) / 2`. The difference fits
in an `int` and the result is between `lo` and `hi`. Both methods verify.

## JBMC

### 5. Max, again

With `--unwind 3 --no-unwinding-assertions`, JBMC found `{3, 32770}`.
The original loop returns `3`, so `r >= a[j]` fails at `j = 1`. This
confirms that the loop skips the last element.

The smallest unwind bound and array-length limit that expose the bug are both
`2`. With both bounds set to `2`, JBMC found `{-1, 2147483647}`.
One unwind reaches only the first element's check, and length `1` allows
only single-element arrays after the precondition. This is an example of the
small scope hypothesis, since two elements are enough to expose the bug.

I changed the condition to `i < a.length`, and OpenJML verified the fix.
With unwinding assertions enabled and the default array limit of `5`,
`--unwind 5` fails at the harness loop's unwinding assertion. Checking five
elements and then exiting the loop requires `K = 6`. With an array limit
of `4`, `K = 4` still falls short of the exit check, and `K = 5` proves
that the result is an element and is at least every element for every
non-empty array of length at most four. JBMC's safety checks also pass.

### 6. SumX, again

The harness assumes `0 <= x && x <= 1000`, calls `SumX.sum(x)`, and
asserts `r == x * (x + 1) / 2`. The multiplication fits in an `int` for
that range.

With `--unwind 10 --no-unwinding-assertions`, only `x = 0..9` reach
the assertion. With unwinding assertions enabled, `K = 10` fails because
some inputs need more iterations. The minimum successful bound is
`K = 1001`, enough for the `1000` iterations and the final exit check
when `x = 1000`. That input still fails the unwinding check at
`K = 1000`.

The following runs used `--no-unwinding-assertions`. Total time includes
compilation and the script.

| K | SAT variables | SAT clauses | Solver time (s) | Total time (s) | Inputs reaching the assertion |
| --- | ---: | ---: | ---: | ---: | --- |
| 10 | 4635 | 13635 | 0.003497 | 0.995671 | `0..9` |
| 100 | 9584 | 30251 | 0.022867 | 0.607602 | `0..99` |
| 1001 | 66867 | 666127 | 1.810850 | 2.762294 | `0..1000` |

At `K = 1001` with unwinding assertions enabled, the proof passed with
66870 variables, 666136 clauses, 1.462060 s solver time and 2.438174 s total
time.

OpenJML needed the sum invariant to prove the postcondition by induction and
used the given `decreases` clause to prove termination. JBMC needed a
harness and a bound that covers every allowed input.

### 7. BinarySearch, again

With the original `midpoint`, `search` passes at `K = 6` and array
lengths up to five. Its indices are at most four, so `lo + hi` is at most
eight. The harness itself caps the length at five. Even if that cap and the
JBMC array limit were raised, checking an array with over a billion elements
would make the sorting constraints and loop unrolling impractical.

The direct harness assumes `0 <= lo && lo <= hi`, calls `midpoint`, and
checks `lo <= r && r <= hi`. At `K = 1`, JBMC found
`lo = 229638144`, `hi = 2068840448`, and `r = -998244352`.
The sum of the inputs overflows. The harness passes with the fixed formula.
It has no loops or arrays to bound, so the result covers every integer pair
satisfying the precondition.

## Comparison

### 8. Comparison

| Program | OpenJML result and changes | JBMC result and bound |
| --- | --- | --- |
| SumX | Added the sum invariant and used the given `decreases` clause to prove correctness and termination for `x = 0..1000`. | The harness checks `x = 0..9` at `K = 10` with unwinding assertions disabled and covers the full precondition at `K = 1001` with them enabled. |
| Max | Added the prefix invariants and a loop variant. After fixing the loop, the proof covers every non-empty array length. | Found the bug with `K = 2` and length limit `2`. Verified the fix at `K = 5` with unwinding assertions and length limit `4`. |
| BinarySearch | Found the overflow in `midpoint`. With `pure` restored and the formula fixed, both methods verify. | The array harness at `K = 6` and length limit `5` misses the bug. The direct harness finds it at `K = 1` and passes after the fix. |

I would use OpenJML to prove a contract for arbitrary loop lengths when I
can write a suitable invariant. I would use JBMC to find concrete
counterexamples or verify a bounded input space with a harness and enough
unrolling to pass the unwinding checks.
