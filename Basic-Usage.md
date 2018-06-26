**VSim** is a simple RISC-V assembler and runtime simulator inspired by _SPIM_, after it has been installed, you can get familiar with the CLI opening a terminal and putting the following: `vsim -h`, that will display something like:

<p align="center">
  <a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_1.png?token=APNO8oORDfFglB-QIyss2VnrJZsXJephks5bOtGcwA%3D%3D">
  <img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_1.png?token=APNO8oORDfFglB-QIyss2VnrJZsXJephks5bOtGcwA%3D%3D" alt="vsim help command" width="70%">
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

Now we can try a real example, the legendary [fibonacci](https://raw.githubusercontent.com/andrescv/VSim/master/examples/fibonacci.s?token=APNO8juUT_ADX5FllGm2RSzcSJSvGsiKks5bOtn9wA%3D%3D) program. To test it enter the following in the terminal: `vsim fibonacci.s` and the expected output will be:

<p align="center">
<a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_2.png?token=APNO8kDjjVM6aEmixsW4DNQjVScg8wazks5bOtuQwA%3D%3D">
<img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_2.png?token=APNO8kDjjVM6aEmixsW4DNQjVScg8wazks5bOtuQwA%3D%3D" alt="fibonacci result 1" width="70%">
</a>
</p>

because this program is using the `read int` environmental call, the program asks you to enter a number, you can enter for example the number 9 and the result will be:

<p align="center">
<a href="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_3.png?token=APNO8rg4qDaO4zU19rgQocv9G6-PuSc2ks5bOtwnwA%3D%3D">
<img src="https://raw.githubusercontent.com/andrescv/VSim/master/assets/usage_3.png?token=APNO8rg4qDaO4zU19rgQocv9G6-PuSc2ks5bOtwnwA%3D%3D" alt="fibonacci result 2" width="70%">
</a>
</p>

And that is the basic usage of the **VSim** simulator, you can also assemble and simulate several files at the same time, the only restriction is that you always have to define a global `main` label, even if it is a single file as this tells VSim where to start the simulation.

Now you can try different flags, for example the `-debug` to start the debugger.

### Additional links

* [The RISC-V Reader](http://riscbook.com) [David Patterson, Andrew Waterman, 1st edition]
* [VSim Debugger](#)
* [VSim Supported Instructions](https://github.com/andrescv/VSim/wiki/Supported-Instructions)
* [VSim Supported Pseudoinstructions](https://github.com/andrescv/VSim/wiki/Pseudoinstructions)
* [VSim Supported Ecalls](https://github.com/andrescv/VSim/wiki/Environmental-Calls)
* [VSim Supported Assembler Directives](https://github.com/andrescv/VSim/wiki/Directives)