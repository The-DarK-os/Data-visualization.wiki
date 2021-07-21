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
# Pandas
`Pandas is a module used to work with excel files and reading,writing,cleaning files and datas`

**Series**: A series is very similar to a Numpy array. series can have axis labels,meaning it can by indexed by a label which can hold any arbitrart Python Object

**DataFrame**: A Dataframe are one of those workhorse of pandas and are directly inspired by the R programming Language.Dataframes are more like to be a bunch of series objects put together to share the same index.

### Examples
1.Creating a series 
```py
import numpy as np
import pandas as pd 
labels = ["a","b","c"]
my_list = [10,20,30]
arr = np.array([10,20,30])
d = {"a":10,"b":20,"c":30}
pd.Series(data=my_list,index=labels)
pd.Series(d)
```
2.Creating a dataframe
```py
df = pd.DataFrame(np.random.randn(5,4),index = "A B C D E".split(),columns="W X Y Z".split())
```
3.Functions and attributes with dataframes 
```py
df["new"] = df["W"] + df["X"]
df.drop("new",axis=1,inplace=True)
df.loc["A"]
df.iloc[2]
country = "NW IN OR CO WY".split()
df["Country"] = country
df.set_index("Country",inplace=True)
```
4.Working with missing data 
```py
df = pd.DataFrame({'A':[1,2,np.nan],
                  'B':[5,np.nan,np.nan],
                  'C':[1,2,3]})
df.dropna() #drops null values 
df.dropna(axis=1) #drops null values (row wise)
df.fillna(value ="filled values") #fills null values 
```
5.Groupby

`The groupby method allows you to group rows of data together and call aggregate functions`
```py
data = {'Company':['GOOG','GOOG','MSFT','MSFT','FB','FB'],
       'Person':['Sam','Charlie','Amy','Vanessa','Carl','Sarah'],
       'Sales':[200,120,340,124,243,350]}
df = pd.DataFrame(data)
comp_group = df.groupby("Company")
comp_group.mean()
comp_group.std()
comp_group.min()
comp_group.max()
comp_group.count()
comp_group.describe()
```
6.Joining 2 dataframes together 

`There are 3 ways of combining Dataframes together.Merging,joining,concatenating`
```py
df1 = pd.DataFrame({'A': ['A0', 'A1', 'A2', 'A3'],
                        'B': ['B0', 'B1', 'B2', 'B3'],
                        'C': ['C0', 'C1', 'C2', 'C3'],
                        'D': ['D0', 'D1', 'D2', 'D3']},
                        index=[0, 1, 2, 3])

df2 = pd.DataFrame({'A': ['A4', 'A5', 'A6', 'A7'],
                        'B': ['B4', 'B5', 'B6', 'B7'],
                        'C': ['C4', 'C5', 'C6', 'C7'],
                        'D': ['D4', 'D5', 'D6', 'D7']},
                         index=[4, 5, 6, 7]) 

df3 = pd.DataFrame({'A': ['A8', 'A9', 'A10', 'A11'],
                        'B': ['B8', 'B9', 'B10', 'B11'],
                        'C': ['C8', 'C9', 'C10', 'C11'],
                        'D': ['D8', 'D9', 'D10', 'D11']},
                        index=[8, 9, 10, 11])

pd.concat([df1,df2,df3])
pd.merge(df1,df2,how="inner",on="A")
df1.join(df2)
```

***





