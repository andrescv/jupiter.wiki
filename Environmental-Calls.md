**VSim** currently supports a total of 11 environmental calls. To use an environmental call, load the ecall `code` into register `a0` and load any arguments into `a1` - `a7` or `fa0`-`fa7` registers. 

The following table lists all the currently supported ecalls:

|    Service   | Code |        Arguments        |                            Description                           |
|:------------:|:----:|:-----------------------:|:----------------------------------------------------------------:|
|   print int  |   1  |       a1 = integer      |                   prints integer in register a1                  |
|  print float |   2  |       f12 = float       |                   prints float in register f12                   |
| print string |   4  |   a1 = string address   |     prints the null-terminated string whose address is in a1     |
|   read int   |   5  |                         |      reads an integer from stdin and stores the result in a0     |
|  read float  |   6  |                         |       reads a float from stdin and stores the result in f0       |
|  read string |   8  | a1 = buffer a2 = length | reads a string from stdin and stores the result at address in a1 |
|     sbrk     |   9  |   a1 = number of bytes  |  allocates a1 bytes on the heap, returns pointer to start in a0  |
|     exit     |  10  |                         |               ends the program with status code 0                |
|  print char  |  11  |        a1 = char        |                    prints chars in register a1                   |
|   read char  |  12  |                         |        reads a char from stdin and stores the result in a0       |
|     exit2    |  17  |     a1 = status code    |              ends the program with status code in a1             |

A couple of examples:

```assembler
# prints 255 integer to stdout
li a0, 1
li a1, 255
ecall

# prints 3.1416 float to stdout
.data
  PI: .float 3.1416
.text
  flw f12, PI, t0
  li a0, 2
  ecall

# ends a program
li a0, 10
ecall
```