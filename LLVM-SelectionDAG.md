## Example
### define one intrinsic mapped into different instructions
In IntrinsicsRISCV.td, define one intrinsic IR  
```
def int_riscv_self_add : Intrinsic<[llvm_i32_ty], [llvm_i32_ty, llvm_i32_ty], [IntrNoMem]>;
```
In RISCVInstrInfo.td:  
```
def SelfAddPat0 : Pat<(int_riscv_self_add GPR:$rs1, GPR:$rs2), (ADD GPR:$rs1, GPR:$rs2)>;
def SelfAddPat1 : Pat<(int_riscv_self_add GPR:$rs1, simm12:$rs2), (ADDI GPR:$rs1, simm12:$rs2)>;
```
it generates the patterns as belows:
```
PATTERN: (intrinsic_wo_chain:{ *:[i32] } 6499:{ *:[iPTR] }, GPR:{ *:[i32] }:$rs1, (imm:{ *:[i32] })<<P:Predicate_simm12>>:$rs2)
RESULT:  (ADDI:{ *:[i32] } GPR:{ *:[i32] }:$rs1, (imm:{ *:[i32] })<<P:Predicate_simm12>>:$rs2)
Pat Complexity:12 Result Pat Cost1

PATTERN: (intrinsic_wo_chain:{ *:[i32] } 6499:{ *:[iPTR] }, GPR:{ *:[i32] }:$rs1, GPR:{ *:[i32] }:$rs2)
RESULT:  (ADD:{ *:[i32] } GPR:{ *:[i32] }:$rs1, GPR:{ *:[i32] }:$rs2)
Pat Complexity:8 Result Pat Cost1
```



