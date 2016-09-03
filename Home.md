Why `undef` cannot have a determined value?
- `undef` is not a number. Optimization `x < x + 1 ==> true`
    - if `x + 1` overflows, this will be `undef`
    - if `undef` is interpreted as a hidden value within range -2^31 ~ (2^31 - 1), this never can be true
    - Therefore, `undef` must be interpreted as a non-numeric value 
- `undef` can be constant-propagated. However LLVM does not guarantee that the copied `undef`s will be optimized into same numerical value. why?
    - For example : LLVM does not do thing like `x = undef_0, y = x ==> x = undef_0, y = undef_0 ==> x = 1, y = 1`
    - Problem : Signed overflow + Fold-phi-bin optimization!
        - `a = x + 3 | b = y + 3, c = phi(a, b)  ==> a = x + 3 | b = y + 3, t = phi(x, y), c = t + 3`
        - If `x + 3` and `t + 3` overflows in tgt, they must be 'identical undefined value'(otherwise refinement does not hold). However, it is hard to find out 'equivalent classes' of undefined values.

Goto [Experimental Results] (https://github.com/snu-sf/llvm-freeze/wiki/Experimental-Results)