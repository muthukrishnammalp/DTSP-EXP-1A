# DISCRETE-FOURIER-TRANSFORM-
# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```
clc;
clear;
clf();

xn = [1 2 3 4 4 3 2 1];
N = length(xn);
n1 = 0:N-1;

// Input sequence
subplot(3,1,1);
plot2d3(n1,xn);
xlabel('Time n');
ylabel('Amplitude xn');
title('Input Sequence');

// Direct DFT
j = sqrt(-1);
Xk = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        Xk(k+1) = Xk(k+1) + xn(n+1)*exp((-j*2*%pi*k*n)/N);
    end
end

Xk = clean(Xk);
disp('DFT Output');
disp(Xk);

// FFT
Xfft = fft(xn,-1);
disp('FFT Output');
disp(clean(Xfft));

// Magnitude spectrum
K1 = 0:N-1;
magnitude = abs(Xk);

subplot(3,1,2);
plot2d3(K1,magnitude);
xlabel('Frequency bin k');
ylabel('Magnitude');
title('Magnitude Spectrum');

// Phase spectrum
phase = zeros(1,N);
idx = find(magnitude > 0);
phase(idx) = atan(imag(Xk(idx)),real(Xk(idx)));

subplot(3,1,3);
plot2d3(K1,phase);
xlabel('Frequency bin k');
ylabel('Phase (radians)');
title('Phase Spectrum');
```

# OUTPUT: 
<img width="1916" height="1192" alt="image" src="https://github.com/user-attachments/assets/60d51e77-f561-4998-bd6e-c336a49e42bf" />


# RESULT: 
Thus, the Discrete Fourier Transform and Fast Fourier Transform of the given sequence was obtained and its magnitude and phase spectrum were plotted.
