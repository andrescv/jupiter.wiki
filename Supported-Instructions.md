RV32I Format [**R**]

| Mnemonic |        Usage       |                        Description                        |
|:--------:|:------------------:|:---------------------------------------------------------:|
|    sll   |  sll rd, rs1, rs2  |               x[rd] = x[rs1] << x[rs2][4:0]               |
|    srl   |  srl rd, rs1, rs2  |    x[rd] = x[rs1] >>> x[rs2][4:0] (logical shift right)   |
|    sra   |  sra rd, rs1, rs2  |   x[rd] = x[rs1] >> x[rs2][4:0] (arithmetic shift right)  |
|    add   |  add rd, rs1, rs2  |       x[rd] = x[rs1] + x[rs2] (overflow is ignored)       |
|    sub   |  sub rd, rs1, rs2  |       x[rd] = x[rs1] - x[rs2] (overflow is ignored)       |
|    xor   |  xor rd, rs1, rs2  |                  x[rd] = x[rs1] ^ x[rs2]                  |
|    or    |   or rd, rs1, rs2  |                  x[rd] = x[rs1] | x[rs2]                  |
|    and   |  and rd, rs1, rs2  |                  x[rd] = x[rs1] & x[rs2]                  |
|    slt   |  slt rd, rs1, rs2  |  x[rd] = 1 if x[rs1] < x[rs2] else 0  (signed comparison) |
|   sltiu  | sltiu rd, rs1, rs2 | x[rd] = 1 if x[rs1] < x[rs2] else 0 (unsigned comparison) |

RV32I Format [**I**]