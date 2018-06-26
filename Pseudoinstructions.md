**VSim** supports most of the pseudoinstructions of the RV32IMF standard. **_Control and Status Register pseudoinstructions are not currently supported_**. You can find a list of all the **34** supported pseudoinstructions below.

| Mnemonic |          Usage          |             Meaning             |
|:--------:|:-----------------------:|:-------------------------------:|
|    la    |      la rd, symbol      |           Load Address          |
| l{b|h|w} |   l{b|h|w} rd, symbol   |           Load Global           |
| s{b|h|w} | s{b|h|w} rd, symbol, rt |           Store Global          |
|    flw   |    flw rd, symbol, rt   |    Floating-point load global   |
|    fsw   |    fsw rd, symbol, rt   |   Floating-point store global   |
|    nop   |           nop           |           No operation          |
|    li    |        li rd, imm       |          Load immediate         |
|    mv    |        mv rd, rs        |          Copy register          |
|    not   |        not rd, rs       |         One's complement        |
|    neg   |        neg rd, rs       |         Two's complement        |
|   seqz   |       seqz rd, rs       |          Set if == zero         |
|   snez   |       snez rd, rs       |          Set if != zero         |
|   sltz   |       sltz rd, rs       |          Set if < zero          |
|   sgtz   |       sgtz rd, rs       |          Set if > zero          |
|   fmv.s  |      fmv.s frd, frs     |  Copy single-precision register |
|  fabs.s  |     fabs.s frd, frs     | Single-precision absolute value |
|  fneg.s  |     fneg.s frd, frs     |     Single-precision negate     |
|   beqz   |     beqz rs, offset     |        Branch if == zero        |
|   bnez   |     bnez rs, offset     |        Branch if != zero        |
|   blez   |     blez rs, offset     |        Branch if <= zero        |
|   bgez   |     bgez rs, offset     |        Branch if >= zero        |
|   bltz   |     bltz rs, offset     |         Branch if < zero        |
|   bgtz   |     bgtz rs, offset     |         Branch if > zero        |
|    bgt   |    bgt rs, rt, offset   |           Branch if >           |
|    ble   |    ble rs, rt, offset   |           Branch if <=          |
|   bgtu   |   bgtu rs, rt, offset   |      Branch if >, unsigned      |
|   bleu   |   bleu rs, rt, offset   |      Branch if <=, unsigned     |
|     j    |         j offset        |               Jump              |
|    jal   |        jal offset       |          Jump and link          |
|    jr    |          jr rs          |          Jump register          |
|   jalr   |         jalr rs         |      Jump and link register     |
|    ret   |           ret           |      return from subroutine     |
|   call   |       call offset       |     Call far-away subroutine    |
|   tail   |       tail offset       |  Tail call far-away subroutine  |