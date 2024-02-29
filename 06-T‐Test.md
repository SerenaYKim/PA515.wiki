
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