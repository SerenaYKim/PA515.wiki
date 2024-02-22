## Import the dataset 

Open the last week's posit cloud project or download and import the [dataset](https://drive.google.com/file/d/1DrKDRuNjjQXFzzzO2sjTou8kGIl8eGs2/view?usp=sharing) we generated from last week. 

If you wish to download the dataframe you generated as a csv file, 

```
write.csv(merged_data, "merged_data.csv", row.names = FALSE)
```
And now you can export the file. 

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/01.png" width="360"></p>

When you print the names of the columns, 
```
column_names <- names(merged_data) 
print(column_names)
```

You should have the `merged_data` dataframe with the following categories: 

```
 [1] "FIPS"                                                                  
 [2] "EP_POV150"                                                             
 [3] "EP_UNEMP"                                                              
 [4] "EP_NOHSDP"                                                             
 [5] "Geography"                                                             
 [6] "Geographic Area Name"                                                  
[10] "ep_broadband"                                                          
[11] "ep_internet"      
```

## Left merging

We want to merge urban rural classification data with the existing dataset. Obtain the dataset from 

USDA's "Rural-Urban Continuum Codes": [Raw Data](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/)

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/02.png" width="360"></p>

```
merged_data <- merge(merged_data, ruralurbancodes2013, by = "FIPS", how = "left")
```

## Creating a Categorical Variable Based on a Continuous Variable

We want to compare the broadband access between metro and non-metro areas. So, let's create a binary variable indicating Metro and Nonmetro area. Based on the Description of variable RUCC_2013, the values from 1 to 3 RUCC_2013 are metro counties. To do this, we need the dplyr pacakge.

```
library(dplyr)
```
Now we can use the conditional statement, `ifelse()` function to differentiate metro and nonmetro counties. 

```
merged_data <- merged_data %>%
  mutate(Metro_Nonmetro = ifelse(RUCC_2013 %in% 1:3, "Metro", 
                                 ifelse(RUCC_2013 %in% 4:9, "Nonmetro", NA)))
```


## Bar graph 
I want to create a bar graph comparing the average of broadband access between metro and nonmetro counties. Install the `ggplot2` package for the data visualization.

```
install.packages("ggplot2")
library(ggplot2)
```

I want the urban-rural variable to be on the X axis and the broadband access variable to be on the Y axis.

```
ggplot(merged_data, aes(x = Metro_Nonmetro, y = ep_broadband)) +
  geom_bar(stat = "summary", fun = "mean", fill = "blue") +
  labs(x = "Metro/Nonmetro",
       y = "Average Proportion of HH with Broadband Access")
```
* The x is mapped to the "Metro_Nonmetro" variable, and the y aesthetic is mapped to the "ep_broadband" variable. This means that "Metro_Nonmetro" will be plotted on the x-axis, and "ep_broadband" will be plotted on the y-axis.
* `geom_bar(stat = "summary", fun = "mean", fill = "blue")`: This line adds a bar plot to the `ggplot` object using the `geom_bar()` function. The `stat = "summary"` argument tells `ggplot` to calculate summary statistics (in this case, the mean) of the `y` variable ("ep_broadband") within each category of the `x` variable ("Metro_Nonmetro"). The `fun = "mean"` argument specifies that the summary statistic to be calculated is the mean. The `fill = "blue"` argument sets the color of the bars to blue.

**Your turn. Use `RUCC_2013` instead and create the bar graph. **

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/03.png" width="360"></p>

## Histogram 

Now I want to see the distribution of a continuous variable, `ep_broadband`. Histogram is used for summarizing continuous data.

```
ggplot(merged_data, aes(x = ep_broadband)) +
  geom_histogram(binwidth = 0.05, fill = "brown", color = "black") +
  labs(title = "Histogram of Proportion of HH with Broadband Access",
       x = "Proportion of Households with Broadband Access (prop_broadband)",
       y = "Frequency")
```
* `geom_histogram(binwidth = 0.05, fill = "brown", color = "black")`: This line adds a histogram to the ggplot object using the 1geom_histogram()` function. The `binwidth = 0.05` argument specifies the width of the bins in the histogram. The `fill = "brown"` argument sets the fill color of the bars to brown, and the `color = "black"` argument sets the color of the borders of the bars to black.

**Now, you see the bins of the histogram is too small for the data. What can you do?**

## Scatter Plot and a linear best-fit line 

We already created a scatter plot last week, but let's use `ggplot2` this time for a better graph. 

```
ggplot(merged_data, aes(x = EP_POV150, y = ep_broadband)) +
  geom_point() +
  labs(x = "Population Living Below 150% of the Poverty Line",
       y = "Households with Broadband")
