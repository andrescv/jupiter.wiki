**VSim** is a simple RISC-V assembler and runtime simulator, after it has been installed, you can get familiar with the CLI opening a terminal and putting the following: `vsim -h` and that will display something like:

<p align="center">
  <a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_1.png?token=APNO8oORDfFglB-QIyss2VnrJZsXJephks5bOtGcwA%3D%3D">
  <img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_1.png?token=APNO8oORDfFglB-QIyss2VnrJZsXJephks5bOtGcwA%3D%3D" alt="vsim help command" width="50%">
  </a>
</p>

As you can see there are some flags that you can pass to the simulator, for example `-h` was the one that was used previously. Here is a table with the available simulator flags:

|   Flag   |                   Description                  |
|:--------:|:----------------------------------------------:|
|    -h    |         show this help message and exit        |
|   -bare  | bare machine (no pseudoinstructions, i.e. TAL) |
|  -quiet  |         do not print warnings (if any)         |
| -nocolor |    do not colorize output [only on linux :(]   |
|  -debug  |                 start debugger                 |

Now we can try a real example, the legendary [fibonacci](https://raw.githubusercontent.com/andrescv/VSim/master/examples/fibonacci.s?token=APNO8juUT_ADX5FllGm2RSzcSJSvGsiKks5bOtn9wA%3D%3D) program. To test it enter the following in the terminal `vsim fibonacci.s` and the expected output will be:

<p align="center">
<a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_2.png?token=APNO8kDjjVM6aEmixsW4DNQjVScg8wazks5bOtuQwA%3D%3D">
<img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_2.png?token=APNO8kDjjVM6aEmixsW4DNQjVScg8wazks5bOtuQwA%3D%3D" alt="fibonacci result 1" width="60%">
</a>
</p>

enter for example 9 and the result will be:

<p align="center">
<a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_3.png?token=APNO8rg4qDaO4zU19rgQocv9G6-PuSc2ks5bOtwnwA%3D%3D">
<img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_3.png?token=APNO8rg4qDaO4zU19rgQocv9G6-PuSc2ks5bOtwnwA%3D%3D" alt="fibonacci result 2" width="60%">
</a>
</p>

And that is the basic usage of **VSim** simulator, you can also assemble and simulate several files at the same time, the only restriction is that you always have to define a global main label even if it is a single file as this tells VSim where to start the simulation...