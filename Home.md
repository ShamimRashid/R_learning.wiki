#  3.2.4 Exercises
## 1. Run ggplot(data = mpg). What do you see?
https://github.com/ShamimRashid/R_learning/issues/1#issue-520508870

## 2. How many rows are in mpg? How many columns?
Rows= 234
Columns= 11
## 3. What does the drv variable describe? Read the help for ?mpg to find out

## 4. Make a scatterplot of hwy vs cyl
https://github.com/ShamimRashid/R_learning/issues/2#issue-520509529
## 5. What happens if you make a scatterplot of class vs drv? Why is the plot not useful?

https://github.com/ShamimRashid/R_learning/issues/3#issue-520509769

# 3.3.1 Exercises
What’s gone wrong with this code? Why are the points not blue?

ggplot(data = mpg) + 
  geom_point(mapping = aes(x = displ, y = hwy, color = "blue"))
