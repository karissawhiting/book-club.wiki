## December 20th, 2018 Meeting

Discussed Advanced R (1st edition) Chapters 2&3\

*  differences between a data.frame and a tibble: they print differently, and subsetting works differently in a tibble: 

```df1 <- data.frame(x = 1:3, y = 3:1)
class(df1[, 1:2])
#> [1] "data.frame"
class(df1[, 1])
#> [1] "integer"

df2 <- tibble(x = 1:3, y = 3:1)
class(df2[, 1:2])
#> [1] "tbl_df"     "tbl"        "data.frame"
class(df2[, 1])
#> [1] "tbl_df"     "tbl"        "data.frame" 
```

* `purrr::set_names` function can be used to rename a df from within a pipe. 
* potential topics: tidyverse, list columns