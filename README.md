# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:

. Norm of a Matrix
Step 1. Import the NumPy and OS libraries.

Step 2. Set the OpenBLAS threads to 1.

Step 3. Get the matrix input from the user using input().

Step 4. Convert the input matrix into a NumPy array using np.array().

Step 5. Calculate the 1-Norm of the matrix using np.linalg.norm(mat, 1).

Step 6. Format the calculated result to two decimal places using "{:.2f}".format(ans).

Step 7. Display the final result using print().

2. Norm of a Matrix
   
Step 1. Import the OS library.

Step 2. Set the OpenBLAS threads to 1.

Step 3. Import the NumPy library.

Step 4. Get the matrix input from the user using input().

Step 5. Convert the input into a NumPy array using np.array().

Step 6. Calculate the L2-Norm using np.linalg.norm(mat, 2).

Step 7. Format the result to two decimal places using "{:.2f}".format(ans).

Step 8. Display the result using print().

3. Infinity Norm of a Matrix

Step 1. Import the OS library.

Step 2. Set the OpenBLAS threads to 1.

Step 3. Import the NumPy library.

Step 4. Get the matrix input from the user using input().

Step 5. Convert the input into a NumPy array using np.array().

Step 6. Calculate the Infinity Norm using np.linalg.norm(mat, np.inf).

Step 7. Format the result to two decimal places using "{:.2f}".format(ans).

Step 8. Display the result using print().

## Program:
```Python
# Register No:
# Developed By:
# 1-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norml=np.linalg.norm(A,1)
norm="{:.2f}".format(norml)
print(norm)

# 2-Norm of a Matrix
'''
Program to find 2-norm of a matrix.
Developed by: K Harithra
RegisterNumber: 26012954
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norml=np.linalg.norm(A,2)
norm="{:.2f}".format(norml)
print (norm)

# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norml=np.linalg.norm(A,np.inf)
norm="{:.2f}".format(norml)
print(norm)
```
## Output:
 ### 1-Norm of a Matrix 
 <img width="1126" height="562" alt="Screenshot 2026-11-29 094404" src="https://github.com/user-attachments/assets/f3a3046d-0459-48e1-907c-e2f2300915db" />
 <img width="878" height="272" alt="Screenshot 2026-11-29 094416" src="https://github.com/user-attachments/assets/8177be76-2ce0-4a0f-8c95-ecca4ff83a29" />



### 2-Norm of a Matrix
<img width="1015" height="742" alt="Screenshot 2026-11-29 094500" src="https://github.com/user-attachments/assets/b040e7e6-36fd-4270-ba78-78ba7238ede9" />
<img width="1068" height="347" alt="Screenshot 2026-11-29 094512" src="https://github.com/user-attachments/assets/75471795-e6b3-494d-bb33-785bcc017265" />


### Infinity Norm of a Matrix
<img width="1022" height="552" alt="Screenshot 2026-11-29 094609" src="https://github.com/user-attachments/assets/5a3504a1-8a40-4779-ad21-456ff0d81fd1" />
<img width="761" height="322" alt="Screenshot 2026-11-29 094623" src="https://github.com/user-attachments/assets/4e330ffa-fdf1-4905-878a-c72c98c9718f" />



## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
