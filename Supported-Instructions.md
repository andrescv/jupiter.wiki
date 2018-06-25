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

***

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