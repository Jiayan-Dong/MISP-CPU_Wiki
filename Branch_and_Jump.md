# Branch and Jump

The 5-stage MIPS CPU in our source code is with branch predictor and branch delay slot (BDS). Here're the 3 cases of program execution control flow:

1. No jump / branch: Both next PC and PC are provided to i-cache, fetch stage takes 1 cycle.
2. Jump / branch predicted taken: At decode stage, next PC is overwritten to target address (dec_overload), PC is still the same without stall or flush (BDS here).
3. Branch predicted incorrectly: At execute stage, next PC is overwritten to target address (ex_overload). Current PC is incorrect due to mis-prediction, so fetch result is flushed (ex_overload).
