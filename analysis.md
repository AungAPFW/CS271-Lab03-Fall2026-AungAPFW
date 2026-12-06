# Lab 03: The Pipeline Detective

**Student name:** Aung Aung

## Instructions

1. Run `make sim` from the repository root.
2. Open the generated `dump.vcd` in Surfer.
3. Use Writeback and Execute signals to investigate the five mystery instructions.
4. Record what you observed. Explain any interpretation with evidence from the waveform.

## Clue collection

Use `WB_write_en` to locate each meaningful register write. At each event, record the cycle, destination register, and value. Register addresses may appear in hexadecimal or decimal. For example, `0xa` is register `X10`.
All in Hex
| Instruction # | Cycle reaching WB | Destination register (`WB_rd_addr`) | Value written (`WB_ex_out`)  |
|---|---:|---|---:|
| 1 | 5 | 9 | 7
| 2 | 9 | a | c |
| 3 | d | b | 13 |
| 4 | 11| c | f |
| 5 | 15| d | f|

If a value does not match your expectations, record what appeared and check the signal format, scope, and cursor position before changing your answer.

## Datapath deduction

### Instruction 3

Inspect the Execute-stage activity for Instruction 3 and compare it with the corresponding Writeback result.

**What values entered the ALU? Identify the signals you used.**

> Answer: 7 and c

**What operation best explains those inputs and the result? Show the calculation or logical relationship.**

> Answer: 7 + c = 13 so ADD 

### Instruction 4

**What Execute-stage evidence supports your interpretation of Instruction 4?**

> Answer: 13 - 4 = f so SUB

### Instruction 5

**What Execute-stage evidence supports your interpretation of Instruction 5?**

> Answer: 7 and f and alu_out is f and WB_ex_out is f so OR

## Reading the waveform yourself

These questions require you to inspect your own waveform.

**1. What cycle does Instruction 1 reach Writeback? What cycle does Instruction 2 reach Writeback?**

> Instruction 1: 5
>
> Instruction 2: 9

**2. How many cycles apart are consecutive Writeback events? What in the program accounts for that spacing?**

> Answer: 9-5 = 4 The NOP's account for that spacing

## Reconstructed instruction sequence

Write your best-supported assembly interpretation. Include the destination register and the source register or immediate for each instruction.

```assembly
// 1. li x9, 0x7
// 2. li x10, 0xc
// 3. add x11, x9, x10
// 4. sub x12, x11, 0x4
// 5. or x13, x9, x12
```

## Evidence and confidence

Which signals gave you the strongest evidence? Where are you least certain, and what additional signal or observation would help you decide?

> Answer: The strongest evidence came from WB_write_en, WB_rd_addr, and WB_ex_out. I am most certain in 1 and 2 while I am least certain in 3, 4, 5 although I am certain about their behavior. I would be more certain if I had more tests.
