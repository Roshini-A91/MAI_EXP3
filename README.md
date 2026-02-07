# INVERSE-OF-A-MATRIX
## Name: Roshini A
## Register Number: 212224230233
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 :
Read the given square matrix. 
### Step 2:
Augment the matrix with the identity matrix of the same order. 
### Step 3:
Apply row operations to convert the given matrix into the identity matrix.
### Step 4:
The transformed identity matrix becomes the inverse of the given matrix.
## Program:
```
import numpy as np
A = np.array([[1, 0, 3],
              [-1, 2, -2],
              [2, 3, -1]])
B = np.linalg.inv(A)
print(B)
```
## Output:
<img width="1318" height="315" alt="image" src="https://github.com/user-attachments/assets/9b1baf2b-221a-4c81-931d-efdee4abfcd9" />

## Result:
Thus the inverse of given matrix is successfully solved using python program
