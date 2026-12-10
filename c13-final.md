---

editor_options: 
  markdown: 
    wrap: 72
---

# Factors Affecting Global Cappuccino Prices and Barista Wages

## Introduction

We came across a video by Youtuber James Hoffmann about a dataset he collected on cappuccino prices and barista wages across the world. The dataset was collected via his Youtube audience. He asked his viewers who were baristas to report both their hourly wages and the price of a small cappuccino in this cafe they work in. The question he set out to answer from this dataset was “How long does it take for a barista to earn enough money to pay for a cappuccino at their cafe?” In the video, he introduces the idea of the cappuccino index, which is the length of time that a barista must work to pay for a cappuccino in their cafe, averaged to the country level. While watching his analysis, we noticed that there is a lot of unexplained variability in both cappuccino prices and barista wages across different countries, indicating that there may be other factors impacting those measured variables, and thus the cappuccino index. With this analysis, we set out to answer the question: what other factors might be impacting cappuccino prices and barista wages in this dataset?

## Dataset Background

To investigate the question of what other factors might be impacting cappuccino prices and barista wages, we pulled in two other small datasets in addition to Hoffmann’s dataset. The background for all three is provided here:

**The Cappuccino Index** (James Hoffmann) (our main dataset) (<https://www.youtube.com/watch?v=WtlE3BW9Nqs>)

These data were collected by a Youtuber called James Hoffmann, who runs a youtube channel about coffee. He surveyed his subscribers in 2026, asking those who were baristas to record cappuccino prices in the cafe they work at and to report how much they got paid per hour. The question he aimed to answer with this dataset was “how long does a barista have to work in different countries to be able to buy a cappuccino?”.

*Some notes on the dataset:*

- Wage measurements are gross wage (not net), and in countries with tips such as the US, these wages do not include tips

- Hoffmann is based in the UK, so much of the dataset is in the UK (and US), but there are many countries around the world represented

- The dataset is intended for entertainment purposes and not meant to be a rigorous study of cappuccino prices and barista wages worldwide.

*Sources of uncertainty:*

The baristas who recorded their wages and cappuccino prices are not a random sample of all of the baristas in the world. They are baristas who watch James Hoffmann’s Youtube channel. Based on this, we would expect that the baristas included in this dataset would be more likely to come from higher income countries (more likely to have a device to access Youtube, English speaking countries (since Hoffmann’s videos are in English), and the UK (since Hoffmann is from the UK). Looking at the data, it is UK and US-centric. There are 2,594 data points, with 1,195 (46%) coming from the US and UK.

Additionally, some countries are represented with few data points, with 25 out of 87 countries in the dataset only represented by one data point.

**The Most Popular Coffee Drink Searches: Comparing Data for Countries Worldwide** (Coffeeness, <https://www.coffeeness.de/en/the-most-popular-coffee-drink-in-every-country/>)

This dataset analyzed Google Searches across countries and compiled a list of the most searched coffee types for each country based on the search volumes of 21 different coffee types, including cappuccino, affogato, espresso, etc. They considered searches in English and in the native languages of each country. Some countries were not included due to lack of data. The dataset is a census of the Google Searches made for each of the coffee types studied.

A key source of uncertainty in this dataset is that it does not record the actual search volumes of each coffee type in each country. It only contains a list of the “most searched” by some unknown metric. It is also made by a single individual and the data collection methodology is not documented in detail, so the trustworthiness of this dataset is uncertain.

Additionally, we use this dataset as a proxy for “how often do people drink cappuccinos versus other drinks?” This dataset does not indicate how often people actually drink each of these drinks, but how often they search for the drink on the internet, which we are assuming will be related but may not have a strong relationship.

**Food and Agriculture Organization Corporate Statistical Database: Crops and Livestock Products** (<https://www.fao.org/faostat/en/#data/QCL>)

*Background*

- This is a super thorough dataset from the official Food and Agriculture Organization of the United Nations, spanning many, many years and including many, many, many types of products

- To narrow down scope, we looked at ‘Coffee, green’ across the whole world, specifically the average amount produced per country across the years of 2014 to 2024

*Sources of uncertainty*

- Countries self-report their data, so any incomplete census could affect the total

  - This is especially a potential issue in developing nations, which is also where much of production is, because they may not have the resources to conduct frequent, thorough censes

- They also may not total/know about all private growth across homesteads or whatnot, so there could be under-reporting there too

## Analysis of the Hoffman Dataset

Before investing factors impacting cappuccino prices and barista wages, we explored the relationship between them using the Hoffmann dataset.

```         
# Import data
df_cafe <- readr::read_csv('https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2026/2026-09-08/cafe.csv')

## Rows: 2594 Columns: 10
## ── Column specification ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
## Delimiter: ","
## chr (3): country, city, original_currency
## dbl (4): hourly_wage_gbp, price_gbp, price, hourly_wage
## lgl (3): urban, suburban, rural
## 
## ℹ Use `spec()` to retrieve the full column specification for this data.
## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

df_cappuccino_index <- readr::read_csv('https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2026/2026-09-08/cappuccino_index.csv')

## Rows: 87 Columns: 6
## ── Column specification ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
## Delimiter: ","
## chr (2): country, index_as_time
## dbl (4): index, n, minutes, seconds
## 
## ℹ Use `spec()` to retrieve the full column specification for this data.
## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

df_fav_coffee <- read_csv("./data/favorite_coffee_types_by_country.csv")

## Rows: 85 Columns: 2
## ── Column specification ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
## Delimiter: ","
## chr (2): country, coffee_type
## 
## ℹ Use `spec()` to retrieve the full column specification for this data.
## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

# replace the non-breaking spaces in `country`
df_cafe$country <- gsub("\u00a0", " ", df_cafe$country)
df_cappuccino_index$country <- gsub("\u00a0", " ", df_cappuccino_index$country)
  
# Rename countries in df_fav_coffee to match df_cafe
df_fav_coffee <- df_fav_coffee %>%
  mutate(country = recode(
    country,
    "Czech Republic" = "Czechia",
    "United Kingdom" = "UK",
    "United States" = "USA",
    "United Arab Emirates" = "UAE"
  ))

country_wage <- df_cafe %>%
  group_by(country) %>%
    summarise(n = n(),
      mean_wage = mean(hourly_wage_gbp, na.rm = TRUE),
      mean_price = mean(price_gbp, na.rm = TRUE))

# countries where the favorite coffee is a cappuccino
target_countries <- c(
  "Austria", "Belgium", "France", "Hungary", "India", 
  "Indonesia", "Kuwait", "Malta", "Netherlands", "Oman", 
  "Romania", "Saudi Arabia", "Singapore", "Spain", "Switzerland"
)

country_wage %>%
  filter(country %in% target_countries) %>%
  ggplot(aes(reorder(country, mean_price), mean_price)) +
  geom_col() +
  geom_point(aes(y = mean_wage, color = "Mean Wage"), size = 3) +
  labs(
    x = "Country",
    y = "Cappuccino Price",
    color = "Legend",
    title = "Mean Price vs. Mean Wage by Country"
  ) +
  coord_flip()
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-2-1.png)

It seems that in most countries, the wage is higher than the cost of a cappuccino. For Saudi Arabia, the country with the highest cappuccino price, however, the barista wage is significantly lower than that of Switzerland, the second highest country for cappuccino price.

The country with the lowest overall wage is India, sitting at less than half of the price. Kuwait seems to be the only non-European country with a significantly high wage compared to price.

```         
# price of cappuccino vs barista wages (country average)
df_cafe %>%
  group_by(country) %>%
  summarise(
    price_gbp = mean(price_gbp, na.rm = TRUE),
    hourly_wage_gbp = mean(hourly_wage_gbp, na.rm = TRUE),
    .groups = "drop"
  ) %>%
  ggplot(aes(price_gbp, hourly_wage_gbp)) +
  geom_point() +
  geom_text_repel(aes(label = country)) +
  geom_smooth(method = "lm") +
  labs(
    title = "Barista Hourly Wage vs. Cappuccino Price by Country",
    x = "Cappuccino Price (£)",
    y = "Barista Hourly Wage (£)"
  )

## `geom_smooth()` using formula = 'y ~ x'
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-3-1.png)

```         
df_cafe %>%
  group_by(country) %>%
  summarise(
    price_gbp = mean(price_gbp, na.rm = TRUE),
    hourly_wage_gbp = mean(hourly_wage_gbp, na.rm = TRUE),
    .groups = "drop"
  ) %>%
  select(price_gbp, hourly_wage_gbp) %>%
  cor(method = "pearson")

##                 price_gbp hourly_wage_gbp
## price_gbp       1.0000000       0.5885682
## hourly_wage_gbp 0.5885682       1.0000000
```

This figure shows the average hourly wage of a barista vs the average price of a cappuccino by country. They are correlated with a correlation coefficient r = 0.59 (Pearson correlation), which indicates a moderate correlation. However, we see a lot of variation, with some countries having unusually high hourly wages and some having unusually low wages compared to their cappuccino price. This indicates that there may be other factors impacting these two values.

## Analysis of Factors Impacting Cappuccino Prices and Barista Wages

We investigated three factors that we thought might be affecting cappuccino prices and barista wages:

1.  Cafe location: urban, suburban, or rural

2.  Whether or not the cappuccino is a popular drink in the country

3.  How much coffee the country produces

### Urban, Suburban, and Rural Cafes

Cafes can be located in urban, suburban, or rural areas, and these areas may have different typical prices and wages. We investigated whether differences exist in this dataset for cappuccino price and barista wage in urban, suburban, and rural areas using data recorded in the main Hoffmann dataset.

```         
# countries where the favorite coffee is a cappuccino

target_countries <- c("Austria", "Belgium", "France", "Hungary", "India", "Indonesia", "Kuwait", "Malta", "Netherlands", "Oman", "Romania", "Saudi Arabia", "Singapore", "Spain", "Switzerland")

# Keeping the cafes that have only one label
urban_only <- df_cafe %>%
  filter(urban == TRUE, suburban == FALSE, rural == FALSE) %>%
  mutate(area_type = "urban")

suburban_only <- df_cafe %>%
  filter(suburban == TRUE, urban == FALSE, rural == FALSE) %>%
  mutate(area_type = "suburban")

rural_only <- df_cafe %>%
  filter(rural == TRUE, urban == FALSE, suburban == FALSE) %>%
  mutate(area_type = "rural")

cafe_area <- bind_rows(urban_only, suburban_only, rural_only)

cafe_area %>%
  filter(country %in% target_countries) %>%
  group_by(area_type) %>%
  summarise(n = n(),
            mean_price = mean(price_gbp, na.rm = TRUE),
            median_price = median(price_gbp, na.rm = TRUE),
            max_price = max(price_gbp, na.rm = TRUE),
            min_price = min(price_gbp, na.rm = TRUE))

## # A tibble: 3 × 6
##   area_type     n mean_price median_price max_price min_price
##   <chr>     <int>      <dbl>        <dbl>     <dbl>     <dbl>
## 1 rural         4       4.46         3.42      8.26      2.74
## 2 suburban     23       3.30         3.25      6.24      0.88
## 3 urban       230       3.30         3.31      6.89      0.83

cafe_area %>%
  filter(country %in% target_countries) %>%
  ggplot(aes(x = area_type, y = price_gbp)) +
  geom_boxplot() +
  labs(x = "Area type", y = "Cappuccino price (GBP)",
       title = "Cappuccino price by area type")
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-4-1.png)

Based on both the table and the plot, it seems that urban areas have a larger range of cappuccino prices. That said, it doesn’t contain the max cappuccino prices. Rural areas have the highest minimum and maximum price for a cappuccino.

The median and mean prices for a cappuccino are not drastically different, off by around 10 cents. We can see how rural areas have a higher median and mean price, but it’s only by a couple of cents, not pounds. A couple notable finds are that the min_price in rural areas is actually the highest among the three areas, and that the IQR for suburban cappuccino prices is a lot narrower.

### Is the Cappuccino a Popular Drink?

Another factor we investigated was whether the cappuccino is actually a popular drink in the countries represented in the Hoffmann dataset. We theorized that while the cappuccino might be a common and relatively cheap drink in the UK where Hoffmann is from, in other countries it may be more of a rare or high end drink, in which case we would expect the price to be higher. To investigate this, we found a dataset that lists each country’s favorite coffee types according to which types of coffees had the most searches on Google Search. Unfortunately, the site does not share the metrics they used to determine which coffee type was the most popular beyond that it was based on the Google Search volume.

The map below shows countries where cappuccino is listed as one of their most searched coffee types.

```         
df_fav_cappuccino <- df_fav_coffee %>%
  filter(coffee_type == "Cappuccino") %>%
  distinct(country)

# calculate mean wages and prices
df_cafe_by_country <- df_cafe %>%
  group_by(country) %>%
  summarise(
    price_gbp = mean(price_gbp, na.rm = TRUE),
    hourly_wage_gbp = mean(hourly_wage_gbp, na.rm = TRUE),
    .groups = "drop"
  )

world_map <- map_data("world")

world_map %>%
  mutate(
    fav_is_cappuccino = case_when(
      region %in% df_fav_cappuccino$country ~ "TRUE",
      region %in% df_cafe_by_country$country ~ "FALSE",
      TRUE ~ "No data"
    )
  )%>%
  ggplot(aes(x = long, y = lat, group = group, fill = fav_is_cappuccino)) +
  geom_polygon(color = "white", linewidth = 0.2) +
  coord_fixed(1.3) +
  theme_void() +
  scale_fill_manual(
    values = c("FALSE" = "tan", "TRUE" = "chocolate4", "No data" = "gray90"),
    labels = c("FALSE" = "No", "TRUE" = "Yes", "No data" = "No data"),
    name = ""
  ) +
  labs(title = "Is Cappuccino one of the Most Searched Coffee Types? by Country")
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-5-1.png)

Interestingly, cappuccino is not one of the UK’s favorite coffees according to this dataset, despite the creator of this being from the UK and viewing the cappuccino as a common coffee drink. This casts some doubt on the validity of using this google search dataset as a metric for whether or not cappuccino is a common drink in a country. We will continue anyway.

In this dataset, there are 24 countries where cappuccino is one of their most searched drinks, 18 of which are also countries included in the Hoffmann dataset. We have grouped the countries from the Hoffmann dataset into two groups: countries where the cappuccino is a most searched drink and countries where it is not. The plot below compares coffee price between the two groups:

```         
# what is the average price and barista wages for countries whose most searched coffee is cappucino vs not?

# label which countries have cappuccino as a fav
df_cafe_by_country <- df_cafe_by_country %>%
  left_join(
    df_fav_cappuccino %>%
      distinct(country) %>%
      mutate(cappuccino_favorite = "Yes"),
    by = "country"
  ) %>%
  mutate(
    cappuccino_favorite = if_else(
      is.na(cappuccino_favorite),
      "No",
      "Yes"
    )
  )

df_cafe_by_country |> 
  ggplot(aes(cappuccino_favorite, price_gbp)) +
  ggforce::geom_sina() +
  labs(
    title = "Coffee Price by Cappuccino Popularity",
    x = "Cappuccino is a most searched drink?",
    y = "Coffee Price (£)"
  )
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-6-1.png)

```         
t.test(price_gbp ~ cappuccino_favorite, data = df_cafe_by_country)

## 
##  Welch Two Sample t-test
## 
## data:  price_gbp by cappuccino_favorite
## t = -1.9695, df = 22.344, p-value = 0.06141
## alternative hypothesis: true difference in means between group No and group Yes is not equal to 0
## 95 percent confidence interval:
##  -1.33952737  0.03397311
## sample estimates:
##  mean in group No mean in group Yes 
##          2.726936          3.379713
```

This plot shows cappuccino price vs whether or not cappuccino is a one of the most searched drinks in the country. Each data point represents one country.

A t test on the difference between these groups results in a p-value of 0.061, which is not sufficient to reject the null hypothesis that the difference in mean between these two groups is zero. However, there does seem to be a visual difference between these groups just from looking at the plot, and the p-value is close to 0.05, so it may be worth revisiting the factor of cappuccino being a popular drink with a larger dataset.

Next, we perform the same analysis on barista wages:

```         
df_cafe_by_country |> 
  ggplot(aes(cappuccino_favorite, hourly_wage_gbp)) +
  ggforce::geom_sina() +
  labs(
    title = "Barista Hourly Wages by Cappuccino Popularity",
    x = "Cappuccino is a most searched drink?",
    y = "Barista Hourly Wage (£)"
  )
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-7-1.png)

```         
t.test(hourly_wage_gbp ~ cappuccino_favorite, data = df_cafe_by_country)

## 
##  Welch Two Sample t-test
## 
## data:  hourly_wage_gbp by cappuccino_favorite
## t = -2.0478, df = 21.903, p-value = 0.05276
## alternative hypothesis: true difference in means between group No and group Yes is not equal to 0
## 95 percent confidence interval:
##  -6.1909506  0.0399657
## sample estimates:
##  mean in group No mean in group Yes 
##          5.238364          8.313857

skewness(df_cafe_by_country$price_gbp)

## [1] 0.7731209

skewness(df_cafe_by_country$hourly_wage_gbp)

## [1] 1.07942
```

This plot shows barista wages vs whether or not cappuccino is a one of the most searched drinks in the country. Each data point represents one country.

A t test on the difference between these groups results in a p-value of 0.053, which is not sufficient to reject the null hypothesis that the difference in mean between these two groups is zero.

Even more so than with coffee prices, there seems to be a visual difference between these groups just from looking at the plot, and the p-value is close to 0.05, so it may be worth revisiting the factor of cappuccino being a popular drink with a larger dataset.

We also performed a bootstrap analysis on the skew, which also failed to reject the null hypothesis that there is no difference between the skew of coffee prices or barista wages between the two groups (see supplemental graphs).

Ultimately, whether or not cappuccino was one of the country’s most searched drinks based on Google searches was not found to be significantly correlated with coffee prices or barista wages, though more certainty could be achieved with more samples of wage and price pairings in different countries and a dataset of each country’s most popular coffees that uses more transparent methodology.

### Coffee Producing Countries

Finally, we investigated how the amount of coffee produced by a country relates to the cappuccino price and hourly barista wage.

```         
df_full_coffee_production <- read_csv("./data/full_coffee_exports.csv")

## Rows: 80 Columns: 12
## ── Column specification ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
## Delimiter: ","
## chr (7): Domain Code, Domain, Area, Element, Item, Flag, Flag Description
## dbl (4): Area Code, Element Code, Item Code, Value
## lgl (1): Unit
## 
## ℹ Use `spec()` to retrieve the full column specification for this data.
## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

df_full_coffee_production <- df_full_coffee_production |>
  rename(country = Area, production = Value)

df_full_coffee_production <- df_full_coffee_production |>
  select(country, production)

# Merge dataframes by countries column
df_full_coffee_production <- merge(df_cafe_by_country, df_full_coffee_production, by = "country")

# Plotting production vs price
df_full_coffee_production |>
  ggplot(aes(x = price_gbp, y = production)) +
  geom_point() +
  scale_y_log10() +
  geom_text_repel(aes(label = country), size = 3)
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-9-1.png)

Mean production (in tonnes) of coffee in the past decade vs average price of cappuccino. There does not seem to be much visible correlation between the two; they’re neither positively nor negatively related. However, it is notable that all of the top-producing countries are towards the left of the graph, so prices do tend to be a bit lower there.

```         
# Plotting production vs wage
df_full_coffee_production |>
  ggplot(aes(x = hourly_wage_gbp, y = production)) +
  geom_point() +
  scale_y_log10() +
  geom_text_repel(aes(label = country), size = 3)
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-10-1.png)

