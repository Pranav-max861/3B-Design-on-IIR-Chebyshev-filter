# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
clf;

wp = input("Enter the pass band frequency (Radians) = ");
ws = input("Enter the stop band frequency (Radians) = ");
ap = input("Enter the pass band attenuation (dB) = ");
as = input("Enter the stop band attenuation (dB) = ");
T  = input("Enter the Value of sampling Time = ");

omegap = (2 / T) * tan(wp / 2);
omegas = (2 / T) * tan(ws / 2);
disp(omegap, "omegap = ");
disp(omegas, "omegas = ");

num_N = acosh(sqrt((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1)));
den_N = acosh(omegas / omegap);
N = num_N / den_N;
disp(N, "N = ");

N = ceil(N);
disp(N, "Round off value of N = ");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N)));
disp(omegac, "omegac = ");

epsilon = sqrt(10^(0.1 * ap) - 1);
disp(epsilon, "Epsilon = ");

[pols, gain] = zpch1(N, epsilon, omegac);
disp(gain, "Gain");
disp(pols, "Poles");

s = poly(0, 's');
Hs = gain / real(poly(pols, 's'));
disp(Hs, "Analog Low Pass Chebyshev Filter Transfer Function");

z = poly(0, 'z');
Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1)));
disp(Hz, "Digital LPF Transfer Function H(Z) = ");

[Hw, w] = frmag(Hz, 512);
plot(2 * w, abs(Hw));
xgrid();
xtitle("Frequency Response of Chebyshev IIR LPF", "Normalized Digital Frequency w", "Magnitude");



# CALCULATIONS:
<img width="715" height="1280" alt="image" src="https://github.com/user-attachments/assets/f19fe8eb-6583-4fd1-89d5-fe81a1f21ac0" />
<img width="653" height="1280" alt="image" src="https://github.com/user-attachments/assets/e9fe92c7-9daf-408e-b195-6b7ba918ee33" />

# OUTPUT: 
<img width="1097" height="566" alt="{C937A3DF-A650-4392-BF88-8BE088E7D5F8}" src="https://github.com/user-attachments/assets/c1f9fee8-800a-4da4-b138-8a035bb5ef3f" />



# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
