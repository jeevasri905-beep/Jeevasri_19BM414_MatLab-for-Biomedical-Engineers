## EXPERIMENT 4: DICOM Image Analysis
## AIM
To read, visualize and quantitatively analyse a DICOM medical image using MATLAB.
## INPUT
A de-identified DICOM file such as sample_ct.dcm. Patient identifiers must not be copied into the report.
## INPUT FILE / PARAMETERS
File name / model:  sample_ct.dcm.
## THEORY / PRINCIPLE
DICOM stores image pixels together with acquisition and technical metadata. dicominfo reads the header and dicomread reads the image. For CT, rescale slope and intercept may be used to obtain physical CT values.
## PROCESSING FLOWCHART
<img width="1062" height="327" alt="image" src="https://github.com/user-attachments/assets/3d2a9337-b2f7-4ae8-be81-6fa7dbaa6b55" />

## PROCEDURE
1. Read DICOM metadata.
2. Display selected technical metadata.
3. Read the pixel array.
4. Display original and normalized images.
5. If applicable, convert CT values using rescale slope/intercept.
6. Apply an illustrative window.
7. Draw an ROI and calculate mean, standard deviation, minimum and maximum.

## OUTPUT
## OUTPUT
## FIGURE 1: Original Synthetic CT-Like Image
<img width="345" height="274" alt="image" src="https://github.com/user-attachments/assets/dfb3f485-6444-4c03-8a31-bcab2c6ff869" />

## FIGURE 2: Windowed Image
<img width="341" height="275" alt="image" src="https://github.com/user-attachments/assets/dad3bb3a-af88-436a-b82f-7b3e745029b7" />

## FIGURE 3: Selected Region of Intrest
<img width="345" height="274" alt="image" src="https://github.com/user-attachments/assets/4feef36e-6e80-44c5-8cba-07112c9d13e7" />

## FIGURE 4: Intensity Distribution Within ROI
<img width="372" height="300" alt="image" src="https://github.com/user-attachments/assets/8b831213-8aaa-44f2-8504-40b81474bbff" />

## RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
