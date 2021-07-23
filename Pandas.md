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
## DataFrame plotting types

```py
df.plot.area     
df.plot.barh     
df.plot.density  
df.plot.hist     
df.plot.line     
df.plot.scatter
df.plot.bar      
df.plot.box      
df.plot.hexbin   
df.plot.kde      
df.plot.pie
```
