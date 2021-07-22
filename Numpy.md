# Modules used 
1. [Matplotlib](https://matplotlib.org/stable/contents.html)
2. [Pandas](https://pandas.pydata.org/docs/user_guide/index.html#user-guide)
3. [Numpy](https://numpy.org/devdocs/user/index.html)
4. [Seaborn](https://seaborn.pydata.org/tutorial.html#)
***
# Numpy 
`Numpy is a Linear Algebra library for python, used for complex calculations and working with arrays.`

**arrays**: Arrays are of 2 types : Vectors and matrices

**Vectors**: Vectors are 1 dimension arrays where we can only notice columns and not rows.

**Matrices**: Matrices are 2 dimension arrays where we can notice both columns and rows (*Notice*: a matrix can only have 1 row and 1 column).
 
### Examples:
1.Converting list into numpy arrays
```py
import numpy as np
sample_list = [1,2,3]
np.array(sample_list)
```
2.Creating evenly spaced values
```py
np.arange(0,10)
```
3.Creating zeros and ones
```py
np.zeros(3)
np.zeros((4,4))
np.ones(3)
np.ones((4,4))
```
4.Creating evenly spaced numbers over a specified interval
```py
np.linspace(0,10,3)
```
5.Creating an indentity matrix
```py
np.eye(4)
```
6.Creating random samples
```py
np.random.rand(2)
np.random.randn(2)
np.random.randint(1,100)
np.random.randint(1,100,(4,4))
```
7.Some useful methods 
```py
arr = np.arange(25) 
arr.reshape(5,5) #reshape
arr.min() #min gives the minimum value in the array
arr.max() #max gives the maximum value in the array
arr.argmax() #argmax gives the index of the maximum value in the array
arr.argmin() #argmin gives the index of the minimum value in the array
arr.shape #shape returns the shape of the array
```
8.Some operators and array functions 
```py
arr = np.arange(5)
np.sqrt(arr) #taking square root 
np.exp(arr) #calculating exponential (e^)
np.sin(arr) #sine function
np.log(arr) #taking logarithm 
```

***





