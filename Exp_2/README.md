# EXPERIMENT 2: EEG Frequency Band Analysis

## AIM:
To analyse EEG frequency content and calculate the power in standard EEG bands.

## INPUT:
One EEG channel and its sampling frequency. Example: eeg_sample.mat containing eeg and fs = 256 
Hz.

## INPUT FILE/PARAMETERS:
File name/model:eeg_sample.mat

## THEORY/PRINCIPLE:
EEG can be analysed in the frequency domain using power spectral density. The spectrum is divided 
into delta, theta, alpha, beta and gamma teaching bands, and numerical integration of PSD 
estimates the power in each band.

## PROCESSSING FLOWCHART:
<img width="636" height="173" alt="image" src="https://github.com/user-attachments/assets/cbd2194c-07f2-4b76-ab3c-283772d57c66" />


## PROCEDURE:
1.  Load the EEG channel.
2.  Remove trend from the signal.
3.  Estimate PSD using Welch's method
4.  Define the five frequency bands.
5.  Integrate PSD inside each band.
6.  Plot absolute and relative band power.
7.  Identify the dominant band.

## OBSERVATIONS:
1. Input file = eeg_sample.mat
2. Sampling frequency = 256.00 Hz
3. Signal duration = 30.00 seconds
4. Number of samples = 7680
5. PSD segments averaged = 14

OUTPUT:
## FIGURE 1 - RAW EEG SIGNAL
<img width="557" height="437" alt="image" src="https://github.com/user-attachments/assets/2bbfcdf2-ac8e-4cd3-80a9-c5a5edea8500" />


## FIGURE 2 - DETRENDED EEG
<img width="576" height="397" alt="image" src="https://github.com/user-attachments/assets/80d3072c-f76b-498c-ba1c-2a8fdfdf1ad5" />


## FIGURE 3 - EEG POWER SPECTRAL DENSITY
<img width="776" height="633" alt="EXP2_FIG3" src="https://github.com/user-attachments/assets/a93cd617-bbdf-4011-9597-d4040c4c6f12" />

## FIGURE 4 - ABSOLUTE EEG BAND POWER
<img width="766" height="633" alt="EXP2_FIG4" src="https://github.com/user-attachments/assets/8c5efcdd-7d7d-4c5d-84f1-cfc83b0f4158" />

## FIGURE 5 - RELATIVE EEG BAND POWER
<img width="743" height="633" alt="EXP2_FIG5" src="https://github.com/user-attachments/assets/c75fe907-db5a-4470-98ec-249b5bfb3d24" />

## RESULT:
The experiment was successfully performed using MATLAB to analyse EEG frequency bands, calculate their absolute and relative power, and identify the dominant frequency band.
