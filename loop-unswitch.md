미완성인데 도움이 될까 해서 올려봅니다. 

## LoopUnswitch

### runOnLoop
- AC, LI, LPM, DT 사용
  + LI 무엇인지 알아봐야 함.
- F->SanitizeMemory Attr 있으면 computeLoopSafetyInfo()
  + loopSafetyInfo 무엇인지?
  + `http://clang.llvm.org/docs/MemorySanitizer.html` 를 보면,
  + 컴파일 시 (Simply compile and link your program with -fsanitize=memory flag.)
  + 런타임에서 uninitialized read 시에 에러 내고 종료
- EnabledPGO = F->getEntryCount().hasValue()
  + PGO: profile-guided optimization?
  + `http://llvm.org/devmtg/2013-11/slides/Carruth-PGO.pdf` 시간 나면 보기
  + metadata에서 읽어오는데, 아마 몇 번 이 함수가 불리는지인 것 같음
- LUwBlockFreq && EnabledPGO 이면 (앞의 것은 컴파일 인자로 줄 수 있다)
  + loop의 header의 freq가 특정 threshold 이하면 cold로 표시. (thres는 컴파일 인자로 받음)
  + 대충 이해하기론 함수의 블록마다 frequency를 측정한다는 것 같음
- processCurrentLoop()을 반복
  + Changed와 redoLoop이 따로 쓰임. 왜?
    + change가 되었어도 redo할 필요가 없다면 말이 됨.
    + change가 안 되었어도 redo할 필요가 있다면? 이런 일이 있나?

### processCurrentLoop
- initLoopData: header / preheader를 현재 룹에서 찾아서 지정.
  + preheader 없으면 ret false
  + loops.isSafeToClone() 이 false면 ret false
    * loop 블록 누구라도 terminator가 indirectbr이면 (왜인지 모르겠음)
    * call 또는 invoke면서 noduplicate이면 ret false (왜인지 모름)
    * EHpad 관련 (잘 모름)
    * Instruction이 isTokenTy(?) 면서 isUsedOutsideOfBlock 이면 false (이해 안 함)
  + !hasDedicatedExits() 면 ret false
    * 모든 exit이 loop에 dominate되지 않으면 false
- BranchesInfo.countLoop(..)이 false 리턴하면 ret false
  + 더 이상 loop unswitch할 수 없는지 분석하는 듯.
- TryTrivialLoopUnswitch 해봄
- Loop block의 instruction마다 보면서,
  + CallSite이고 (call / invoke), convergent attr 있으면 false
    * syncthread같이, 무엇에도 control-dependent하면 안 되는 것? 정확히 이해는 안 됨
  + invoke이면서 unwindDest에서 pred를 split할 수 없으면 false (이해 안 함)
- optforsize = true이면, unswitch는 사이즈를 늘리므로 안 함.
- 뭔가 Header의 freq가 ColdEntryFreq보다 낮으면 안 함.
- 이제 Loop의 블록을 돌면서 Loop-invariant cond에 따라 branching하는 것을 찾아 unswitch함.
  + 만약 sanitizeMemory를 하면서 isGuaranteedToExecute가 아니면 지금 블록을 unswitch 안함.
    * isGuaranteedToExecute: terminator가 모든 exit을 dominate하는지 체크 
  + terminator가 branchInst이고 conditional이면,
    * Value *LoopCond = FindLIVLoopCondition(BI->cond, L, ..) 구해서
    * LoopCond가 있으면 UnswitchIfProfitable(LoopCond ,True, TI)을 실행.
  + terminator가 switch이면,
    * 마찬가지로 LoopCond 찾고, 케이스가 1개 이상이면 실행
    * 각 케이스를 돌면서, isUnswitched를 체크함. 이미 되어있으면 넘김.
    * 아닌 첫 케이스를 찾았으면 UnswitchVal 세팅함.
    * UnswitchIfProfitable(LoopCond, UnswitchVal) 실행.
  + 마지막으로 그 블록의 모든 instr에 대해, select인지 보아서
    * cond에 대해 FindLIVLoopCondition 실행 후 unswitchIfProfitable(LoopCond, True) 실행함.

### FindLIVLoopCondition(Value *Cond, Loop *L, bool &Changed)
- Cond가 vectorTy이면 ret nullptr
- constant라도 ret nullptr (constand folding)
- L->makeLoopInvariant(Cond, Changed) 가 true면 Cond 리턴
  + Cond가 invariant면 hoisting도 해주는 것으로 추정됨
- Cond가 Binop이면서 And / Or 중 하나면
  + 왼쪽 / 오른쪽 recursive하게 FindLIVLoopCondition 실행해서 hoist되면 그걸 리턴.

### Loop::makeLoopInvariant(I)
- I가 LoopInvariant면 true 리턴.
- hoisting 가능하면 한다.
- 과정:
  + isLoopInvariant(I) => ret true (I가 Loop 밖에 있는 경우)
  + !isSafeToSpeculativelyExecute(I) => ret false (I를 위로 올릴 수 없는 경우 (undef behav. 등으로 인해))
    * ValueTracking.cpp에 있음
    * br은 false, select는 true
  + mayreadfrommemory => ret false (speculativelyExecute?)
  + isEHPad() => ret false (EH block instructions are immovable)
  + 다 통과하면,
    * InsertPt 세팅 (없으면 preheader->terminator)
    * operand마다 makeLoopInvariant(op)
    * I->moveBefore(InsertPt)
  

### UnswitchIfProfitable(LoopCond, Val, TI = nullptr)
- CostAllowsUnswitching() = true이면,
- UnswitchNontrivialCondition(LoopCond, Val, Loop, TI)

### UnswitchNontrivialCondition(LoopCond, Val, Loop, TI)
- preheader-header edge를 분리해서 NewPreheader를 넣는다.
- LoopBlocks에 (new) preheader를 포함해서 모은다.
- ExitBlocks를 모은다.
- SplitExitEdges로 모두 split한다.
- 새 ExitBlocks를 모아서 다시 LoopBlocks에 모은다.
- LoopBlocks를 clone한다. VMap에 mapping을 가지고 있다.
  - NewBlocks의 블록들의 함수 blocklist 위치를 적절히 (original preheader 바로 밑으로) 옮긴다.
  - NewLoop을 clone해서 만든다. CloneLoop, VMap을 사용함.
  - BranchesInfo도 clone.
- ParentLoop이 있다면, 새 룹의 preheader를 ParentLoop에 넣는다.
- ExitBlock마다 루프를 돌면서
  - 대응되는 클론된 NewExit도 ExitBlock과 같은 룹(있다면)에 넣는다. (Exit은 원래 룹에는 안 들어있음)
  - NewExit의 successor (유일함)의 phi 노드마다 NewExit에서 왔을 때의 값을 추가한다.
  - Landing Pad 관련..
- RemapInstruction

### TryTrivialLoopUnswitch

### countLoop