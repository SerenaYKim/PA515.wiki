
## Download and Import the Dataset 

We will use General Social Survey data (https://gss.norc.org/get-the-data) for this chapter. There are three available formats on this page. Let’s learn how we can import STATA files. Select “STATA”

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/06/01.png" width="560"></p>

Install the package: 

```
install.packages("rio")
```

Now you have installed the package, you can use the data. 

```
library(rio)
GSS2021 <- import("GSS2021.dta")
```

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/06/02.png" width="560"></p>

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/06/03.png" width="560"></p>

```
View(GSS2021) #view the dataset
```
You will see the data frame with 739 columns (variables) and 4,032 entries (survey respondents). 

<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/06/04.png" width="560"></p>


## Arrange the variables in the alphabetical order 

We'll need to use the `dplyr` package: 

```
install.packages("dplyr")
library(dplyr)
GSS2021 <- GSS2021 %>% select(sort(names(.)))
```
* GSS2021 is the data frame containing various columns (variables) of data.
* %>% is the pipe operator in R. It is used to pass the data from the left side of the operator to a function on the right side, making it easier to chain multiple operations together.
* `select()` is a function select specific columns from a data frame. 
* `sort()` is a built-in R function that sorts the elements of a vector in ascending order.
* `names(.)` is a way to get the names (column names) of the data frame specified within the `select()` function. `.` (dot) means that we'll use all variables. 

## Descriptive Statistics Table

Before we perform any tests, let's obtain the descriptive statistics first (See Ch 05 for the detailed explanation for the descriptive statistics): 

```
install.packages("psych")
library(psych)
```
Now we can summarize characteristics of the variable of interest: 
```
summary <- describe(GSS2021$realinc)
summary
```
<p align="center"><img src="https://github.com/SerenaYKim/pa515-2024s/blob/master/img/06/05.png" width="560"></p>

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


In case you want to include multiple variables, such as `realinc` and `age`: 

```
variable_names <- c("realinc", "age")
summary_table <- do.call(rbind, lapply(GSS2021[, variable_names], describe))
print(summary_table)
```

