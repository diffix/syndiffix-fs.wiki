
# SynDiffix: Better synthetic data quality from smarter anonymization

This article presents [SynDiffix V1](https://github.com/diffix/syndiffix), a new approach to creating statistically-accurate and strongly anonymous synthetic data from structured data. SynDiffix is based on [Diffix](https://arxiv.org/abs/2201.04351) anonymization which was co-developed by the [Max Planck Institute for Software Systems](mpi-sws.org) (MPI-SWS) and the former [Aircloak GmbH](aircloak.com), and used in commercial settings. SynDiffix is developed by MPI-SWS and [Open Diffix](https://open-diffix.org).

Compared to [CTGAN](https://arxiv.org/pdf/1907.00503.pdf) and
[mostly.ai](https://mostly.ai/), the median performance of this first version of SynDiffix over a variety of datasets:

* is many times more accurate for single-column and column pair data accuracy,
* has comparable ML efficacy (better than CTGAN, worse than mostly.ai),
* and executes one to two orders of magnitude faster.

The following table shows how the median scores for SynDiffix compare to CTGAN and mostly.ai:

| How SynDiffix compares to: | CTGAN | mostly.ai |
| --- | --- | --- |
| Single-column data accuracy | 15x better | 5x better |
| Column-pair data accuracy | 45x better | 9x better |
| ML Efficacy | 70% better | 40% worse (though often better) |
| Execution time | 120x faster | 9x faster |

These improvements are possible because, compared to existing approaches to synthetic data, the anonymization principles behind SynDiffix are both fundamentally more sound and better integrated into the data synthesis architecture.

Besides these performance improvements, SynDiffix (using Diffix anonymization mechanisms) has stronger anonymity in-so-far-as there is a rare but certainly possible inference attack that works against CTGAN and mostly.ai but not against SynDiffix. During its six years of development, there has been ongoing thorough analyses of Diffix vulnerabilities, including two bounty programs, and at this time no effective attacks are known. Other than the attack mentioned here, we are also unaware of any effective attacks against CTGAN and mostly.ai.

This better anonymization leads to two important advantages:

1. For any given synthesis operation, SynDiffix is able to better push the boundaries of accuracy while remaining strongly anonymous. It is able to make fine-grained adjustments to precision and noise in different parts of the data to maximize accuracy.
2. It safely allows multiple different synthesis operations over the same data. SynDiffix remains anonymous even with multiple synthesis operations over different combinations of columns or different, overlapping ranges of the data, or for that matter repeated instances of the same synthesis operation.

We cannot overemphasize this second point. The ability to safely get multiple different views of the data, for instance focusing on individual columns or pairs of columns on one hand, or taking a view of many columns together on the other, is key to good data analysis. SynDiffix' dramatic improvement in data quality combined with the ability to get multiple views enables an entire class of new use cases for synthetic data; those that require basic statistical functions like count, sum, average, median, standard deviation, correlation, and so on. SynDiffix' improvement in execution time opens the door to interactive data exploration applications.

Indeed, SynDiffix' anonymization is strong enough that opening a SynDiffix query interface to the public is a realistic possibility. 

SynDiffix' smarter anonymization lays the foundation for [substantial improvements over version 1](#improvements-and-other-features) presented here. Our current approach to producing synthetic data for ML applications is frankly simplistic. We have a long list of improvements in mind, and are confident that we can go well beyond the ML efficacy of Generative Adversarial Network (GAN) learning approaches as well as continue to improve data quality and execution time.

In the following sections, we look at the [performance of SynDiffix V1](#performance-of-syndiffix-v1), describe its [underlying anonymization principles](#diffix-anonymization) (Diffix) and [how it synthesizes data](#syndiffix-over-diffix), briefly discuss the [inference attack on CTGAN and mostly.ai](#syndiffix-anonymity-versus-gan-anonymity) and why it doesn't work against SynDiffix, and end with a discussion of [what kinds of improvements we can expect](#improvements-and-other-features).

## Performance of SynDiffix V1

We start by looking at the performance of SynDiffix V1, and compare it with two current popular GAN-based alternatives, CTGAN and mostly.ai.

### Synthesis methods

We use the open source [SDV (Synthetic Data Vault)](https://docs.sdv.dev/sdv/) [implementation of CTGAN](https://docs.sdv.dev/sdv/single-table-data/modeling/synthesizers/ctgansynthesizer) from [Datacebo](https://datacebo.com). Note that we also tested other synthesizers from SDV, including Gaussian Copula, Copula GAN, and TVAE. We found CTGAN to be consistently the best of these (with TVAE a close second), and so show only results for CTGAN.

We use the commercial product [mostly.ai](https://mostly.ai) partly from convenience: they offer a free service. However, mostly.ai performs substantially and consistently better than CTGAN. Mostly.ai has received a total of $33M in funding and has roughly 50 employees.

CTGAN and SynDiffix were executed on the same hardware. mostly.ai was executed on mostly.ai servers.

> Note that we also did initial comparisons against the [synthpop](https://synthpop.org.uk/index.html) R package for synthetic data using the non-parametric CART method. While the utility of synthpop is extremely good, it has not really been designed for strong anonymity by [GDPR criteria](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf). We found cases of high-confidence singling-out and inference. Since we are interested only in methods with strong anonymization, we chose not to include synthpop in our analysis.

### Datasets

We compare the three techniques over 58 separate datasets:

* 15 are artificial 2-column datasets, 12 with 10K rows and 3 with 20K rows. They have a variety of continuous and categorical columns with varying marginal distributions and levels of dependence. ([Download here](https://mpi-sws.org/~francis/sampleDatasets/2columnDatasets.tar.gz))
* 24 are artificial 8-column datasets with 10K rows, also with a variety of types, distributions, and dependence. ([Download here](https://mpi-sws.org/~francis/sampleDatasets/8columnDatasets.tar.gz))
* 19 are based on real data taken from a variety of sources:

| Dataset | Rows | Columns | Source |
| --- | --- | --- | --- |
| adult | 32561 | 15 | [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| age-weight-sex | 3205 | 3 | [Kaggle Male and Female height and weight](https://www.kaggle.com/datasets/saranpannasuriyaporn/male-female-height-and-weight) |
| alarm | 20000 | 37 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| asia | 20000 | 8 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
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
| moers_bussgelder | 581429 | 12 | City of Moers, Germany (with synthesized plate numbers) |
| news | 39644 | 59 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| student_placements | 215 | 17 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| student_placements_pii | 430 | 18 |  [SDV](https://docs.sdv.dev/sdv/single-table-data/data-preparation/loading-data) |
| taxi-one-day | 440257 | 22 | NYC Taxi City Data |

Each of the above datasets can be downloaded from mpi-sws.org/~francis/sampleDatasets/<dataset_name>.tar.gz.

> Note that three datasets from SDV were not used, covtype, mnist12 and mnist28. Each of these datasets contain one-hot-encoded columns rather than the original pre-one-hot-encoded data. ML efficacy for SynDiffix on these tables was poor, and since in any event it would make more sense to synthesize the pre-one-hot-encoded tables, we excluded these.

### Measures

We use the [SDMetrics library](https://docs.sdv.dev/sdmetrics/) for marginal and pairs quality measures and ML efficacy measures. SDMetrics is also from Datacebo (the same group that produces the CTGAN synthesizer).

For its marginal column quality measures, SDMetrics uses the [Kolmogorov-Smirnov statistic](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/kscomplement) for continuous data, and the [Total Variation Distance](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/tvcomplement) for categorical data.

For its column pairs quality measures, SDMetrics uses a [Correlation Similarity](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/correlationsimilarity) score for continuous data, and a [Contingency Similarity](https://docs.sdv.dev/sdmetrics/metrics/metrics-glossary/contingencysimilarity) for categorical data.

The range of scores for both marginals and column pairs quality ranges from 0.0 (worst quality) to 1.0 (best quality). Note that a measure of 1.0 does not mean that the synthetic data is a perfect replica of the original data, and in particular does not necessarily imply weak anonymity.

SDMetrics measures ML efficacy by training an ML model over the synthetic data, and then measuring how well the model performs over a test dataset consisting of the original data. SDMetrics supports four models for binary classification, two models for multiclass classification (categorical data), and two models for regressions (continuous data). They are described [here](https://docs.sdv.dev/sdmetrics/metrics/metrics-in-beta/ml-efficacy-single-table).

The ML efficacy scores for binary and categorical data range from 0.0 (worst) to 1.0 (100% accuracy). A score of 1.0 for continuous data also means 100% accurate, but a bad score can be arbitrarily low (less than 0.0).

### Synthetic data samples

For all tests, the number of synthetic data samples produced is set to the number of rows in the original data.

SynDiffix V1 itself does not allow the user to choose how many data samples are produced: it always tries to model the original data completely (though the final number of rows in the synthetic data is not exactly the same as the original number of rows due to added noise). This limitation, however, is not fundamental to SynDiffix. It could be designed to produce fewer or more samples.

### High-accuracy synthesis (2-column tables)

We start by answering the question "how accurate is synthetic data when looking at a small number of columns?" This applies in cases where an analyst is interested in common statistics over specific columns of interest, as opposed to building ML prediction models over many columns. SynDiffix' anonymization method safely allows for multiple views of the same data, thus enabling this kind of statistical analytics.

A fundamental characteristic of any data anonymization is that increasing the number of columns decreases data accuracy. Measuring marginals or column pair accuracy from a table with many columns would therefore produce an overly pessimistic measure. It is for this reason that we limit ourselves to 2-column tables here.

The following figure gives an overview of the marginals and pairs data quality for all three methods. This is a standard Seaborn boxplot with 0, 25, 50, 75, and 100 percentile ticks plus outliers. The marginals and pairs measures were taken using the SDMetrics library for [quality reports](https://docs.sdv.dev/sdmetrics/reports/quality-report/single-table-api). The measures are for the *overall* marginals and pairs quality scores from SDMetrics.

![overviewfig1](https://github.com/diffix/syndiffix/assets/2162345/1a92ce5e-2f27-4e7e-8d83-c19c2166a81a)

This table presents the median marginals and pairs scores.

| Method | Median overall marginals quality | Median overall pairs quality |
| --- | --- | --- |
| CTGAN | 0.941 | 0.955 |
| mostly.ai | 0.981 | 0.991 |
| SynDiffix | 0.996 | 0.999 |

This table gives the improvement in quality of SynDiffix over CTGAN and mostly.ai measured as `(1-method_score)/(1-syndiffix_score)`, where `method_score` is the score of CTGAN or mostly.ai. As an example, a score is 0.99 is 2x more accurate than a score of 0.98, and a score of 0.995 is 4x more accurate than a score of 0.98. 

| Method | Marginals improvement | Pairs improvement |
| --- | --- | --- |
| CTGAN | 14.75 | 45 |
| mostly.ai | 4.75 | 9 |

In all of these measures, we see that SynDiffix is far more accurate than mostly.ai, which is in turn far more accurate than CTGAN.

To get a better sense of what these measures mean, the following figure plots the actual synthetic data for one of the 2-column datasets (`2dimAirportcluster.csv`). The black points are the original data, and the blue-green points are the synthetic data (these plots are generated by SDMetrics).

![overviewfig2](https://github.com/diffix/syndiffix/assets/2162345/8c1bb480-5815-499a-8209-884c8766ee80)

From this we see that only a 2% or 3% difference in the quality score represents a large difference in the synthetic data quality. How much this impacts the analytic task at hand depends on the task itself, but the difference could often be important.


### ML Efficacy

To test ML efficacy, we start by finding all of the cases where ML models over the original data perform well, having an SDMetrics score of 0.8 or better. The synthetic data ML efficacy measures are based on these high-quality cases only. This avoids negatively biasing the synthetic data efficacy measure with models that don't work well in any event.

The following plots all of the individual efficacy measures (one model on one target column) as boxplots. The plot on the right further separates the data into models for binary, categorical, and continuous columns.

![overviewfig3](https://github.com/diffix/syndiffix/assets/2162345/e4af83fb-976c-4375-b37e-83fcbfb612b8)

The following table gives the median ML efficacy score and the improvement of SynDiffix compared to the other methods.

| Method | Median ML efficacy | SynDiffix improvement |
| --- | --- | --- |
| CTGAN | 0.500 | 1.68 |
| mostly.ai | 0.823 | 0.59 |
| SynDiffix (focus) | 0.702 | --- |

Note that the SynDiffix method in the plots above is labeled `syndiffix_focus`. This refers to a "focused" mode of SynDiffix whereby the user can specify which column will be the target of the ML model. This improves the ML efficacy for that model relative to the "general" mode of SynDiffix, which does not favor any particular column.

There are two things to note about these results. First, mostly.ai performs about 40% better than SynDiffix, which in turns performs about 70% better than CTGAN. Second, all of the methods often perform quite poorly.

While the median score of mostly.ai is better than SynDiffix, an important question is whether, for any given model, mostly.ai is always better than SynDiffix. The following scatterplot compares the SynDiffix and mostly.ai ML efficacy score for each model. (The red line shows where SynDiffix equals mostly.ai.)

![overviewfig4](https://github.com/diffix/syndiffix/assets/2162345/e699878f-6744-444e-abb9-de958d691757)

What we see is that SynDiffix often scores better than mostly.ai. In 28% of the models (98 out of 350 total), SynDiffix scored better than mostly.ai. On the other hand, if we restrict ourselves to only those models where either mostly.ai or SynDiffix scored at least 0.8, then SynDiffix scores better in only 17% of the models (31 of 179).

Nevertheless, at a minimum, this suggests that there are cases where, for ML modeling use cases, it makes sense to synthesize with SynDiffix rather than mostly.ai. As of this writing we don't have a particularly good understanding of why SynDiffix performs poorly or well for ML modeling. Our first version uses simple ideas, and we believe that there is considerable room for improvement.

### Execution time

Boxplots of the execution times are shown here, for 2-column, 8-column, and real datasets. Execution times are measured from after the original data is loaded to before the synthesized data is output. Note the log scale.

![overviewfig5](https://github.com/diffix/syndiffix/assets/2162345/df5792ec-8fff-45f8-9769-3e0fff8e383e)

Across datasets sets of different sizes and shapes, SynDiffix is consistently almost an order of magnitude faster than mostly.ai, and two orders of magnitude faster than CTGAN.

As the following scatterplot comparing SynDiffix and mostly.ai execution times shows, SynDiffix' speed advantage is consistent across time scales.

![overviewfig6](https://github.com/diffix/syndiffix/assets/2162345/59acf918-7777-4bf8-bde0-cfd515c431c3)

> (It is on our TODO list to add memory usage measures.)


## Diffix Anonymization

SynDiffix is built on the anonymization mechanisms of Diffix. To understand SynDiffix anonymization, it is useful to first understand Diffix anonymization. The Elm version of Diffix is [documented here](https://arxiv.org/abs/2201.04351), including a thorough analysis of its anonymity. A variety of open source [tools running Diffix Elm](https://www.open-diffix.org/en/play/) are released by the [Open Diffix](https://www.open-diffix.org/) project.

Diffix is a query-based anonymization mechanism: users can submit any number of queries to Diffix, and the answers are anonymous even when the user attempts to combine multiple queries to try to break anonymity. Diffix uses a limited subset of SQL for its query language, and Elm is substantially more limited than prior versions of Diffix.

The target use case for Diffix is the release of aggregated data (also known as tabular data). If a user tries to release data pertaining to too few individuals, Diffix suppresses the output. The only way to get useful data from Diffix is to request aggregates that are large enough to avoid suppression. For instance, asking for exact salaries may lead to excessive suppression, whereas asking for salaries in aggregates of $10,000 avoids suppression except for the highest salaries.

To use Diffix effectively, a user needs to explore different-sized aggregates to find a good balance between precision and distortion (suppression and noise). This process works fine, but it can be tedious and time consuming.

SynDiffix relieves the user of this task by automating the exploration of aggregates, and then presenting the results as synthetic data (also known as microdata) instead of aggregates. Nevertheless, *under the hood*, SynDiffix is working with Diffix aggregates.

### Diffix Mechanisms

Here we briefly overview the set of anonymization mechanisms used by Diffix. We use the term *protected entity* to refer to the thing whose anonymity is being protected by Diffix. This is normally an individual person, but could be a mobile phone, a car, a household, or even a company.

A key characteristic of Diffix is that it recognizes which rows are associated with which protected entities (mostly.ai does this too). This association is a configuration parameter. With the exception of datasets with one row per protected entity (e.g. census or other survey data) Diffix requires that the column that identifies the protected entity be configured. Indeed, Diffix can protect multiple different protected entities (mostly.ai cannot), for instance sender and receiver of a financial transaction, doctor and patient, or user and device.

**Aggregation:** Diffix only releases data as aggregates, for instance counts, sums, or averages. (SynDiffix uses only row count aggergates from Diffix, so in what follows we refer to aggregate values as simply counts.)

**Suppression:** Diffix monitors the number of distinct protected entities in each aggregate, and suppresses those with too few.

**Noise:** Diffix distorts counts. For instance, a count of 28 might be modified to 30.

**Proportional noise:** The amount of noise added to counts is based on how much any given protected entity contributes to the count. The amount of noise is enough to hide the presence of any given user (after flattening).

**Sticky noise:** Any given aggregate, which may appear in the outputs of multiple queries, always has the same noise. This prevents the noise from being averaged away when the aggregate appears in multiple different outputs.

**Sticky layered noise:** Indeed there are two sticky noise values added to a count. One is defined by the columns and the value range (e.g. salaries between $10K and $20K). The other is defined by the distinct set of protected entities that contribute to the aggregate.

**Outlier flattening:** The row count contributed by a small number of extreme contributors is reduced before proportional noise is computed. This is done per aggregate, not just once globally. Flattening avoids situations where the amount of noise itself would otherwise reveal the presence of extreme contributors. The amount of reduction is enough to make the contribution similar to less extreme heavy contributors. This is similar to top and bottom coding.

**Noisy thresholds:** All thresholds (for instance the suppression threshold) are themselves noisy (and sticky) rather than hard-coded.

[This article](https://www.open-diffix.org/en/blog/diffix-elm-automates-what-statistics-offices-have-been-doing-for-decades/) contains a simple and intuitive description of the most important of these mechanisms.

### Just enough distortion

These mechanisms are deployed with a goal towards minimizing the amount of distortion while still providing strong anonymity protection. [This paper](https://arxiv.org/abs/2201.04351) describes in detail how we determine how much distortion is enough. The anonymity criteria used in this analysis is the same as those defined by [EU Article 29 Data Protection Working Party Opinion on Anonymization Techniques](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf), singling-out, linkability, and inference.

The average suppression threshold can be as low as four protected entities.

The (normally distributed) noise for aggregates with one protected entity per row can have a standard deviation as low as two.

In other words, Diffix can drill quite deeply into the data while still providing strong anonymity.

## SynDiffix over Diffix

Diffix itself is quite mature, having gone through multiple iterations over six years, been used in demanding commercial settings, been evaluated by Data Protection Officers (DPO) and one Data Protection Authority (DPA) as being GDPR compliant, and having gone through rigorous internal privacy analyses as well as two bounty programs.

The goal of SynDiffix is to exploit the anonymization properties of Diffix as much as possible while being much easier to use than Diffix.

A core design concept of SynDiffix is that, once the data is anonymized with Diffix mechanisms, then any operation over the anonymized data is safe.

At the core of SynDiffix are two main operations:

1. Automate the process of **finding good aggregates** so that the user doesn't have to do it. The discovered aggregates strike a good balance between precision and distortion, and are more precise where data is dense. This is done both for individual columns and combinations of columns. Diffix anonymization mechanisms are applied to these aggregates (suppression is enforced, sticky noise is added, and so on).
2. **Generate microdata** from the aggregates by assigning values within the range defined by the aggregates.

The first operation doesn't scale well with the number of columns, and so the find-aggregates-generate-microdata functions are embedded in a higher-level process that partitions a high-dimension (many columns) table into multiple lower-dimension tables. It finds aggregates and generates microdata for each of the lower-dimension tables, and then stitches the microdata tables together to create the complete synthetic data table.

![overviewfig8](https://github.com/diffix/syndiffix/assets/2162345/52408387-555a-4f5a-ba37-508afc119ff3)

### Finding good aggregates

For individual columns (one dimension), good aggregates are discovered by building a binary tree. At each branch, the range of data is cut in half. (Note that text values are converted to integers to build the tree.)

The tree is truncated when either the count (number of rows) in a node falls below a threshold, or a node would be suppressed according to Diffix anonymity rules. Note that these binary trees are not balanced. They are deeper and more precise where data is denser. This allows us to maximize precision while adhering to Diffix anonymization rules.

To discover good aggregates for a pair of columns (two dimensions), a 4-branch tree is built. At each branch, the range of each column is cut in half. The same truncation rules are applied to the 2-dimension tree. As a result, the tree is not as deep as the corresponding 1-dimensional trees, and is therefore less precise.

In order to assign values proportional to the 2-dimensional aggregates, but with better precision than the 2-dimensional aggregate allows by itself, we use information from both the 2-dimensional tree and the corresponding 1-dimensional trees. This is illustrated in the example below.

![overviewfig7](https://github.com/diffix/syndiffix/assets/2162345/8f19e0c1-42fb-49b6-aab5-55ceba0ccbf8)

This figure shows portions of a 2-dimensional tree for columns C1 and C2, and the corresponding 1-dimensional trees for C1 and C2. We know from the 2-dimensional node on the left that we want to assign 42 rows (noisy count) to C1 range 0-4, and C2 range 24-32. In the absence of information from the 1-dimensional trees, one could simply assign values uniformly across the two ranges. However, from the C1 tree, we can see that values are assigned to range 0-2 with higher probability (76%) than to range 2-4 (24%). Likewise we learn from the C2 tree that assignments to C2 range 24-28 are more likely than to 28-32. We can therefore use the more precise 1-dimensional information to *refine* the 2-dimensional node into four 2-dimensional nodes with better precision.

This same concept applies at higher dimensions. 2-dimension trees can refine 3-dimension trees, and so on.

Because each individual tree is anonymous, the process of refinement does not weaken anonymity. Note also that the refinement process introduces additional error. It may not be, for instance, that the 77%/23% ratio for C2 ranges 24-28/28-32 hold perfectly at the two 2-dimensional nodes shown. 

This added error leads to poorer accuracy with each additional dimension. Furthermore, high-dimension trees, with refinement from each lower-dimension tree, has an exponential scaling problem.

### Partitioning into multiple lower-dimensional tables

Because of the reduced accuracy and increased computational cost of high-dimension trees, we need to partition a high-dimension table into multiple smaller-dimension sub-tables, assign microdata, and then stitch the resulting sub-tables back together.

The problem with this partitioning is that, when two columns are in separate sub-tables, then we lose information about how they relate to each other. If the two columns are in any event completely independent, then there is no information to lose. The higher the dependency, however, the more information lost.

We therefore want to place dependent column pairs in the same sub-table as much as possible. To do this, we must have a way of measuring pair-wise dependence, and this way must itself be anonymous so that the selection of sub-tables itself does not inadvertently reveal private information.

To measure pair-wise dependence, we build every 1-dimension and 2-dimension tree. We then run a chi-square independence test on the nodes in the trees. Since each tree is anonymous, the result of the chi-square test is likewise anonymous.

In assigning sub-tables, we take several, sometimes conflicting, criteria into account.

* Sub-tables should not have have too many columns
* High-dependence columns pairs should be in the same sub-table
* Unless there is almost no dependence between columns in two different sub-tables, there should be some column overlap (two sub-tables should have one or more shared columns). This preserves some of the correlation between sub-tables.

### Assigning microdata

After the refinement process, an N-dimensional tree will have a set of nodes, each with a range or single value associated with each of the node's dimensions, and with an associated count.

For each node, we create a number of rows equal to the count. The value of each column in the row is selected randomly if a range, or assigned as the single value otherwise.

### Stitching together sub-tables

After microdata assignment, there will be one or more sub-tables each with one or more columns.

If two sub-tables share one or more columns, then the sub-tables are stitched by pairing a row in one sub-table with a row in the other sub-table where the values of the overlapping columns are most similar. If the shared-column values don't exactly match, then values may chosen from either sub-table. The paired rows are concatenated.

If a sub-table has no common columns with other sub-tables, then its rows are randomly paired with rows from another sub-table and concatenated.

## SynDiffix anonymity versus GAN anonymity

CTGAN and mostly.ai use a GAN approach to data synthesis. The key idea is to run a series of approximations of the original data, with each approximation getting closer to replicating the real data. The process terminates, however, before the original data is exactly replicated (i.e. before over-fitting).

This GAN approach accomplishes two important common anonymization properties:
1. It modifies or hides rare values.
2. It effectively adds noise in the sense that counts of categorical values, or counts of rows in a histogram of numeric values, no longer have exact counts.

These are both powerful properties, and can be found in virtually every strong anonymization system (including SynDiffix, which hides rare values through aggregation, and adds noise explicitly). For almost any practical use case, GAN-based anonymization by itself is sufficiently strong so long as over-fitting is avoided.

Nevertheless, GAN-based anonymization in and of itself is not inherently anonymous. For this reason, mostly.ai applies additional anonymizing mechanisms to the dataset as a pre-processing step.

An example of this is what mostly.ai calls **[Extreme Sequence Length Protection](https://mostly.ai/synthetic-data-platform/features)**. This protects against revealing information about data subjects that have an extreme number of rows in an event (i.e. time-series) dataset. This could allow an attacker to infer an attribute of the data subject by observing an unusual number of rows associated with that attribute.

CTGAN doesn't protect against this, and indeed in simple tests on artificial data, we could reliably run such an inference attack.

Because mostly.ai checks for this globally, they can miss cases where a data subject does not have an extreme number of rows relative to the full dataset, but does have an extreme number of rows relative to a portion of the dataset. Imagine, for instance, a medical dataset covering multiple hospitals, where a data subject has an extreme number of rows relative to a given hospital, but not relative to data subjects in other hospitals. One might be able to infer an attribute of that user by looking only at synthetic data for that hospital. We could reliably run this attack against mostly.ai using artificial data.

SynDiffix has an analogous protection mechanism, flattening. Flattening, however, is applied at every node in every tree generated by SynDiffix. As a result, a correctly configured SynDiffix is not vulnerable to any form of this attack.

We wish to stress that this **does not** mean that CTGAN or mostly.ai are not anonymous practically speaking. The probability that a user might run this attack for malicious purposes is exceedingly small. Such a thing would require:

1. That the dataset has the condition (rare).
2. That a user would know that the conditions exists and the identity of the associated data subject (rare, requires knowledge of both the data subjects number of rows and the fact that all other data subjects do not have a large number of rows).
3. That in spite of having this knowledge the user would nevertheless not know the attribute that can be discovered because of the condition.
4. That the user would have an interest in learning the attribute.
5. That the user would know that the attribute can be discovered with this method.

That all these conditions would exist even once seems remote, much less exist often. The point we want to make here is not that GAN-based approaches have weak anonymity from a practical perspective, but that integrating strong anonymization mechanisms throughout the data-modeling process is an even sounder approach to synthetic data.

## Improvements and other features

Development on SynDiffix started in late 2022. In 10 months, we've gone from initial concept to a working implementation that far outperforms best-in-class commercial and open source designs in data accuracy, and comes close in ML modeling efficacy.

We've gone through a process of designing mechanisms, testing and finding issues, and re-designing. This process is by no means over. The current design is really just a snapshot in the middle of that process. The design is pretty good, but we believe there is significant room for improvement. For each of the steps of the process (tree building, refining, dependence measuring, sub-table selection, microdata assignment, and stitching), we have ideas on how to improve on all of these steps.

SynDiffix' approach to anonymization makes it well-suited for adding additional features safely. A core design principle for adding new features to Diffix is that, so long as the identity of protected entities is preserved in the new feature, then the basic Diffix anonymization mechanisms (suppression, proportional sticky noise, etc.) will protect the entities.

An example of this is automatically capturing the structure of a text column while ensuring anonymity. One good reason for doing this is to make synthetic data more realistic as test data (without having to manually specify the structure, as is typical today). In principle, SynDiffix could run anonymized queries over text properties, like substrings, string lengths, and frequency of characters. In this way, SynDiffix could automatically discover structure like the part of the credit card that identifies the carrier, and represent that structure statistically (i.e. more Visa numbers than American Express). Because the underlying structure and statistics of the text is determined in an anonymized fashion, post-processing can be freely done without regard for anonymization.

Among the features that could be safely added to SynDiffix are:

* More datatypes such as geographic and the full spectrum of datetime (currently we support numeric, text, and some datetime).
* Hierarchical categories.
* Auto-discovery of constraints between columns (e.g. start time is always less than end time).
* Better "look and feel" of data (same numeric precision as in original data, good distribution of text lengths, character frequency, and so on).
* Auto-discovery of structure in text.
* Accurate reconstruction of time-series data, including time between events and constraints between events (follow-up visit always comes after initial visit).
* Accurate statistics accross the protected entity population (e.g. what fraction of individuals are responsible for 90% of violent crime).

In short, SynDiffix is a better basis for synthetic data, and has the potential to increase use cases for synthetic data as well as make synthetic data easier to create.

