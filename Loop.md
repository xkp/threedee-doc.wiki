## Reference

![reference](https://i.imgur.com/oSst7sS.png)   

1. maximum number of iterations

## Introduction

The loop instruction introduces to threedee the concept of recursion. Although it is rarely used, it provides the only mechanism to act over geometry that was created in the same instruction. This is achieved using a "loop function" connected to the loop output of the instruction, this function will be called repeatedly with either the original input of the instruction or the result of the previous iteration of the loop function. 

The loop function will have 2 outputs: the regular output and a second one called "loop". All geometry going through the regular output will be accumulated and returned by the loop instruction output whereas the results going through the "loop" output will be used as input for the next iteration. 

The instruction will complete when the loop function returns no results or when the maximum number of iterations ([1](#reference)) is reached.

For more information, see our official lessons: https://www.youtube.com/watch?v=JvVINq_lou4&ab_channel=ThreedeeInc