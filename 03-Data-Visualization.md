## Open the last week's posit cloud project or download and import the [dataset](https://drive.google.com/file/d/1DrKDRuNjjQXFzzzO2sjTou8kGIl8eGs2/view?usp=sharing) we generated from last week. 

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
* 1geom_histogram(binwidth = 0.05, fill = "brown", color = "black")1: This line adds a histogram to the ggplot object using the 1geom_histogram()` function. The `binwidth = 0.05` argument specifies the width of the bins in the histogram. The `fill = "brown"` argument sets the fill color of the bars to brown, and the `color = "black"` argument sets the color of the borders of the bars to black.
