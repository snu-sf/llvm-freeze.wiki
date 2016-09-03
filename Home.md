Why `undef` cannot have a determined value?
- For example : `undef_0`, `undef_1`, ...
- Signed overflow + Fold-phi-bin optimization!.
    - `a = x + 3 | b = y + 3, c = phi(a, b)  ==> a = x + 3 | b = y + 3, t = phi(x, y), c = t + 3`
    - In src : `a` and `c` must be equal, but in tgt, `a` and `c` may not.

Goto [Experimental Results] (https://github.com/snu-sf/llvm-freeze/wiki/Experimental-Results)