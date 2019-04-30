----
title: "FRESA_DEMO"
author: "José Tamez-Peña"
date: "April 26, 2019"
output: 
  word_document: 
    toc: yes
  pdf_document: 
    fig_caption: yes
    number_sections: yes
    toc: yes
editor_options: 
  chunk_output_type: console
---
```{r setup, include=FALSE}
knitr::opts_chunk$set(collapse = TRUE, warning = FALSE, message = FALSE,comment = "#>")

```

#Demo of CrossValidation and Binary Benchmarking

```{r functions,echo = FALSE }
library("FRESA.CAD")
```

## Data loading and preparation

In this demo, we will use the colon data set from the "rda" package

```{r}
# Load the colon data form the rda package
data(colon,package = "rda")
#FRESA.CAD requires a data frame. One of the columns must be the class
Colon <- as.data.frame(cbind(Class = colon.y, colon.x))
#The class should be 0 for controls and 1 for cases
Colon$Class <- Colon$Class - 1
```

## Cross-Validation of a QDA classifier

The colon cancer dataset has 62 observations and 2000 features.
I will cross-validate (CV) a quadratic discriminant analysis (QDA) classifier that predicts the presence of cancer.
Before estimating the QDA parameters a univariate filter based on the Wilcoxon-test will select the top 15 features. (25% of the 62 samples, with a Pearson correlation lower than 0.95) 

The CV will use 80% of the samples for training, and 20% will be a holdout for validation.

The CV will be repeated 75 times; hence, on average each sample will have 15 estimations.

```{r, results = "hide", dpi=600, fig.height= 6.0, fig.width= 8.0}
# Cross validate a QDA classifier using only the top ranked features
QDAcv <- randomCV(Colon,"Class",
                  MASS::qda,trainFraction = 0.8,
                  repetitions = 75,
                  featureSelectionFunction = univariate_Wilcoxon,
                  featureSelection.control = list(limit = 0.25,thr = 0.95))

```

## Report the cross-validation performance

```{r, results = "asis", dpi=600, fig.height= 6.0, fig.width= 8.0}
# Evaluating the test performance of the QDA classifier
par(mfrow = c(1,1),cex = 1.0);

QDAtestStats <- predictionStats_binary(QDAcv$medianTest,
                                      plotname = "QDA CV",cex = 0.9)

pander::pander(QDAtestStats$berror,caption = "Balanced Error",round = 3 )
pander::pander(QDAtestStats$ClassMetrics,caption = "Classification Performance",round = 3)

```

## Compare the QDA CV with other classifiers

```{r, results = "hide", dpi=600, fig.height= 8.0, fig.width= 8.0}

#comparing the cross validation to standard classifiers
par(mfrow = c(2,2),cex = 0.45);
ClassBenchmark <- BinaryBenchmark(referenceCV = QDAcv,
                         referenceName = "QDA",
                         referenceFilterName = "Wilcoxon_25")
par(mfrow = c(1,1),cex = 1.0);

```


## Reporting the results of the Benchmark procedure

```{r, results = "asis", dpi=600, fig.height= 6.0, fig.width= 8.0}
#ploting the results
par(mfrow = c(2,1),cex = 1.0)
prBenchmark <- plot(ClassBenchmark)
par(mfrow = c(1,1),cex = 1.0)
pander::pander(prBenchmark$metrics,caption = "Clasifier Performance",round = 4)
pander::pander(prBenchmark$metrics_filter,caption = "Average Filter Performance",round = 3)

```

