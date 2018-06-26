**VSim** supports the following assembler directives:

| Directive |           Arguments          |                           Description                          |
|:---------:|:----------------------------:|:--------------------------------------------------------------:|
|   .zero   |           expr > 0           |                           zero bytes                           |
|  .asciiz  |           "string"           |         emit null terminated string alias for (.string)        |
|  .string  |           "string"           |                   emit null terminated string                  |
|   .byte   |        expr [, expr]*        |                   8-bit comma separated words                  |
|   .half   |        expr [, expr]*        |                  16-bit comma separated words                  |
|   .word   |        expr [, expr]*        |                  32-bit comma separated words                  |
|   .float  |       float [, float]*       |          comma separated single-precision float values         |
|   .align  |           [0, 1, 2]          |                       align to power of 2                      |
|  .balign  |          integer > 0         |                           byte align                           |
|   .globl  |          symbol_name         |        emit symbol_name to symbol table (scope GLOBAL)         |
|  .section | [{.text,.data,.rodata,.bss}] | emit section (if not present, default .text) and make current  |
|   .text   |                              |      emit .text section (if not present) and make current      |
|   .data   |                              |      emit .data section (if not present) and make current      |
|  .rodata  |                              |     emit .rodata section (if not present) and make current     |
|    .bss   |                              |      emit .bss section (if not present) and make current       |

Where `expr` follows the next BNF grammar

```
expr  ::= expr + expr
       |  expr - expr
       |  expr * expr
       |  expr / expr
       |  expr % expr
       |  expr << expr
       |  expr >>> expr
       |  expr >> expr
       |  expr & expr
       |  expr | expr
       |  expr ^ expr
       |  (expr)
       | -expr
       | +expr
       | ~expr
       | Const
       ;

Const ::= <integer>
       |  <character>
       ;
```