Mean production (in tonnes) of coffee in the past decade vs average hourly wages. Unfortunately, there does not seem to be much correlation again.

As a final check, we decided to remake our original plot of average wage vs average price, highlighting which countries are top coffee producers.

```         
df_cafe |>
  group_by(country) |>
  summarise(
    price_gbp = mean(price_gbp, na.rm = TRUE),
    hourly_wage_gbp = mean(hourly_wage_gbp, na.rm = TRUE),
    .groups = "drop"
  ) |>
  mutate(
    produces_coffee = country %in% df_full_coffee_production$country
  ) |>
  ggplot(
    aes(
      x = price_gbp, 
      y = hourly_wage_gbp,
      color = produces_coffee
      )
    ) +
  geom_point()
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-11-1.png)

In this, we can see a bit of a trend of the countries that do produce coffee having lower average wages. There also seemed to be more clustering around lower prices, but prices ranged more than wages did. Therefore, there appears to be a slight correlation between coffee production in a country and average wages there, but that may also be due to external factors. Countries that produce a lot of coffee may also often be less well-off, which could explain a discrepancy in wages.

## Conclusion

We investigated the relationship between cappuccino prices and hourly barista wages in countries around the world and investigated factors that might be affecting those values.

We found that cappuccino prices and barista wages are moderately positively correlated (r = 0.59), but there is unexplained variability in their relationship. We investigated three factors: urban/suburban/rual location of the cafe, popularity of the cappuccino in the country, and the country’s coffee production. We did not find that urban/suburban/rural location or popularity of the cappuccino were able to explain the variability in the relationship between cappuccino prices and hourly barista wages. However, we did find that coffee producing countries tend to have lower wages, but not necessarily lower priced coffees. Since economic data is highly complex and affected by many factors, it may be necessary to have a larger dataset to be able to find more statistically significant factors.

We believe these results should be taken lightly because only one of our datasets comes from a rigorous and well documented study (the Food and Agriculture Statistical Database). The other two were collected by individuals without well documented collection procedures and are intended for curiosity and entertainment purposes, not for serious decision making.

Some lingering questions we have about the data are:

- If the three factors we investigated do not significantly impact cappuccino prices and barista wages, then what else might be causing variability in the relationship between those variables?

- How would it impact our results if the dataset were a true random sample of all the cafes in the world, or if every country was represented in the dataset?

### Supplemental Graphs

Bootstrap tests testing the skew of price and barista wages vs. whether cappuccino is one of a country’s most searched drinks (see Section: Is the Cappuccino a Popular Drink?)

```         
df_bootstrap <- 
  df_cafe_by_country %>% 
  # Create the bootstrap resamplings
  bootstraps(., times = 1000) %>% 
  # Finicky code: Compute an estimate for each resampling (`splits` column)
  mutate(
    # The `map_*` family of functions iterates a provided function over a column
    sample_skew = map_dbl(
      # Chosen column
      splits,
      # Function we provide (defined inline)
      function(split_df) {
        # First, we use `analysis()` to translate the split into usable data
        split_df %>% 
          analysis() %>% 
          # Then, we carry out whatever analysis we want
          summarize(sample_skew = skewness(hourly_wage_gbp[cappuccino_favorite == "Yes"]) - skewness(hourly_wage_gbp[cappuccino_favorite == "No"])) %>% 
          # One last wrangling step
          pull(sample_skew)
      }
    )
  )

