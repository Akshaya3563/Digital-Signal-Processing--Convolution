# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
```
%Name: Akshaya N   Reg No:212223050003
clear all;
close all;
clc;

% INPUT SEQUENCE
a = input('enter the starting of x(n): ');
x = input('enter the x(n) sequence: ');

n_a = a : length(x)+a-1;

figure(1);
stem(n_a,x);
xlabel('time');

ylabel('amplitude');
title('input sequence');

% IMPULSE SEQUENCE
b = input('enter the starting of h(n): ');
y = input('enter the h(n) sequence: ');

m = b : length(y)+b-1;

figure(2);
stem(m,y);
xlabel('time');
ylabel('amplitude');
title('impulse response');
% {2,-1,4,9,-3}*{3,-4,1,1,-2.3,5}
% LINEAR CONVOLUTION
z = conv(x,y);

n1 = a+b : length(z)+a+b-1;

figure(3); 
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');
```

## OUTPUT:
<img width="1600" height="860" alt="image" src="https://github.com/user-attachments/assets/dae02b17-d9a6-46f3-8adf-8fdddd4c7d28" />

<img width="1600" height="876" alt="image" src="https://github.com/user-attachments/assets/ec363805-c4a0-46eb-8183-71a6e78f8669" />

<img width="1600" height="868" alt="image" src="https://github.com/user-attachments/assets/03df5348-b3a8-49ac-977f-49af85e35757" />


## RESULT:

