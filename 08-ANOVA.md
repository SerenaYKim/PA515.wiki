
## Download and Import the Dataset 

We will use General Social Survey data (https://gss.norc.org/get-the-data) for this chapter. There are three available formats on this page. Let’s learn how we can import STATA files. Select “STATA”

<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/01/01.png" width="560"></p>

Install the package: 

```
install.packages("rio")
```

Now you have installed the package, you can use the data. 

```
library(rio)
GSS2021 <- import("GSS2021.dta")
```

<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/01/02.png" width="560"></p>

<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/01/03.png" width="560"></p>

```
View(GSS2021) #view the dataset
```
You will see the data frame with 739 columns (variables) and 4,032 entries (survey respondents). 

<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/01/04.png" width="560"></p>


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

Now you can see the variables in the alphabetical order. 

## Creating `race6`, a categorical variable

There are a few race/ethnicity variables in this dataset including `raceacs1` (white), `raceacs2`(black), `raceacs3`(AIAN), `raceacs4 - raceacs14` (AAPI), `raceacs15` (someother), and `raceacs16` (hispanic). 

We want to create `race6`, which has six categories, (1) White, (2) Black, (3) Hispanic/Latinx, (4) AIAN (5) AAPI, and (6) Other/Multi,  and all individuals fall into only one category. 

To identify the multi-race individuals, we'll first aggregate the race variables.

```
GSS2021$sum_raceacs <- rowSums(GSS2021[, c("raceacs1", "raceacs2", "raceacs3", "raceacs4", "raceacs5", "raceacs6", "raceacs7", "raceacs8", "raceacs9", "raceacs10", "raceacs11", "raceacs12", "raceacs13", "raceacs14", "raceacs15")])
```

To create the `racegroup`, we'll use `dplyr` package: 

```
library(dplyr)
GSS2021 <- GSS2021 %>%
    mutate(race6 = case_when(
        raceacs1 == 1 ~ "White",
        raceacs2 == 1 ~ "Black",
        raceacs16 == 1 ~ "Hispanic/Latinx",
        raceacs4 == 1 | raceacs5 == 1 | raceacs6 == 1 | raceacs7 == 1 | raceacs8 == 1 | raceacs9 == 1 | raceacs10 == 1 | raceacs11 == 1 | raceacs12 == 1 | raceacs13 == 1 | raceacs14 == 1 ~ "AAPI",
        raceacs3 == 1 ~ "AIAN",
        raceacs15 == 1 ~ "Other/Multi",
        sum_raceacs > 1 ~ "Other/Multi"
    ))
```

* The `case_when` function evaluates each condition in sequence and assigns the corresponding value to the `racegroup` variable.

## Visualizing the average years of education across racial/ethnic groups

We want to compare the average years of education between racial groups. First, we can create a box plot: 

```
boxplot(GSS2021$educ ~ GSS2021$race6)
```

* Lower and upper hinges (bottom and top of the box): These points represent the first quartile (Q1) and the third quartile (Q3) of the data, respectively. The box itself spans the interquartile range (IQR), which is the range between Q1 and Q3.
* Lower and upper whiskers (lower and higher thresholds): The lower whisker extends from the bottom of the box to the smallest value within the lower fence, while the upper whisker extends from the top of the box to the largest value within the upper fence.
* Outliers: Individual data points that fall outside the range of the lower and upper fences are considered outliers and are typically plotted as individual points beyond the whiskers.

If we want to change the x and y axis labels: 

```
boxplot(GSS2021$educ ~ GSS2021$race6, 
        xlab = "Race/Ethnicity", 
        ylab = "Years of Education")
```

## Conducting ANOVA 

ANOVA is used to analyze the differences between the means of two or more groups. In this example, we want to test whether there are significant differences in the average years of education among different racial/ethnic groups.

```
anova_result <- aov(GSS2021$educ ~ GSS2021$race6)
```

## Post-Hoc Test: Pairwise Comparisons With Bonferroni Correction 

Now we can compare two groups (pairwise comparison) with the bonferroni correction. 

```
pairwise_comp <- pairwise.t.test(GSS2021$educ, GSS2021$race6, p.adjust.method = "bonferroni")

# View the results
print(pairwise_comp)
```

## Post-Hoc Test: Tukey-Kramer post hoc test

```
# Use the Tukey-Kramer procedure for pairwise comparisons
tukey_results <- TukeyHSD(anova_result)

# View the results
print(tukey_results)
```