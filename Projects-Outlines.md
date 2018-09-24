# Resources
1. https://jeffknupp.com/blog/2014/02/04/starting-a-python-project-the-right-way/
2. https://github.com/pandas-dev/pandas/blob/master/doc/cheatsheet/Pandas_Cheat_Sheet.pdf 
3. https://chrisalbon.com/python/data_wrangling/pandas_list_unique_values_in_column/


# Things To Do With Data In Projects

1. Beautiful Soup is a Python library for pulling data out of HTML and XML files. 

1. Import panda as pd
2. import numpy as np


1.Read data
new name = pd.read_csv('')

2.Print the first few rows
newname.head()

3. find the mean median and mode standard deviation correlation coefficient using numpy

3.How many distinct data are there?
newname.column.unique()

4.How many distinct data are available?
num_column = len(column)
print(num_column)

5.Create a dataframe
https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html
The single bracket version gives a Pandas Series, the double bracket version gives a Pandas DataFrame.
cars['cars_per_cap']
cars[['cars_per_cap']]

5.Create a summary of average number of one column by another 
newname2 = newname.groupby('column1')['column2numeric'].mean()

6.Line Plot 
%matplotlib inline
import matplotlib.pyplot as plt
plt.plot(avg_borou)
plt.show()

7.To get two lines into the same plot 
If df1 and df2 are two DataFrames you can plot their data together like this:
ax = df1.plot(x="col_a", y="col_b",
              label="df1")
df2.plot(x="col_a", y="col_b",
         label="df2", ax=ax)
By capturing the ax object and giving it as an argument in the plot statement we get both lines in the same plot. The ax object can be used to further modify the plot. This is how you would add a label to the y-axis:
ax.set_ylabel("A label")

10.To change the color in a graph: 
Create a dictionary: dict = {
    'Asia':'red',
    'Europe':'green',
    'Africa':'blue',
    'Americas':'yellow',
    'Oceania':'black'}
c = col

11. adding labels to graphs
Before executing any of the below function you must first call the information:
xlab = 'GDP per Capita [in USD]'
ylab = 'Life Expectancy [in years]'
title = 'World Development in 2007'
Adding Axis Label
plt.xlabel(‘population’) 
plt.ylabel(‘years’) 
Using title function: 
plt.title(‘world population’) 
Editing the scale of each axis (Ticks): 
# Definition of tick_val and tick_lab
tick_val = [1000,10000,100000]
tick_lab = ['1k','10k','100k']
Y Axis - plt.yticks([0,2,4,6,8])
X Axis -plt.xticks([0,2,4,6,8])


# Functions List
1.max()
2.len() to get the length of the list
3. mean: np.mean
4. standard deviation: np.std

# Type of Visualizations Graphs
1. Scatterplot
use scatterplot for time and to see correlation
plt.scatter(x,y)
plt.show()

2. Line Plot

3. Histogram


# Porfolio Subject Options

Data project about how much data there education women’s health versus consuwmr etc 