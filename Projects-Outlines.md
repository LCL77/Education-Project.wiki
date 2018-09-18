# Resources

# Things To Do With Data In Projects

1. Import panda as pd

1.Read data
new name = pd.read_csv('')

2.Print the first few rows
newname.head()

3.How many distinct data are there?
newname.column.unique()

4.How many distinct data are available?
num_column = len(column)
print(num_column)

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

# Functions List
1.max()
2.len() to get the length of the list

# Porfolio Subject Options