# lang ref
http://llvm.org/docs/LangRef.html#poison-values
It seems it is self-inconsistent... (When does the UB occur?)
I think it is better to find the motivation and actual use of it, rather than articulating this document.

# ag "poison" -G .cpp

(omitted memory sanitizer's poison/unpoison, and use of poison as an English word, not the "poison value")

- lib/Analysis/ValueTracking.cpp
- lib/Analysis/ScalarEvolution.cpp
- lib/CodeGen/SelectionDAG/StatepointLowering.cpp
- lib/Transforms/Scalar/BDCE.cpp
- lib/Transforms/Scalar/Float2Int.cpp
- lib/Transforms/Scalar/SROA.cpp







==================================================
==================================================
==================================================
==================================================
==================================================









# ag "poison" -G .ll

(omitted memory sanitizer's poison/unpoison)

- test/Analysis/ScalarEvolution/flags-from-poison-dbg.ll
~~~
3:; Make sure poison value tracking works in the presence of @llvm.dbg
~~~

- test/Analysis/ScalarEvolution/flags-from-poison.ll
~~~
4:; reasoning about how a poison value from overflow would trigger
84:; With no load to trigger UB from poison, we cannot infer nsw.
253:; producer of poison and the load that consumes it.
275:; Without inbounds, GEP does not propagate poison in the very
297:; Multiplication by a non-zero constant propagates poison if there is
320:; Multiplication by a non-constant should not propagate poison in the
343:; Multiplication by a non-zero constant does not propagate poison
366:; Division by poison triggers UB.
386:; Remainder of poison by non-poison divisor does not trigger UB.
406:; Store to poison address triggers UB.
~~~

- test/Analysis/ScalarEvolution/trip-count9.ll
~~~
126:; (a) %i.next is a poison value after the second iteration, which can
129:; dependent on the poison value.
~~~

- test/Bitcode/constantsTest.3.2.ll
~~~
66:  ;poison
67:  ; CHECK-NEXT: %poison = sub nuw i32 0, 1
68:  %poison = sub nuw i32 0, 1
~~~

- test/Transforms/Inline/alloca-bonus.ll
~~~
36:; %D poisons this call, scalar-repl can't handle that instruction.
95:; %B poisons this call, scalar-repl can't handle that instruction. However, we
136:; %D poisons this call, scalar-repl can't handle that instruction. However, if
137:; the flag is set appropriately, the poisoning instruction is inside of dead
~~~
