## 2.1 Read and View Data 

We will use General Social Survey data (https://gss.norc.org/get-the-data) for this chapter. 

There are three available formats on this page. Let’s learn how we can import STATA files. Select “STATA”  

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/1.png" width="560"></p>

You will need to `install.packages(“haven”)` to import the .dta file. 

```
install.packages("haven")
```

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/2.png" width="360"></p>

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/3.png" width="720"></p>

Now you will import the library haven and read the data. Because the file format is .dta, you will use `read_dta` function as shown below. And you can see the dataset.  

```
library (haven)
gss <- read_dta("GSS2021.dta")
View(gss) #view the dataset
```
You will see the data frame with 739 columns (variables) and 4,032 entries (survey respondents). 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/4.png" width="560"></p>


## 2.2 Missing Data

There are multiple ways to deal with the entries (observations, or rows) that have missing values. 

**(a) Deleting the observations that have any missing values with respect to the variables that you are interested in**

```
gss_filtered <- gss[complete.cases(gss[, c('coneduc', 'confed')]), ]
View(gss_filtered)
```

Now, gss_filtered contains only 2,645 entries (responses) where 'coneduc' and 'confed' have non-missing values. 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/5.png" width="560"></p>

**(b) Ignoring the observations with missing values and analyzing the data**

First, we can check the number of instances (entries) with missing values (NA values) in the "coneduc" column: 

```
num_na_coneduc <- sum(is.na(gss$coneduc))
cat("Number of NA entries in coneduc:", num_na_coneduc, "\n")
# Result: Number of NA entries in coneduc: 1374 
```
is.na(df$coneduc) creates a logical vector that is TRUE for NA values in the "coneduc" column and FALSE for non-NA values.
sum(is.na(df$coneduc)) calculates the sum of TRUE values in the logical vector, which gives you the count of NA values in the "coneduc" column.
cat() is used to print the result along with a message.

```
mean_coneduc <- mean(gss$coneduc, na.rm = TRUE)
mean_coneduc
# Result: [1] 2.052295
```

The `na.rm` parameter in _**R**_ stands for "NA remove" or "NA remove/replace." It is used in various R functions to specify whether or not to remove or ignore missing values (NAs) when performing calculations or operations.

When `na.rm` is set to TRUE, it instructs _**R**_ to remove or exclude any NA values from the calculation. This means that NA values are treated as if they were not present in the data, and the function calculates the result based only on the non-NA values.

When `na.rm` is set to FALSE (or not specified, as it often is by default), the function includes NA values in the calculation. This means that if there are any NA values in the data, the result of the calculation will be NA.

```
# Example data with NA values
values <- c(1, 2, NA, 4, 5)

# Calculate the mean without removing NAs (default behavior)
mean_with_na <- mean(values)
# Result: [1] NA

# Calculate the mean while removing NAs
mean_without_na <- mean(values, na.rm = TRUE)
# Result: [1] 3
```

## 2.3 Subset a Dataframe

There are 739 columns in the raw dataset. We can subset the data frame (extracting specific portions of the data frame) by identifying the columns (variables) that we will use in the analysis. 

We will subset the data frame by "id", "age" (age of respondent), "race" (race of respondent), "born", "income" (total family income), "party id" (political party affiliation). 

```
selected_columns <- gss[, c("id", "age", "race", "born", "income", "partyid")]
```
<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/6.png" width="640"></p>


## 2.4 Check/Change the Data Type of Variables

Here's a simple dataset including five individuals: 

```
df <- data.frame(
  Name = c("Alice", "Bob", "Charlie", "David", "Eve"),
  Age = c(58, 34, 62, 45, 29),
  Height = c(5.7, 6.1, 5.5, 6.0, 5.4),
  Employed = c(TRUE, TRUE, FALSE, FALSE, TRUE),
  Education = c("Bachelor's", "Master's", "High School", "Ph.D.", "Bachelor's"),
  City = c("New York", "Raleigh", "Chicago", "San Francisco", "Boston")
)
```
<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/7.png" width="420"></p>

To check the data type,

```
class(df$Age)
#[1] "numeric"

class(df$City)
#[1] "character"

class(df$Education)
#[1] "character"
```

However, the education is an ordinal categorical variable, which is a categorical variable with a limited number of unique levels. We can change the education variable from regular character variable to a "factor variable" : To change the data type:

```
# Create a factor variable for education levels
df$Education <- factor(c("Bachelor's", "Master's", "High School", "Ph.D.", "Master's"))

# Print the factor variable
print(education)
```

We can also specify the order, and the software will recognize it as an integer variable: 

```
# Change the "Education" variable to a factor with specified order: 
df$Education <- factor(df$Education, levels = c("High School", "Bachelor's", "Master's", "Ph.D."), ordered = TRUE)
```

To check what integer values are associated with the levels: 

```
factor_num <- as.integer(df$Education)
factor_num
# [1] 2 3 1 4 3
```

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch02/8.png" width="420"></p>
