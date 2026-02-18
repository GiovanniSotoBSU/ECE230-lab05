# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name 
Giovanni Soto, Dylan Owen

## Lab Summary
We implemented two submodules into top module using wire to connect the output of the first into the input of the second.

## Lab Questions

### 1 - Explain the role of the Top Level file.
The top level file determines the output of the circuit by joining the other two files

### 2 - Explain the function of the Constraints file.
The contraint file will connect inputs to physical components onto the board. For example, which switch and led variables are connected to the switches and leds on the board.


### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
The maxterm for circuit A and minterm for B provided the most efficient formula using K-maps, so i would have used them.

