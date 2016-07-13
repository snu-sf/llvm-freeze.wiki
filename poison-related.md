# lang ref
http://llvm.org/docs/LangRef.html#poison-values


It seems it is self-inconsistent... (When does the UB occur?)
I think it is better to find the motivation and actual use of it, rather than articulating this document.

- When poison occur?
  + [GEP with inbounds](http://llvm.org/docs/LangRef.html#getelementptr-instruction)
  + [Add](http://llvm.org/docs/LangRef.html#add-instruction), sub, mul, udiv, sdiv, shl, lshr, ashr

nuw and nsw stand for “No Unsigned Wrap” and “No Signed Wrap”, respectively. If the nuw and/or nsw keywords are present, the result value of the add is a poison value if unsigned and/or signed overflow, respectively, occurs.

# ag "poison" -G .cpp

(omitted memory sanitizer's poison/unpoison, 

and use of poison as an English word, not the "poison value")

- lib/Analysis/ValueTracking.cpp
  + Just helper functions.
  + propagatesFullPoison => Used only ONCE in ScalarEvolution.cpp
  + getGuaranteedNonFullPoisonOp => Used in the below function (isKnownNotFullPoison)
  + isKnownNotFullPoison => Used in ScalarEvolution.cpp, SeparateConstOffsetFromGEP.cpp

- **lib/Analysis/ScalarEvolution.cpp**
  + I think this is the main purpose...

- lib/CodeGen/SelectionDAG/StatepointLowering.cpp
  + In function 
~~~
void
SelectionDAGBuilder::LowerStatepoint(ImmutableStatepoint ISP,
                                     const BasicBlock *EHPadBB /*= nullptr*/) {
~~~
When this condition is false
~~~
  if (!RetTy->isVoidTy() && GCResult) {
     ....blahblahblah
  } else {
    // The token value is never used from here on, just generate a poison value
    setValue(ISP.getInstruction(), DAG.getIntPtrConstant(-1, getCurSDLoc()));
  }
~~~
I think it can be replaced by Undef or something, it does not matter at all.

- lib/Transforms/Scalar/BDCE.cpp
  + Here too. It only appears in comment, and it seems it can be replaced by Undef.
~~~
      // FIXME: In theory we could substitute undef here instead of zero.
      // This should be reconsidered once we settle on the semantics of
      // undef, poison, etc.
      Value *Zero = ConstantInt::get(I.getType(), 0);
~~~
- lib/Transforms/Scalar/Float2Int.cpp
  +  
~~~
// Helper - get a range representing a poison value.
~~~
~~~
// The most obvious way to structure the search is a depth-first, eager
// search from each root. However, that require direct recursion and so
// can only handle small instruction sequences. Instead, we split the search
// up into two phases:
//   - walkBackwards:  A breadth-first walk of the use-def graph starting from
//                     the roots. Populate "SeenInsts" with interesting
//                     instructions and poison values if they're obvious and
//                     cheap to compute. Calculate the equivalance set structure
//                     while we're here too.
//   - walkForwards:  Iterate over SeenInsts in reverse order, so we visit
//                     defs before their uses. Calculate the real range info.

// Breadth-first walk of the use-def graph; determine the set of nodes
// we care about and eagerly determine if some of them are poisonous.
~~~
- lib/Transforms/Scalar/SROA.cpp
  + 
~~~
        // If this index has computed an intermediate pointer which is not
        // inbounds, then the result of the GEP is a poison value and we can
        // delete it and all uses.
~~~
We may need to set gep inbound's semantics when it is out of bound as UB, or we may change this optimization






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
