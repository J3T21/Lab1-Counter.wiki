### Task 1 ### 

![](https://user-images.githubusercontent.com/116262930/197181994-c45e0134-eb4d-4efc-a079-585e8a31bd4f.png)
Counts on positive edge if en is 1 and is synchronously reset (on next pos edge) to 0 if rst is 1.
In line 13 the value of enable is added to the count value. The syntax means that a binary value with width 8-1=7 is created and the enable value is joined onto the end resulting in 00000001 + Count if enable is 1 and reset is low.
![](https://github.com/J3T21/Lab1-Counter/blob/master/images/counter_inners.jpg)
Testbench![](https://github.com/J3T21/Lab1-Counter/blob/master/images/counter_tb.jpg)
## Challenges
### 1. modify testbench to stop counting for 3 cycles when 0x9: this requires the enable to be set to 0 once the value of 0x9 is reached and then set to 1 after 3 cycles. This is how I implemented this in the C++ testbench
![image](https://user-images.githubusercontent.com/116262930/197187191-7bbd5ffd-c462-4b90-8591-44e29e81b1ff.png)
This adds a condition that in between the 13th and 16th clock cycle the enable is set to 0 (this is when the counter is 0x9). It also delays the reset so the counter continues until the 20th clock cycle is reached (value = 0xD)
![](https://user-images.githubusercontent.com/116262930/197186836-8c7e8b87-3c97-4c88-b763-7e33bf230674.png)
2.Asynchronous reset









