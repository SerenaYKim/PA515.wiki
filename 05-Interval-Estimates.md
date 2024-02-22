## Import dataset

We will use General Social Survey data (https://gss.norc.org/get-the-data) for this chapter. 

There are three available formats on this page. Let’s learn how we can import STATA files. Select “STATA”  

<p align="center"><img src="https://github.com/SerenaYKim/PA515-2024s/blob/master/img/05/01.png" width="560"></p>

You will need to `install.packages(“haven”)` to import the .dta file. 

```
install.packages("haven")
```

<p align="center"><img src="https://github.com/SerenaYKim/PA515-2024s/blob/master/img/05/02.png" width="360"></p>

<p align="center"><img src="https://github.com/SerenaYKim/PA515-2024s/blob/master/img/05/03.png" width="720"></p>

Now you will import the library haven and read the data. Because the file format is .dta, you will use `read_dta` function as shown below. And you can see the dataset.  

```
library (haven)
gss <- read_dta("GSS2021.dta")
View(gss) #view the dataset
```
You will see the data frame with 739 columns (variables) and 4,032 entries (survey respondents). 

<p align="center"><img src="https://github.com/SerenaYKim/PA515-2024s/blob/master/img/05/04.png" width="560"></p>

## Arrange the variables in alphabetical order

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

Now you can see the variables in the alphabetical order. 

## Subset the dataset 

We'll use ID, rincom16, and sex variables in this tutorial: 

```
subset_data <- GSS2021 %>% select(id, rincom16, sex)
```

## Missing Data

You can see there are many observations with missing values. If you try to get a statistic (e.g., mean) using the variable with missing values, you will get a error message. For example, you'd like to know the mean (average) of income. 

```
mean(subset_data$rincom16)
```
You will get `[1] NA` as the result. 


There are multiple ways to deal with the entries (observations, or rows) that have missing values. One way is: 

**(a) Deleting the observations that have any missing values with respect to the variables that you are interested in**

```
filtered_data <- subset_data %>% filter(!is.na(rincom16) & !is.na(sex))
```
filter(): This is a dplyr function that filters the data frame based on certain conditions.

* `!is.na(rincom16) & !is.na(sex)`: These are the conditions used for filtering.
* `!is.na(rincom16)`: This checks for non-missing values in the rincom16 column.
* `!is.na(sex)`: This checks for non-missing values in the sex column.

Now, gss_filtered contains only 3,490 entries (responses) where 'rincom16' and 'sex' have non-missing values. 

<p align="center"><img src="https://github.com/SerenaYKim/PA515-2024s/blob/master/img/05/09.png" width="560"></p>

**(b) Ignoring the observations with missing values and analyzing the data**

```
mean_rincom16_na_ignored <- mean(subset_data$rincom16, na.rm = TRUE)
mean_rincom16_na_ignored
```

* The `na.rm` parameter in _**R**_ stands for "NA remove" or "NA remove/replace." It is used in various R functions to specify whether or not to remove or ignore missing values (NAs) when performing calculations or operations.

* When `na.rm` is set to TRUE, it instructs _**R**_ to remove or exclude any NA values from the calculation. This means that NA values are treated as if they were not present in the data, and the function calculates the result based only on the non-NA values.

* When `na.rm` is set to FALSE (or not specified, as it often is by default), the function includes NA values in the calculation. This means that if there are any NA values in the data, the result of the calculation will be NA.

## Find the standard error and calculate the margin of error 

To obtain the margin of error for the point estimate (mean income), we need to obtain the standard error of the statistic first. The standard error is the standard deviation of the sampling distribution, which can be calculated as: 

```
standard_error <- sd(filtered_data$rincom16) / sqrt(length(filtered_data$rincom16))
```

* `sd(filtered_data$rincom16)`: This calculates the standard deviation of the `rincom16` variable in the `iltered_data` data frame.

* `sqrt(length(filtered_data$rincom16))`: This calculates the square root of the number of observations in the `rincom16` variable of the filtered_data data frame, which represents the sample size.

* Dividing the standard deviation by the square root of the sample size gives you the standard error of the mean.

Margin of error can be calculated by +/- Z * Standard Error 