```

If you want to replace the colors or the shape of the data points, you can use the arguments in the `geom_point` function: 

```
ggplot(merged_data, aes(x = EP_POV150, y = ep_broadband)) +
  geom_point(color = "green", shape = 17) +
  labs(x = "Population Living Below 150% of the Poverty Line",
       y = "Households with Broadband")
```
If you want to add the linear best-fit line, you can use `geom_smooth` function. Here we are using `linear fit` by specifying the method `lm`: 

```
ggplot(merged_data, aes(x = EP_POV150, y = ep_broadband)) +
  geom_point(color = "blue", shape = 10) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(x = "Population Living Below 150% of the Poverty Line",
       y = "Households with Broadband")
```
* method = "lm": Specifies the method to be used for smoothing. In this case, "lm" indicates linear regression, meaning that a straight line will be fit to the data points.

* se = TRUE: Controls the display of confidence intervals around the fitted line. Setting it to FALSE will suppress the display of confidence intervals.

* color = "red": Specifies the color of the smoothed line to be red.

The output will be something like: 

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/04.png" width="360"></p>


** It's your turn. Now create a scatter plot of your choice. ** 

## Pearson's Correlation
Pearson's correlation coefficient, often denoted as `r`, is a measure of the linear relationship between two continuous variables. It quantifies the strength and direction of the linear association between the variables. To obtain the pearson's correlation: 

```
correlation_coefficient <- cor(merged_data$ep_broadband, 
                               merged_data$EP_POV150)
```
* The `cor()` function calculates the Pearson correlation coefficient by default. This coefficient measures the strength and direction of the linear relationship between two numeric variables. It ranges from -1 to 1:
- If the correlation coefficient is close to 1, it indicates a strong positive linear relationship (as one variable increases, the other tends to increase as well).
- If the correlation coefficient is close to -1, it indicates a strong negative linear relationship (as one variable increases, the other tends to decrease).
- If the correlation coefficient is close to 0, it indicates little to no linear relationship between the variables.

## Covariance 

Covariance is a measure of the relationship between two random variables. It indicates the extent to which two variables change together. If the covariance is positive, it means that as one variable increases, the other variable tends to increase as well. If the covariance is negative, it means that as one variable increases, the other tends to decrease.

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/05.png" width="360"></p>

To obtain covariance between the two variables, `ep_broadband` and `EP_POV150`: 

```
covariance <- cov(merged_data$ep_broadband, 
                  merged_data$EP_POV150)
```

Now print it by calling

```
covariance
```

## Descriptive Statistics - Reporting the mean and the standard deviation

I want to know the distribution of (1) the rates of households with the broadband access and (2) the percentage of persons below 150% poverty estimate (EP_POV150) in all counties of North Carolina. To achieve this, you can use the psych package:

```
install.packages("psych")
library(psych)
```
Once it's installed, you can create a descriptive statistics summary table

```
# Subset the dataframe to select only the columns of interest
subset_data <- internet_poverty_ruralurban[c("prop_broadband", "EP_POV150")]

# Use the describe() function to create a descriptive statistics summary
summary_table <- describe(subset_data)

# Print the summary table
print(summary_table)
```

You will get the result: 
<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/03/06.png" width="820"></p>

* `vars (Variables)`: This column lists the names of the variables (columns) in the dataframe for which summary statistics are calculated.
* `n (Sample Size)`: This column displays the number of non-missing (non-NA) values in each variable. It represents the sample size for each variable.
* `mean (Mean)`: This column shows the arithmetic mean (average) of the values in each variable.
* `sd (Standard Deviation)`: This column displays the standard deviation of the values in each variable. It measures the spread or dispersion of the data.
* `median (Median)`: This column shows the median (middle) value of the data in each variable. It represents the central tendency of the data.
* `mad (Median Absolute Deviation)`: This column represents the median absolute deviation, a robust measure of data variability that is less affected by outliers compared to standard deviation.
* `min (Minimum)`: This column displays the minimum (smallest) value in each variable.
* `max (Maximum)`: This column shows the maximum (largest) value in each variable.
* `skewness (Skewness)`: This column provides a measure of the skewness of the data distribution. Positive values indicate right skew (long right tail), while negative values indicate left skew (long left tail).
* `kurtosis (Kurtosis)`: This column measures the kurtosis of the data distribution, indicating how much the distribution deviates from a normal distribution. High positive values suggest a more peaked distribution, while low values suggest a flatter distribution.
* `se (Standard Error of the Mean)`: This column displays the standard error of the mean for each variable. It represents the standard deviation of the sample means if random samples were repeatedly taken from the population.