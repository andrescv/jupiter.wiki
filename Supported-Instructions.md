**VSim** supports most of the _RV32IMF_ standard. **_Control and Status Register instructions are not currently supported_**. You can find a list of all the **75** supported instructions below.

RV32I Format [**R**]

| Mnemonic |        Usage       |
|:--------:|:------------------:|
|    sll   |  sll rd, rs1, rs2  |
|    srl   |  srl rd, rs1, rs2  |
|    sra   |  sra rd, rs1, rs2  |
|    add   |  add rd, rs1, rs2  |
|    sub   |  sub rd, rs1, rs2  |
|    xor   |  xor rd, rs1, rs2  |
|    or    |   or rd, rs1, rs2  |
|    and   |  and rd, rs1, rs2  |
|    slt   |  slt rd, rs1, rs2  |
|   sltiu  | sltiu rd, rs1, rs2 |

RV32I Format [**I**]

| Mnemonic |        Usage        |
|:--------:|:-------------------:|
|   slli   | slli rd, rs1, shamt |
|   srli   | srli rd, rs1, shamt |
|    sra   |  sra rd, rs1, shamt |
|   addi   |  addi rd, rs1, imm  |
|   xori   |  xori rd, rs1, imm  |
|    ori   |   ori rd, rs1, imm  |
|   andi   |  andi rd, rs1, imm  |
|   slti   |  slti rd, rs1, imm  |
|   sltiu  |  sltiu rd, rs1, imm |
|   jalr   |  jalr rd, rs1, imm  |
|   fence  |        fence        |
|  fence.i |       fence.i       |
|   ecall  |        ecall        |
|  ebreak  |        ebreak       |
|    lb    |  lb rd, offset(rs1) |
|    lbu   | lbu rd, offset(rs1) |
|    lh    |  lh rd, offset(rs1) |
|    lhu   | lhu rd, offset(rs1) |
|    lw    |  lw rd, offset(rs1) |

RV32I Format [**S**]

| Mnemonic |        Usage        |
|:--------:|:-------------------:|
|    sb    | sb rs2, offset(rs1) |
|    sh    | sh rs2, offset(rs1) |
|    sw    | sw rs2, offset(rs1) |

RV32I Format [**B**]

| Mnemonic |         Usage         |
|:--------:|:---------------------:|
|    beq   |  beq rs1, rs2, offset |
|    bne   |  bne rs1, rs2, offset |
|    blt   |  blt rs1, rs2, offset |
|    bge   |  bge rs1, rs2, offset |
|   bltu   | bltu rs1, rs2, offset |
|   bgeu   | bgeu rs1, rs2, offset |

RV32I Format [**U**]

| Mnemonic |     Usage     |
|:--------:|:-------------:|
|    lui   |  lui rd, imm  |
|   auipc  | auipc rd, imm |

RV32I Format [**J**]

| Mnemonic |      Usage     |
|:--------:|:--------------:|
|    jal   | jal rd, target |

RV32M Format [**R**]

| Mnemonic |        Usage        |
|:--------:|:-------------------:|
|    mul   |   mul rd, rs1, rs2  |
|   mulh   |  mulh rd, rs1, rs2  |
|  mulhsu  | mulhsu rd, rs1, rs2 |
|   mulhu  |  mulhu rd, rs1, rs2 |
|    div   |   div rd, rs1, rs2  |
|   divu   |  divu rd, rs1, rs2  |
|    rem   |   rem rd, rs1, rs2  |
|   remu   |  remu rd, rs1, rs2  |

RV32F Format [**R**]

|  Mnemonic |           Usage          |
|:---------:|:------------------------:|
|  fmv.w.x  |     fmv.w.x frd, rs1     |
|  fmv.x.w  |     fmv.x.w rd, frs1     |
|  fcvt.s.w |     fcvt.s.w frd, rs1    |
| fcvt.s.wu |    fcvt.s.wu frd, rs1    |
|  fcvt.w.s |     fcvt.w.s rd, frs1    |
| fcvt.wu.s |    fcvt.wu.s rd, frs1    |
|   fadd.s  |  fadd.s frd, frs1, frs1  |
|   fsub.s  |  fsub.s frd, frs1, frs2  |
|   fmul.s  |  fmul.s frd, frs1, frs2  |
|   fdiv.s  |  fdiv.s frd, frs1, frs2  |
|  fsqrt.s  |     fsqrt.s frd, frs1    |
|  fsgnj.s  |  fsgnj.s frd, frs1, frs2 |
|  fsgnjn.s | fsgnjn.s frd, frs1, frs2 |
|  fsgnjx.s | fsgnjx.s frd, frs1, frs2 |
|   fmin.s  |  fmin.s frd, frs1, frs2  |
|   fmax.s  |  fmax.s frd, frs1, frs2  |
|   feq.s   |   feq.s rd, frs1, frs2   |
|   flt.s   |   flt.s rd, frs1, frs2   |
|   fle.s   |   fle.s rd, frs1, frs2   |
|  fclass.s |     fclass.s rd, frs1    |

RV32F Format [**R4**]

| Mnemonic |              Usage             |
|:--------:|:------------------------------:|
|  fmadd.s |  fmadd.s frd, frs1, frs2, frs3 |
|  fmsub.s |  fmsub.s frd, frs1, frs2, frs3 |
| fnmsub.s | fnmsub.s frd, frs1, frs2, frs3 |
| fnmadd.s | fnmadd.s frd, frs1, frs2, frs3 |

RV32F Format [**I**]

| Mnemonic |       Usage       |
|:--------:|:-----------------:|
|    flw   | flw frd, rs1, imm |

RV32F Format [**S**]

| Mnemonic |        Usage       |
|:--------:|:------------------:|
|    fsw   | fsw frs2, rs1, imm |