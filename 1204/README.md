Word → R Markdown 練習文件
================

- [使用說明](#使用說明)
- [1. 研究目的](#1-研究目的)
- [2. 分析流程](#2-分析流程)
- [3. 示範資料](#3-示範資料)
- [4. R 程式碼](#4-r-程式碼)
  - [資料檢查（補充）](#資料檢查補充)
  - [摘要表格（補充）](#摘要表格補充)
- [5. 預期輸出](#5-預期輸出)
  - [執行與重現說明（補充）](#執行與重現說明補充)

練習目標：將 Word 的標題、粗體、編號、表格與 R 程式碼轉成可執行的 .Rmd

# 使用說明

請先直接在這份 Word
文件中練習修改文字、粗體、編號與程式碼。完成後，將文件另存為
.docx，再交給 ChatGPT 協助轉換成 R Markdown。

# 1. 研究目的

本練習示範如何使用 R 語言進行簡單的基因表現資料整理與視覺化。

**主要目的：**比較 Control 與 Treatment
兩組樣本的基因表現量，並產生圖表與摘要表格。

# 2. 分析流程

1.  載入 R 套件與示範資料。
2.  檢查資料欄位與缺失值。
3.  計算每個基因在兩組中的平均表現量。
4.  繪製基因表現長條圖。
5.  輸出摘要表格。

# 3. 示範資料

下表為虛構的基因表現資料。每一列代表一個基因，每一組包含三個樣本。

| Gene  | Control_1 | Control_2 | Control_3 | Treat_1 | Treat_2 | Treat_3 |
|-------|----------:|----------:|----------:|--------:|--------:|--------:|
| TP53  |       8.2 |       8.5 |       8.1 |     9.1 |     9.4 |     9.2 |
| BRCA1 |       7.4 |       7.6 |       7.5 |     8.0 |     8.2 |     8.1 |
| MKI67 |       5.1 |       5.3 |       5.2 |     7.2 |     7.5 |     7.4 |
| ESR1  |       9.0 |       8.8 |       9.1 |     6.8 |     6.9 |     6.7 |
| EGFR  |       4.5 |       4.7 |       4.6 |     6.0 |     6.2 |     6.1 |

# 4. R 程式碼

以下保留原始 R 程式碼為一個完整、可執行的 R Code Chunk。

``` r
# Load packages
library(ggplot2)
```

    ## Warning: package 'ggplot2' was built under R version 4.6.2

``` r
library(dplyr)
library(tidyr)
```

    ## Warning: package 'tidyr' was built under R version 4.6.2

``` r
# Create example data
expr <- data.frame(
  Gene = c("TP53", "BRCA1", "MKI67", "ESR1", "EGFR"),
  Control_1 = c(8.2, 7.4, 5.1, 9.0, 4.5),
  Control_2 = c(8.5, 7.6, 5.3, 8.8, 4.7),
  Control_3 = c(8.1, 7.5, 5.2, 9.1, 4.6),
  Treat_1   = c(9.1, 8.0, 7.2, 6.8, 6.0),
  Treat_2   = c(9.4, 8.2, 7.5, 6.9, 6.2),
  Treat_3   = c(9.2, 8.1, 7.4, 6.7, 6.1)
)

# Reshape data and calculate group means
long_data <- expr %>%
  pivot_longer(
    cols = -Gene,
    names_to = "Sample",
    values_to = "Expression"
  ) %>%
  mutate(
    Group = ifelse(grepl("^Control", Sample), "Control", "Treatment")
  )

summary_data <- long_data %>%
  group_by(Gene, Group) %>%
  summarise(
    Mean_Expression = mean(Expression),
    SD = sd(Expression),
    .groups = "drop"
  )

print(summary_data)
```

    ## # A tibble: 10 × 4
    ##    Gene  Group     Mean_Expression     SD
    ##    <chr> <chr>               <dbl>  <dbl>
    ##  1 BRCA1 Control              7.5  0.1000
    ##  2 BRCA1 Treatment            8.1  0.1000
    ##  3 EGFR  Control              4.6  0.100 
    ##  4 EGFR  Treatment            6.1  0.100 
    ##  5 ESR1  Control              8.97 0.153 
    ##  6 ESR1  Treatment            6.8  0.100 
    ##  7 MKI67 Control              5.2  0.100 
    ##  8 MKI67 Treatment            7.37 0.153 
    ##  9 TP53  Control              8.27 0.208 
    ## 10 TP53  Treatment            9.23 0.153

``` r
# Plot gene expression
ggplot(summary_data,
       aes(x = Gene, y = Mean_Expression, fill = Group)) +
  geom_col(position = "dodge") +
  theme_bw() +
  labs(
    title = "Mean Gene Expression",
    x = "Gene",
    y = "Mean expression"
  )
```

![](gene_expression_files/figure-gfm/gene-expression-analysis-1.png)<!-- -->

## 資料檢查（補充）

以下檢查資料欄位、各欄缺失值及分組樣本數，不修改原始資料。

``` r
str(expr)
```

    ## 'data.frame':    5 obs. of  7 variables:
    ##  $ Gene     : chr  "TP53" "BRCA1" "MKI67" "ESR1" ...
    ##  $ Control_1: num  8.2 7.4 5.1 9 4.5
    ##  $ Control_2: num  8.5 7.6 5.3 8.8 4.7
    ##  $ Control_3: num  8.1 7.5 5.2 9.1 4.6
    ##  $ Treat_1  : num  9.1 8 7.2 6.8 6
    ##  $ Treat_2  : num  9.4 8.2 7.5 6.9 6.2
    ##  $ Treat_3  : num  9.2 8.1 7.4 6.7 6.1

``` r
knitr::kable(data.frame(Column = names(expr), Missing = colSums(is.na(expr)), row.names = NULL))
```

| Column    | Missing |
|:----------|--------:|
| Gene      |       0 |
| Control_1 |       0 |
| Control_2 |       0 |
| Control_3 |       0 |
| Treat_1   |       0 |
| Treat_2   |       0 |
| Treat_3   |       0 |

``` r
knitr::kable(as.data.frame(table(long_data$Gene, long_data$Group)), col.names = c("Gene", "Group", "N"))
```

| Gene  | Group     |   N |
|:------|:----------|----:|
| BRCA1 | Control   |   3 |
| EGFR  | Control   |   3 |
| ESR1  | Control   |   3 |
| MKI67 | Control   |   3 |
| TP53  | Control   |   3 |
| BRCA1 | Treatment |   3 |
| EGFR  | Treatment |   3 |
| ESR1  | Treatment |   3 |
| MKI67 | Treatment |   3 |
| TP53  | Treatment |   3 |

## 摘要表格（補充）

平均值及樣本標準差（SD）由原始程式計算；以下僅將同一份摘要資料格式化成
GitHub 可讀的 Markdown 表格。

``` r
knitr::kable(summary_data, digits = 3, format = "pipe")
```

| Gene  | Group     | Mean_Expression |    SD |
|:------|:----------|----------------:|------:|
| BRCA1 | Control   |           7.500 | 0.100 |
| BRCA1 | Treatment |           8.100 | 0.100 |
| EGFR  | Control   |           4.600 | 0.100 |
| EGFR  | Treatment |           6.100 | 0.100 |
| ESR1  | Control   |           8.967 | 0.153 |
| ESR1  | Treatment |           6.800 | 0.100 |
| MKI67 | Control   |           5.200 | 0.100 |
| MKI67 | Treatment |           7.367 | 0.153 |
| TP53  | Control   |           8.267 | 0.208 |
| TP53  | Treatment |           9.233 | 0.153 |

長條圖比較各基因的兩組平均表現量；本練習未執行統計顯著性檢定，不能據此推論顯著差異。

# 5. 預期輸出

當 R 程式成功執行後，應該在報告中看到：

- 一張比較五個基因在 Control 與 Treatment 組平均表現量的長條圖。
- 一張包含 Gene、Group、Mean_Expression 與 SD 欄位的摘要表格。
- 程式碼執行結果與必要的文字說明。

## 執行與重現說明（補充）

首次執行前，請在 RStudio Console 安裝必要套件（已安裝則可略過）：

``` r
install.packages(c("ggplot2", "dplyr", "tidyr", "knitr", "rmarkdown"))
```

在 RStudio 開啟本檔並按 Knit，或在 Console 執行：

``` r
rmarkdown::render("gene_expression.Rmd", output_format = "github_document")
```

將產生的 `.md` 文件及圖檔資料夾（通常為 `gene_expression_files/`）連同
`.Rmd` 上傳至 GitHub，維持相對路徑。Knit 需要可用的 Pandoc（RStudio
通常內建）。

``` r
sessionInfo()
```

    ## R version 4.6.1 (2026-06-24 ucrt)
    ## Platform: x86_64-w64-mingw32/x64
    ## Running under: Windows 11 x64 (build 26300)
    ## 
    ## Matrix products: default
    ##   LAPACK version 3.12.1
    ## 
    ## locale:
    ## [1] LC_COLLATE=Chinese (Traditional)_Taiwan.utf8 
    ## [2] LC_CTYPE=Chinese (Traditional)_Taiwan.utf8   
    ## [3] LC_MONETARY=Chinese (Traditional)_Taiwan.utf8
    ## [4] LC_NUMERIC=C                                 
    ## [5] LC_TIME=Chinese (Traditional)_Taiwan.utf8    
    ## 
    ## time zone: Asia/Taipei
    ## tzcode source: internal
    ## 
    ## attached base packages:
    ## [1] stats     graphics  grDevices utils     datasets  methods   base     
    ## 
    ## other attached packages:
    ## [1] tidyr_1.3.2   dplyr_1.2.1   ggplot2_4.0.4
    ## 
    ## loaded via a namespace (and not attached):
    ##  [1] vctrs_0.7.3        cli_3.6.6          knitr_1.52         rlang_1.3.0       
    ##  [5] xfun_0.62          otel_0.3.0         purrr_1.2.2        generics_0.1.4    
    ##  [9] S7_0.2.2           labeling_0.4.3     glue_1.8.1         htmltools_0.5.9   
    ## [13] scales_1.4.0       rmarkdown_2.32     grid_4.6.1         tibble_3.3.1      
    ## [17] evaluate_1.0.5     fastmap_1.2.0      yaml_2.3.12        lifecycle_1.0.5   
    ## [21] compiler_4.6.1     RColorBrewer_1.1-3 pkgconfig_2.0.3    rstudioapi_0.19.0 
    ## [25] farver_2.1.2       digest_0.6.39      R6_2.6.1           utf8_1.2.6        
    ## [29] tidyselect_1.2.1   pillar_1.11.1      magrittr_2.0.5     withr_3.0.3       
    ## [33] tools_4.6.1        gtable_0.3.6

*Word → R Markdown 練習文件｜教學用虛構資料*
