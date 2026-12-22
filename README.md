# DISCRETE-FOURIER-TRANSFORM-
# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
// DISCRETE FOURIER TRANSFORM 
```
clc;
clear;
clf;

// Input sequences
x = [2 1 2 1];
h = [1 2 3 4];

M = length(x);
K = length(h);
L = M + K - 1;
N = max(M, K);

// Linear Convolution
yl = zeros(1, L);

for i = 1:M
    for j = 1:K
        yl(i+j-1) = yl(i+j-1) + x(i)*h(j);
    end
end

// Circular Convolution
yc = zeros(1, N);

for i = 1:M
    for j = 1:K
        k = modulo(i+j-2, N) + 1;
        yc(k) = yc(k) + x(i)*h(j);
    end
end

// Display output
disp("Linear Convolution");
disp(yl);

disp("Circular Convolution");
disp(yc);

// Input Signal
subplot(2,2,1);
plot2d3(0:M-1, x, 2);
xtitle("Input Signal x(n)", "n", "Amplitude");

// Impulse Response
subplot(2,2,2);
plot2d3(0:K-1, h, 2);
xtitle("Impulse Response h(n)", "n", "Amplitude");

// Linear Convolution
subplot(2,2,3);
plot2d3(0:L-1, yl, 5);
xtitle("Linear Convolution", "n", "Amplitude");

// Circular Convolution
subplot(2,2,4);
plot2d3(0:N-1, yc, 5);
xtitle("Circular Convolution", "n", "Amplitude");

```

# OUTPUT: 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/45170791-a027-4ea2-9272-074f58795ab9" />


# RESULT: 
Thus, the linear and circular convolutions of the given discrete-time sequences were calculated, and their corresponding output waveforms were plotted and verified numerically.
- Linear convolution: {2, 5, 10, 16, 12, 11, 4}
- Circular convolution: {14, 16, 14, 16}
