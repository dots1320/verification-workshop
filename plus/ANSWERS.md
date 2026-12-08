# Homework plus: answers

Name(s): Yin ZeYan (GitHub: dots1320)

Tools: OpenJML 21.0.29 and JBMC 6.11.0.

### 1. Invariants from an LLM

| Method | LLM | Rounds | Mistakes | Final invariants by |
| --- | --- | --- | --- | --- |
| `count` | Codex | 1 | None reported | Codex |
| `reverse` | Codex | 1 | None reported | Codex |
| `isqrt` | Codex | 1 | None reported | Codex |
| `dutchFlag` | Codex | 1 | None reported | Codex |

OpenJML accepted all four methods individually and together. It checks that each invariant holds
when the loop starts, still holds after each iteration, and is strong enough to prove the postcondition
when the loop exits. It also checks safety and the `decreases` clauses. An incorrect or insufficient
invariant fails these checks. The proof relies on OpenJML and the given contracts.

### 2. The Zune bug

With `--unwind 31 --no-unwinding-assertions`, JBMC only checks whether returned years are in range
on executions that finish within the bound. That skips the days on which the loop gets stuck.
With unwinding assertions enabled at K = 31, the input `days = 1827` gets stuck in 1984 with
366 days left. At K = 60, JBMC still fails, this time on `days = 366` in 1980.

The loop enters when `days > 365` and advances past a leap year only when `days > 366`.
On the 366th day of a leap year, both variables stay the same forever. The Zune froze on
December 31, 2008, day 10593 counting January 1, 1980 as day 1. The fix returns the current year
once the remaining days fit in it.

After the fix, the smallest successful bound is K = 30 for both harnesses. At K = 29, an unwinding
assertion fails because the loop can subtract 29 full years before its final condition check.
For every input from 1 to 10950, `yearOf` terminates and returns a year in the allowed range.
`yearOfIsRight` also proves that the input day falls in the returned year. The bound `365 * 30`
covers days through December 23, 2009.

Changing `days > 366` to `days >= 366` subtracts a full year from `days = 366` and returns 1981.
`yearOfInRange` accepts 1981. `yearOfIsRight` rejects it because `daysBefore(1981)` is 366 and the
input day must be strictly greater than that.

Q (★): Why does `./esc` say OK on the original? What changes with `decreases`?

The original proof only establishes partial correctness: if the method returns, the result is in range.
It does not prove termination. Adding `decreases days` gives a `LoopDecreases` failure on the original
code because the loop makes no progress with 366 days left in a leap year. The fixed version passes
with this decreasing measure.

### 3. Range

Even with `lo <= hi`, the subtraction `hi - lo` and the following `+ 1` can overflow an `int`.
OpenJML reports `ArithmeticOperationRange` and `Postcondition` failures. With `lo = -2147483648`
and `hi = 2147483647`, the interval contains 4294967296 integers, beyond the range of `int`.

JBMC found the same overflow with `lo = -633754814` and `hi = 1972821695`. The original method
returns -1688390786 for an interval of size 2606576510. The fixed method returns `long` and casts
`hi` before subtracting. OpenJML and `RangeCheck.size --unwind 1` pass with the original contract.

### 4. StackAr

Removing `top--` from `pop` made OpenJML flag the postcondition requiring `top` to decrease. JBMC
flagged `s.size() == n` after a push and a pop on a stack of capacity 1. The reference stack was empty
after the pop, and the implementation still reported size 1. With the decrement restored, both checks pass.

A contract that only specifies the size could miss a wrong return value that JBMC catches by comparing
it with the reference stack. JBMC can miss a bug that needs a longer sequence or a larger stack than the
harness covers. OpenJML can catch that bug if it violates a contract.

### 5. SafeLock

With unwinding assertions disabled, the original version passes at K = 1 through K = 4. JBMC finds
its first counterexample at K = 5.

```text
wrong PIN -> wrong PIN -> Close -> wrong PIN -> correct PIN
```

The original `Close` clears `failed` while the safe is `LOCKED`. The safe therefore records only one
of the three wrong PIN attempts and opens on the correct PIN. The fix resets `failed` only when
`Close` actually closes an `OPEN` safe.

These are the results for `neverOpensAfterTooManyWrongPins` on the fixed code with
`--no-unwinding-assertions`.

| K | SAT variables | SAT clauses | Solver time (s) | Total time (s) | Result |
| --- | ---: | ---: | ---: | ---: | --- |
| 8 | 46050 | 68865 | 0.181350 | 0.809728 | SUCCESSFUL |
| 10 | 56941 | 87971 | 0.354194 | 1.042682 | SUCCESSFUL |
| 12 | 67836 | 107563 | 0.669870 | 1.342203 | SUCCESSFUL |

The total time includes compilation and running `./bmc`. `onlyAdminUnblocks` passed at K = 8 and
K = 12. It checks that a transition out of `BLOCKED` requires an `AdminReset` with the correct code.

The pass at K = 12 rules out counterexamples within that bound. The harness uses `nondetBoolean()` to
keep choosing events, so it can generate sequences of any length. With unwinding assertions enabled,
JBMC will report that the harness loop can continue past any finite K.