df_bootstrap %>% tidy()

## # A tibble: 87,000 × 3
##      Row Data     Resample     
##    <int> <chr>    <chr>        
##  1     1 Analysis Bootstrap0001
##  2     1 Analysis Bootstrap0002
##  3     1 Analysis Bootstrap0003
##  4     1 Analysis Bootstrap0004
##  5     1 Analysis Bootstrap0005
##  6     1 Analysis Bootstrap0007
##  7     1 Analysis Bootstrap0009
##  8     1 Analysis Bootstrap0012
##  9     1 Analysis Bootstrap0013
## 10     1 Analysis Bootstrap0021
## # ℹ 86,990 more rows

alpha <- 0.05

df_hi_lo <- 
  df_bootstrap %>% 
  summarize(
    # task_begin
    skew_lo = quantile(sample_skew, alpha / 2),
    skew_up = quantile(sample_skew, 1 - alpha / 2),
    # task_end
  )

df_bootstrap %>% 
  ggplot(aes(sample_skew)) +
  geom_histogram() +
  geom_vline(
    data = df_hi_lo,
    mapping = aes(xintercept = skew_lo)
  ) +
  geom_vline(
    data = df_hi_lo,
    mapping = aes(xintercept = skew_up)
  )

## `stat_bin()` using `bins = 30`. Pick better value `binwidth`.
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-12-1.png)

