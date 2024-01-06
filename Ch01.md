## 1.1 What is R? 

**_R_** is a programming language and environment specifically designed for statistical computing and data analysis. **_R_** provides a wide range of statistical and mathematical functions, making it a powerful tool for tasks like data modeling, hypothesis testing, regression analysis, and more. 

**_R_** is open-source software, which means it's freely available to anyone. This has contributed to its widespread adoption and the development of a large and active community of users and package developers.

**_R_** excels at data manipulation and visualization. It allows you to import, clean, and transform data easily. With packages like `ggplot2`, it offers highly customizable and publication-quality data visualization capabilities.

## 1.2 Getting Started with _**R**_

We will use a cloud version of _**R**_ on https://posit.cloud/ during the class. Feel free to use the _**R**_ software if you have installed it on your machine already.

Sign up for an account at the [RStudio Cloud sign-up page](https://posit.cloud/plans/free): 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/1.png" width="560"></p>

Click the Sign Up button on the bottom-right to start with the free version. Limitation of free version: You only have up to 25 projects on free account. 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/2.png" width="360"></p>

Input your email, a password, as well as your first and last name. 

Once you've signed up, open _**R**_ Studio Cloud for the first time and create a new project. 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/3.png" width="560"></p>

Now you have the _**R**_ cloud Console as below...

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/4.png" width="640"></p>

## 1.3 Installing and using packages in _**R**_

Packages are the "units" of reproducible _**R**_ code. People in the _**R**_ Community have created packages to keep track of the _**R**_ functions that they write and reuse. Packages offer a helpful combination of code, reusbale _**R**_ functions, descriptive documentation, tests for checking your code, and sample data sets. 

`install.packages()` will download the relevant source code from _**R**_ and install it on your machine. 

`library()` will make the commands in the packages you downloaded available to you in the current _**R**_ session. A new session starts each time _**R**_ starts and continues until that instance of _**R**_ is terminated. 

````
install.packages(“tidyverse”)
````

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/5.png" width="640"></p>

Once the process is completed, you can load the tidyverse library with the library() function. To load the core tidyverse, type `library(tidyverse)` and press Enter or Return. 

<p align="center"><img src="https://github.com/SerenaYKim/PA515/blob/master/img/ch01/6.png" width="640"></p>