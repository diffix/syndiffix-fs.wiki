# SynDiffix: Better synthetic data quality from smarter anonymization

# Part 1: Performance, key concepts, and future enhancements

This two-part article presents [SynDiffix V1](https://github.com/diffix/syndiffix), a new approach to creating statistically-accurate and strongly anonymous synthetic data from structured data. SynDiffix is based on [Diffix](https://arxiv.org/abs/2201.04351) anonymization which was co-developed by the [Max Planck Institute for Software Systems](mpi-sws.org) (MPI-SWS) and the former [Aircloak GmbH](aircloak.com), and used in commercial settings. SynDiffix is developed by MPI-SWS and [Open Diffix](https://open-diffix.org).

Compared to [CTGAN](https://arxiv.org/pdf/1907.00503.pdf) and
[mostly.ai](https://mostly.ai/), the median performance of this first version of SynDiffix over a variety of datasets:

* is many times more accurate for single-column and column pair data accuracy,
* has somewhat worse ML efficacy (better than CTGAN, worse than mostly.ai),
* and executes one to two orders of magnitude faster.

The following table shows how the median scores for SynDiffix compare to CTGAN and mostly.ai:

| How SynDiffix compares to: | CTGAN | mostly.ai |
| --- | --- | --- |
| Single-column data accuracy | 15x better | 5x better |
| Column-pair data accuracy | 45x better | 9x better |
| ML Efficacy | 69% better | 30% worse (though often better) |
| Execution time | 120x faster | 9x faster |

These improvements are possible because, compared to existing approaches to synthetic data, the anonymization principles behind SynDiffix are both fundamentally more sound and better integrated into the data synthesis architecture.

Besides these performance improvements, SynDiffix (using Diffix anonymization mechanisms) has stronger anonymity in-so-far-as there is a rare but certainly possible inference attack that works against CTGAN and mostly.ai but not against SynDiffix. During its six years of development, there has been ongoing thorough analyses of Diffix vulnerabilities, including two bounty programs, and at this time no effective attacks are known. Other than the attack mentioned here, we are also unaware of any effective attacks against CTGAN and mostly.ai.

This better anonymization leads to two important advantages:

1. For any given synthesis operation, SynDiffix is able to better push the boundaries of accuracy while remaining strongly anonymous. It is able to make fine-grained adjustments to precision and noise in different parts of the data to maximize accuracy.
2. It safely allows multiple different synthesis operations over the same data. SynDiffix remains anonymous even with multiple synthesis operations over different combinations of columns or different, overlapping ranges of the data, or for that matter repeated instances of the same synthesis operation.

We cannot overemphasize this second point. The ability to safely get multiple different views of the data, for instance focusing on individual columns or pairs of columns on one hand, or taking a view of many columns together on the other, is key to good data analysis. SynDiffix' dramatic improvement in data quality combined with the ability to get multiple views enables an entire class of new use cases for synthetic data; those that require basic statistical functions like count, sum, average, median, standard deviation, correlation, and so on. SynDiffix' improvement in execution time opens the door to interactive data exploration applications.

Indeed, SynDiffix' anonymization is strong enough that opening a SynDiffix query interface to the public is a realistic possibility. 

SynDiffix' smarter anonymization lays the foundation for [substantial improvements over version 1](#improvements-and-other-features) presented here. Our current approach to producing synthetic data for ML applications is frankly simplistic. We have a long list of improvements in mind, and are confident that we can go well beyond the ML efficacy of Generative Adversarial Network (GAN) learning approaches as well as continue to improve data quality and execution time.

In the following sections of Part 1, we look at the [performance of SynDiffix V1](#performance-of-syndiffix-v1), describe the [key anonymization concepts](syndiffix-exploits-diffix-anonymization), briefly discuss the [inference attack on CTGAN and mostly.ai](#syndiffix-anonymity-versus-gan-anonymity) and why it doesn't work against SynDiffix, and end with a discussion of [what kinds of improvements we can expect](#improvements-and-other-features).

[Part 2](syndiffix-part-2) explores SynDiffix and Diffix anonymization mechanisms in more detail.

## Performance of SynDiffix V1

We start by looking at the performance of SynDiffix V1, and compare it with two current popular GAN-based alternatives, CTGAN and mostly.ai.

### Synthesis methods

We use the open source [SDV (Synthetic Data Vault)](https://docs.sdv.dev/sdv/) [implementation of CTGAN](https://docs.sdv.dev/sdv/single-table-data/modeling/synthesizers/ctgansynthesizer) from [Datacebo](https://datacebo.com). Note that we also tested other synthesizers from SDV, including Gaussian Copula, Copula GAN, and TVAE. We found CTGAN to be consistently the best of these (with TVAE a close second), and so show only results for CTGAN.

We use the commercial product [mostly.ai](https://mostly.ai) partly from convenience: they offer a free service. However, mostly.ai performs substantially and consistently better than CTGAN. Mostly.ai has received a total of $33M in funding and has roughly 40 employees.

Mostly.ai was run with 500 epochs, the "Large" model size, and the default training size (trains on the complete dataset). CTGAN was run with the default value of 300 epochs.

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

To get a better sense of what these measures mean, the following figure plots the actual synthetic data for one of the 4-column datasets (`2dimAirportcluster.csv`). The black points are the original data, and the blue-green points are the synthetic data (these plots are generated by SDMetrics).

![overviewfig2](https://github.com/diffix/syndiffix/assets/2162345/8c1bb480-5815-499a-8209-884c8766ee80)

From this we see that only a 2% or 3% difference in the quality score represents a large difference in the synthetic data quality. How much this impacts the analytic task at hand depends on the task itself, but the difference could often be important.


### ML Efficacy

To test ML efficacy, we start by finding all of the cases where ML models over the original data perform well, having an SDMetrics score of 0.8 or better. The synthetic data ML efficacy measures are based on these high-quality cases only. This avoids negatively biasing the synthetic data efficacy measure with models that don't work well in any event.

The following plots all of the individual efficacy measures (one model on one target column) as boxplots. The plot on the right further separates the data into models for binary, categorical, and continuous columns.

![overviewfig3](https://github.com/diffix/syndiffix/assets/2162345/d67ade36-52a2-4e3c-92d2-2f16bb201101)

The following table gives the median ML efficacy score and the improvement of SynDiffix compared to the other methods for the real datasets.

| Method | Median ML efficacy | SynDiffix (focus) improvement | SynDiffix (best) improvement |
| --- | --- | --- | --- |
| CTGAN | 0.819 | 1.36 | 1.69 |
| mostly.ai | 0.925 | 0.56 | 0.70 |
| SynDiffix (focus) | 0.867 | --- | 0.80 | 
| SynDiffix (combined best) | 0.893 | 1.24 | --- |    0.107

Note that the SynDiffix method in the plots above is labeled `syndiffix_focus`. This refers to a "focused" mode of SynDiffix whereby the user can specify which column will be the target of the ML model. This improves the ML efficacy for that model relative to the "general" mode of SynDiffix, which does not favor any particular column.

We include an additional number in the table, *SynDiffix (combined best)*. This is the best value for the given model between general mode and focus mode. One could produce this score by running both modes and selecting the best one.

Mostly.ai performs about 30% better than SynDiffix, which in turns performs about 70% better than CTGAN.

While the median score of mostly.ai is better than SynDiffix, an important question is whether, for any given model, mostly.ai is always better than SynDiffix. The following scatterplot compares the SynDiffix and mostly.ai ML efficacy score for each model. (The red line shows where SynDiffix equals mostly.ai.)

![overviewfig4](https://github.com/diffix/syndiffix/assets/2162345/e699878f-6744-444e-abb9-de958d691757)

What we see is that SynDiffix often scores better than mostly.ai. In 26% of the models (46 out of 178 total), SynDiffix scored better than mostly.ai. If we restrict ourselves to only those models where either mostly.ai or SynDiffix scored at least 0.8, the percentage is about the same (27%, or 44 out of 164 total).

Nevertheless, at a minimum, this suggests that there are cases where, for ML modeling use cases, it makes sense to synthesize with SynDiffix rather than mostly.ai. As of this writing we don't have a particularly good understanding of why SynDiffix performs poorly or well for ML modeling. Our first version uses simple ideas, and we believe that there is considerable room for improvement.

### Execution time

Boxplots of the execution times are shown here, for 2-column, 8-column, and real datasets. Execution times are measured from after the original data is loaded to before the synthesized data is output. Note the log scale.

![overviewfig5](https://github.com/diffix/syndiffix/assets/2162345/df5792ec-8fff-45f8-9769-3e0fff8e383e)

Across datasets sets of different sizes and shapes, SynDiffix is consistently almost an order of magnitude faster than mostly.ai, and two orders of magnitude faster than CTGAN.

As the following scatterplot comparing SynDiffix and mostly.ai execution times shows, SynDiffix' speed advantage is consistent across time scales.

![overviewfig6](https://github.com/diffix/syndiffix/assets/2162345/59acf918-7777-4bf8-bde0-cfd515c431c3)

> (It is on our TODO list to add memory usage measures.)


## SynDiffix exploits Diffix anonymization

SynDiffix is built on the anonymization mechanisms of Diffix. Diffix itself is quite mature, having gone through multiple iterations over six years, been used in demanding commercial settings, been evaluated by Data Protection Officers (DPO) and one Data Protection Authority (DPA) as being GDPR compliant, and having gone through rigorous internal privacy analyses as well as two bounty programs.

The key mechanisms of Diffix anonymization are **aggregation**, **suppression**, and **noise**.

Rather than release individual data points, Diffix releases *aggregates* like count or sum. Aggregation is the most common anonymization mechanism. The results of an election, for instance, are conveyed as aggregates (1029 votes for candidate A, 1262 votes for candidate B).

To help ensure that aggregates don't reveal information about individuals, Diffix *suppresses* aggregates that pertain to too few individuals. A candidate with one or two votes (or zero votes) would simply not be mentioned. Finally, Diffix adds noise to ensure that information about individuals cannot be inferred through intersection attacks. Revealing that 1262 people voted for B, and that 1261 men voted for B allows one to infer that one woman voted for B. Instead Diffix might say that 1264 people voted for B, and that 1259 men voted for B.

A simple and intuitive description of these basic mechanisms can be found on an [Open Diffix article](https://www.open-diffix.org/en/blog/diffix-elm-automates-what-statistics-offices-have-been-doing-for-decades/).

Diffix has other mechanisms that protect against far more sophisticated attacks, some of them involving 100s of queries. They are discussed briefly in [Part 2](syndiffix-part-2) of this article. A complete description and privacy analysis of the Elm version of Diffix is documented in [this ArXiv paper](https://arxiv.org/abs/2201.04351). The anonymity criteria used in this analysis is the same as those defined by [EU Article 29 Data Protection Working Party Opinion on Anonymization Techniques](https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf), singling-out, linkability, and inference.

A major drawback of Diffix is that it forces the user to find good aggregates. If a user tries to release data pertaining to too few individuals, Diffix suppresses the output. The only way to get useful data from Diffix is to request aggregates that are large enough to avoid suppression. For instance, asking for exact salaries may lead to excessive suppression, whereas asking for salaries in aggregates of $10,000 avoids suppression except for the highest salaries.

To use Diffix effectively, a user needs to explore different-sized aggregates to find a good balance between precision and distortion (suppression and noise). This process works fine, but it can be tedious and time consuming.

SynDiffix relieves the user of this task by automating the exploration of aggregates, and then presenting the results as synthetic data (also known as microdata) instead of aggregates. Nevertheless, *under the hood*, SynDiffix is working with Diffix aggregates.

This is illustrated in the following figure. SynDiffix fits a set of aggregate bins to a column of continuous data values. The bins have more precision (smaller ranges) where the data is denser. Bins are large enough to avoid suppression. Noise is added to counts, and microdata values are assigned to values in the range of the aggregate bin.

![overviewfig9](https://github.com/diffix/syndiffix/assets/2162345/2d22445a-f9f0-49ef-a819-97f3771cc3eb)

This process is repeated for combinations of columns. See [Part 2 of this article] for more details, including how to overcome scaling problems due to too many column combinations.

## SynDiffix anonymity versus GAN anonymity

CTGAN and mostly.ai use a GAN approach to data synthesis. The key idea is to run a series of approximations of the original data, with each approximation getting closer to replicating the real data. The process terminates, however, before the original data is exactly replicated (i.e. before over-fitting).

The following figure illustrates this process (images taken from [this paper](https://arxiv.org/pdf/1907.00503.pdf)).

![overviewfig10](https://github.com/diffix/syndiffix/assets/2162345/9151fc55-1c37-4d43-8f0c-e6356fc4fb64)

This GAN approach accomplishes two important common anonymization properties:
1. It modifies or hides rare values.
2. It effectively adds noise in the sense that counts of categorical values, or counts of rows in a histogram of numeric values, no longer have exact counts.

These are both powerful properties, and can be found in virtually every strong anonymization system (including SynDiffix, which hides rare values through aggregation, and adds noise explicitly). For almost any practical use case, GAN-based anonymization by itself is sufficiently strong so long as over-fitting is avoided.

Nevertheless, GAN-based anonymization in and of itself is not inherently anonymous. For this reason, mostly.ai for instance applies additional anonymizing mechanisms to the dataset as a pre-processing step.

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