```         
df_bootstrap <- 
  df_cafe_by_country %>% 
  # Create the bootstrap resamplings
  bootstraps(., times = 1000) %>% 
  # Finicky code: Compute an estimate for each resampling (`splits` column)
  mutate(
    # The `map_*` family of functions iterates a provided function over a column
    sample_skew = map_dbl(
      # Chosen column
      splits,
      # Function we provide (defined inline)
      function(split_df) {
        # First, we use `analysis()` to translate the split into usable data
        split_df %>% 
          analysis() %>% 
          # Then, we carry out whatever analysis we want
          summarize(sample_skew = skewness(price_gbp[cappuccino_favorite == "Yes"]) - skewness(price_gbp[cappuccino_favorite == "No"])) %>% 
          # One last wrangling step
          pull(sample_skew)
      }
    )
  )

df_bootstrap %>% tidy()

## # A tibble: 87,000 × 3
##      Row Data     Resample     
##    <int> <chr>    <chr>        
##  1     1 Analysis Bootstrap0001
##  2     1 Analysis Bootstrap0003
##  3     1 Analysis Bootstrap0004
##  4     1 Analysis Bootstrap0005
##  5     1 Analysis Bootstrap0006
##  6     1 Analysis Bootstrap0008
##  7     1 Analysis Bootstrap0009
##  8     1 Analysis Bootstrap0011
##  9     1 Analysis Bootstrap0012
## 10     1 Analysis Bootstrap0016
## # ℹ 86,990 more rows

alpha <- 0.05

df_hi_lo <- 
  df_bootstrap %>% 
  summarize(
    # task_begin
    skew_lo = quantile(sample_skew, alpha / 2),
    skew_up = quantile(sample_skew, 1 - alpha / 2),
    # task_end
  )

df_bootstrap %>% 
  ggplot(aes(sample_skew)) +
  geom_histogram() +
  geom_vline(
    data = df_hi_lo,
    mapping = aes(xintercept = skew_lo)
  ) +
  geom_vline(
    data = df_hi_lo,
    mapping = aes(xintercept = skew_up)
  )

## `stat_bin()` using `bins = 30`. Pick better value `binwidth`.
```

![](c13-final_files/figure-markdown_strict/unnamed-chunk-13-1.png)

### 
