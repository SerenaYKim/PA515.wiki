
## Data

[Dataset download](https://drive.google.com/open?id=15mpKCSVxWICSZW7N0aGKbTw1zoiukJSG&usp=drive_fs) 

Import the dataset to R and print the names of the variables 

```
print(names(data))
```

First, let's install the ggplot2 library so that we can generate graphs. 

```
install.packages("ggplot2")
```
We want to explain the variance of "Solar Sentiment". First, let's create a descriptive statistics table. 

```
install.pakages("psych")
library(psych)
```

```
subset <- data[c("SolarSentiment", "% Dem. Votes", "% GOP Votes", "Rurality", "MHIncome", "Population", "Median HH Income (ln)", "Population (ln)", "Median Age", "% Moved from Other Country", "% Unemployment Rate", "% Food Stamps", "% Poverty", "% Living Alone", "% Mobile Homes", "% Industry: Natural Resources", "% Industry: Construction", "% Industry: Manufacturing", "% Industry: Wholesale", "% Industry: Transp/Utilities", "% Commute: Drive Alone", "% Commute: Carpool", "% Commute: Public Transit",  "% Bachelor or Higher", "% White", "% African American", "% Latinx/Hispanic", "% AAPI", "% Other Race", "% Renters", "Pop. Density", "% Electricity from Solar","Per-Capita Energy Generation (ln)", "Land Area (ln)", "Urban-Rural Continuum", "US Region: West", "US Region: South", "US Region: Midwest", "US Region: Northeast")]
```

Print the table: 
```
describe(subset)
```

## A Linear Best-Fitting Line 

To describe the relationship between `MHIncome` and `Solar Sentiment` (two continuous variables), we will create a scatter plot: 

```
library(ggplot2)

ggplot(data, aes(x = `MHIncome`, y = `SolarSentiment`)) +
    geom_point() +
    labs(x = "Median HH Income", y = "Solar Sentiment") +
    ggtitle("Scatter Plot of MHIncome vs. Solar Sentiment with linear Fit Line")
```

We can add the best-fit line: 
 
```
ggplot(data, aes(x = `MHIncome`, y = `SolarSentiment`)) +
    geom_point() +
    geom_smooth(method = "lm", se = FALSE, color = "blue") +
    labs(x = "Median HH Income", y = "Solar Sentiment") +
    ggtitle("Scatter Plot of MHIncome vs. Solar Sentiment with linear Fit Line")
```

To better align the relationship with a linear (first-order) model, we can use the natural logarithm to transform a variable that has large values. To transform the "MHIncome" variable using the natural logarithm: 

```
data$MHIncome_ln <- log(data$MHIncome)
```
Now, use the `MHIncome_ln` variable instead of `MHIncome`:  

```
ggplot(data, aes(x = `MHIncome_ln`, y = `SolarSentiment`)) +
    geom_point() +
    geom_smooth(method = "lm", se = FALSE, color = "blue") +
    labs(x = "Median HH Income (Log transformed)", y = "Solar Sentiment") +
    ggtitle("Scatter Plot of MHIncome vs. Solar Sentiment with linear Fit Line")
```
Another example: 

```
ggplot(data, aes(x = `% Dem. Votes`, y = `SolarSentiment`)) +
geom_point() +
geom_smooth(method = "lm", se = FALSE, color = "blue") +
labs(x = "% Democrats", y = "Solar Sentiment") +
ggtitle("Scatter Plot of % Democrats vs. Solar Sentiment with linear Fit Line")
```


## Simple Linear Regression

```
model <- lm(SolarSentiment ~ `% Dem. Votes`, data = data)
```

## 11.4 Multiple Linear Regression 

```
model <- lm(`SolarSentiment` ~ `% Dem. Votes` + `MHIncome_ln` + `Population (ln)` + `% Industry: Transp/Utilities` + `% Bachelor or Higher` + `% African American` + `% White` + `% Latinx/Hispanic` + `% AAPI` + `% Other Race` + `US Region: South`, data = data)
summary(model)
```

Another one: 

```
model <- lm(`SolarSentiment` ~ `% Dem. Votes` + `MHIncome_ln` + `Population (ln)` + `% Industry: Transp/Utilities` + `% Bachelor or Higher` + `% White` + `% African American` +`% Latinx/Hispanic` + `Rurality` + `% Renters` + `% Commute: Public Transit`+ `Median Age` + `% Electricity from Solar`+ `Per-Capita Energy Generation (ln)` +  `US Region: South`, data = data)
```

To see the result: 

```
summary(model)
```