**VSim** supports a total of 11 environmental calls. To use an environmental call, load the ecall code into register `a0` and load any arguments into `a1` - `a7` registers. 

|    Service   |   Code  |         Arguments        |    Result    |                            Description                           |
|:------------:|:-------:|:------------------------:|:------------:|:----------------------------------------------------------------:|
|   print int  |  a0 = 1 |       a1 = integer       |              |                   prints integer in register a1                  |
|  print float |  a0 = 2 |        f12 = float       |              |                   prints float in register f12                   |
| print string |  a0 = 4 |    a1 = string address   |              |     prints the null-terminated string whose address is in a1     |
|   read int   |  a0 = 5 |                          | a0 = integer |      reads an integer from stdin and stores the result in a0     |
|  read float  |  a0 = 6 |                          |  f0 = float  |       reads a float from stdin and stores the result in f0       |
|  read string |  a0 = 8 | a1 = buffer, a2 = length |              | reads a string from stdin and stores the result at address in a1 |
|     sbrk     |  a0 = 9 |   a1 = number of bytes   | a0 = address |  allocates a1 bytes on the heap, returns pointer to start in a0  |
|     exit     | a0 = 10 |                          |              |               ends the program with status code 0                |
|  print char  | a0 = 11 |         a1 = char        |              |                    prints chars in register a1                   |
|   read char  | a0 = 12 |                          |   a0 = char  |        reads a char from stdin and stores the result in a0       |
|     exit2    | a0 = 17 |     a1 = status code     |              |              ends the program with status code in a1             |