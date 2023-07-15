## Performance of SynDiffix

We start by looking at the performance of SynDiffix, and compare it with two current popular GAN-based alternatives, CTGAN and mostly.ai.

### Synthesis methods

We use the open source [SDV (Synthetic Data Vault)](https://docs.sdv.dev/sdv/) [implementation of CTGAN](https://docs.sdv.dev/sdv/single-table-data/modeling/synthesizers/ctgansynthesizer) from [Datacebo](https://datacebo.com). Note that we also tested other synthesizers from SDV, including Gaussian Copula, Copula GAN, and TVAE. We found CTGAN to be consistently the best of these (with TVAE a close second), and so show only results for CTGAN.

We use the commercial product [mostly.ai](https://mostly.ai) partly from convenience: they offer a free service. However, mostly.ai performs substantially and consistently better than CTGAN. Mostly.ai has received a total of $33M in funding and has roughly 40 employees.

CTGAN and mostly.ai were run with the default settings (300 epochs for CTGAN, 200 epochs and the "Medium" model size for mostly.ai). Syndiffix was also run on its default settings.

CTGAN and SynDiffix were executed on the same hardware. mostly.ai was executed on mostly.ai servers.

> Note that we also did initial comparisons against the [synthpop](https://synthpop.org.uk/index.html) R package for synthetic data using the non-parametric CART method. While the utility of synthpop is extremely good, it has not really been designed for strong anonymity by [GDPR criteria](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf). We found cases of high-confidence singling-out and inference. Since we are interested only in methods with strong anonymization, we chose not to include synthpop in our analysis.

### Datasets

We compare the three techniques over two separate sets of data:

* 24 artificial 2-column datasets, 12 with 7K rows and 12 with 28K rows. They have a variety of continuous and categorical columns with varying marginal distributions and levels of inter-column dependence. Each group of 12 has the same set of distributions: the only difference is the larger number of rows. These are used for marginal and pairs quality measures. ([Download here](https://mpi-sws.org/~francis/sampleDatasets/2columnDatasets.tar.gz))
* 14 based on real data taken from a variety of sources. These are used for ML efficacy measures:

| Dataset | Rows | Columns | Source |
| --- | --- | --- | --- |
| adult | 32561 | 15 | [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| age-weight-sex | 3205 | 3 | [Kaggle Male and Female height and weight](https://www.kaggle.com/datasets/saranpannasuriyaporn/male-female-height-and-weight) |
| alarm | 20000 | 37 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| BankChurners | 10127 | 22 | [Kaggle Bank Churners](https://www.kaggle.com/code/gilrolnik/bank-churners) |
| census | 299285 | 41 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| census_extended | 65122 | 19 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| child | 20000 | 20 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| credit | 284807 | 30 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| expedia_hotel_logs | 1000 | 25 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| fake_hotel_guests | 1000 | 9 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| insurance | 20000 | 27 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| intrusion | 494021 | 41 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| KRK_v1 | 1000 | 9 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| taxi-one-day | 440257 | 22 | NYC Taxi City Data |

Each of the above datasets can be downloaded from mpi-sws.org/~francis/sampleDatasets/<dataset_name>.tar.gz.

### Measures

We use the [SDMetrics library](https://docs.sdv.dev/sdmetrics/) for marginal and pairs quality measures and ML efficacy measures. SDMetrics is also from Datacebo (the same group that produces the CTGAN synthesizer).

For its marginal column quality measures, SDMetrics uses the [Kolmogorov-Smirnov statistic](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/kscomplement) for continuous data, and the [Total Variation Distance](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/tvcomplement) for categorical data.

For its column pairs quality measures, SDMetrics uses a [Correlation Similarity](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/correlationsimilarity) score for continuous data, and a [Contingency Similarity](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/contingencysimilarity) for categorical data.

The range of scores for both marginals and column pairs quality ranges from 0.0 (worst quality) to 1.0 (best quality). Note that a measure of 1.0 does not mean that the synthetic data is a perfect replica of the original data, and in particular does not necessarily imply weak anonymity.

To measure ML efficacy, we split the initial dataset into randomly selected `original` and `test` datasets at a ratio of 70/30. We generate a synthetic dataset from the original dataset.

SDMetrics measures ML efficacy by training an ML model over the synthetic data, and then measuring how well the model performs over the test dataset. SDMetrics supports four models for binary classification, two models for multiclass classification (categorical data), and two models for regressions (continuous data). They are described [here](https://docs.sdv.dev/sdmetrics/metrics/metrics-in-beta/ml-efficacy-single-table).

The ML efficacy scores for binary and categorical data is the [F1 test score](https://en.wikipedia.org/wiki/F-score), which combines precision and recall, and ranges from 0.0 (worst) to 1.0 (perfect). The ML efficacy score for continuous data is the [Coefficient of determination](https://en.wikipedia.org/wiki/Coefficient_of_determination). A score of 1.0 for means 100% accurate, but a bad score can be arbitrarily low (less than 0.0).

### Synthetic data samples

For all tests, the number of synthetic data samples produced is set to the number of rows in the original data.

SynDiffix itself does not allow the user to choose how many data samples are produced: it always tries to model the original data completely (though the final number of rows in the synthetic data is not exactly the same as the original number of rows due to added noise). This limitation, however, is not fundamental to SynDiffix. It could be designed to produce fewer or more samples.

### High-accuracy synthesis (2-column tables)

We start by answering the question "how accurate is synthetic data when looking at a small number of columns?" This applies in cases where an analyst is interested in common statistics over specific columns of interest, as opposed to building ML prediction models over many columns. SynDiffix' anonymization method safely allows for multiple views of the same data, thus enabling this kind of statistical analytics.

A fundamental characteristic of any data anonymization is that increasing the number of columns decreases data accuracy. Measuring marginals or column pair accuracy from a table with many columns would therefore produce an overly pessimistic measure. It is for this reason that we limit ourselves to 2-column tables here.

The following figure gives an overview of the marginals and pairs data quality for all three methods. This is a standard Seaborn boxplot with 0, 25, 50, 75, and 100 percentile ticks plus outliers. The marginals and pairs measures were taken using the SDMetrics library for [quality reports](https://docs.sdv.dev/sdmetrics/reports/quality-report/single-table-api). The measures are for the *overall* marginals and pairs quality scores from SDMetrics.

![overviewfig1](https://github.com/diffix/syndiffix/assets/2162345/fccdfc98-eb3c-4abf-84ba-d79ab6ce5794)

This table presents the median marginals and pairs overall quality scores (for the 7k and 28k datasets combined).

| Method | Marginal Data Quality | Pairs Data Quality |
| --- | --- | --- |
| CTGAN | 0.958 | 0.950 |
| mostly.ai | 0.983 | 0.992 |
| SynDiffix | 0.996 | 0.999 |

This table gives the improvement in quality of SynDiffix over CTGAN and mostly.ai measured as `(1 - method1_score)/(1 - method2_score)`, where `method1_score` is the better of the two scores being compared.

| Method | Marginals Improvement | Pairs Improvement |
| --- | --- | --- |
| CTGAN | 12.0 | 79.2 |
| mostly.ai | 4.8 | 12.6 |

In all of these measures, we see that SynDiffix is far more accurate than mostly.ai, which is in turn far more accurate than CTGAN.

To get a better sense of what these measures mean, the following figure plots the actual synthetic data for one of the 28k row, 2-column datasets (`2dimAirportcluster.csv`). The black points are the original data, and the blue-green points are the synthetic data (these plots are generated by SDMetrics).

![overviewfig2](https://github.com/diffix/syndiffix/assets/2162345/d4959b05-3fdb-46c0-a973-c47ac2b06800)

From this we see that a very small difference in the quality score represents a large difference in the synthetic data quality. How much this impacts the analytic task at hand depends on the task itself, but the difference could often be important.

> TODO: These SDMetrics quality scores are overly compressed into the high end, which is perhaps good for marketing but not ideal for understanding data quality.

### ML Efficacy

To test ML efficacy, we start by finding all of the cases where ML models over the original data perform well, having an SDMetrics score of 0.8 or better. The synthetic data ML efficacy measures are based on these high-quality cases only. This avoids negatively biasing the synthetic data efficacy measure with models that don't work well in any event.

The following plots all of the individual efficacy measures (one model on one target column) as boxplots. The plot on the right further separates the data into models for binary, categorical, and continuous columns.

![overviewfig3](https://github.com/diffix/syndiffix/assets/2162345/473329b2-5817-45ab-93ef-ff25a63ae48c)

The following table gives the median ML efficacy score and the improvement of SynDiffix compared to the other methods for the real datasets.

| Method | Median ML efficacy | SynDiffix improvement |
| --- | --- | --- |
| CTGAN | 0.800 | 1.71 |
| mostly.ai | 0.928 | -1.62 |
| SynDiffix (focus) | 0.883 | --- |

Note that the SynDiffix method in the plots above is labeled `syndiffix_focus`. This refers to a "focused" mode of SynDiffix whereby the user can specify which column will be the target of the ML model. This improves the ML efficacy for that model relative to the "general" mode of SynDiffix, which does not favor any particular column.

Mostly.ai efficacy score is 60% more accurate than SynDiffix', which is in turn 70% more accurate than CTGAN.

### Execution time

Boxplots of the execution times are shown here, for 2-column and real datasets. Execution times are measured from after the original data is loaded to before the synthesized data is output. Note the log scale.

![overviewfig5](https://github.com/diffix/syndiffix/assets/2162345/ca3bb9f5-dc85-4403-a868-8cb2b2fc04db)

Across datasets sets of different sizes and shapes, SynDiffix is consistently almost an order of magnitude faster than mostly.ai, and two orders of magnitude faster than CTGAN.

> (It is on our TODO list to add memory usage measures.)