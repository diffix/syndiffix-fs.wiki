# SynDiffix: Better synthetic data quality from smarter anonymization

This article introduces [SynDiffix](https://github.com/diffix/syndiffix), a new approach to generating statistically-accurate and strongly anonymous synthetic data from structured data. Compared to existing open-source and proprietary commercial approaches, SynDiffix is

* many times more accurate,
* has equal or better ML efficacy,
* runs many times faster, and
* has stronger anonymization.

The underlying anonymization mechanisms for SynDiffix are based on [Diffix](https://arxiv.org/abs/2201.04351), which was co-developed by the former [Aircloak GmbH](https://aircloak.com) and the [Max Planck Institute for Software Systems](https://mpi-sws.org) (MPI-SWS) and used in commercial settings. SynDiffix is developed by MPI-SWS and [Open Diffix](https://open-diffix.org).

Data accuracy and ML efficacy are the two most common metrics for evaluating synthetic data. The following table shows how the median scores for SynDiffix compare to several prominent open source and proprietary synthetic data products.

| How SynDiffix compares to: | [CTGAN](https://arxiv.org/pdf/1907.00503.pdf) | [mostly.ai](https://mostly.ai/) | [gretel.ai](https://gretel.ai/) | [tonic.ai](https://www.tonic.ai/) |
| --- | --- | --- | --- | --- |
| Single-column data accuracy (2-columns) | 12x better | 5x better | zzzz | zzzz |
| Column-pair data accuracy (2-columns) | 80x better | 12x better | zzzz | zzzz |
| ML Efficacy (many-columns) | 70% better | 60% worse | zzzz | zzzz |
| Execution time | 120x faster | 9x faster | zzzz | zzzz |

A common approach to anonymization for the other data products is Generative Adversarial Networks (GAN). Although there are no doubt differences in how and to what extent each of these products work, we will refer to them collectively as GAN synthesis.

The improvements of SynDiffix are possible because SynDiffix takes a fundamentally different approach to data synthesis. GAN synthesis take a one-size-fits-all approach. The same synthetic dataset is generated regardless of the downstream use case.

![overview12](https://github.com/diffix/syndiffix/assets/2162345/70b31264-7b3c-45e6-a761-b7d532aede3a)

This is illustrated in the figure above. With existing products, the intended use is that a single table is generated, and this is then used for multiple different purposes, for instance making a histogram of a single column **A**, or building a predictive ML model for a given target column **F**.

While SynDiffix can also operate in a one-size-fits-all mode, its improved accuracy comes from its ability to tailor the data synthesis to the intended use case.

![overview13](https://github.com/diffix/syndiffix/assets/2162345/0784792d-caee-40b3-b4e0-71d97a7b5002)

If the user wants a histogram of column **A**, then SynDiffix can maximize accuracy for that use case by synthesizing data for only column **A**. If the user wants a predictive ML model targeting column **F**, then SynDiffix can build a table that more accurately captures the relationships between column **F** and other columns. This synthetic data would sacrifice the accuracy of for instance column **A** in order to maximize the predictive power of the ML model.

If a tailored approach leads to so much better data quality without compromising privacy, why doesn't GAN synthesis take a tailored approach?

One reason is that multiple GAN syntheses of the same data erodes privacy. GAN synthesis uses randomness. Each random synthesized dataset reveals something different about the true data, and enough different views could allow re-identification of some of the true data. The developers of GAN synthesis would either have to overcome this problem, or show that multiple synthesis doesn't lead to dangerous levels of re-identification.

SynDiffix doesn't have this problem. A key innovation of SynDiffix is *sticky noise*. The same noise value is applied to data each time it is released. Multiple syntheses of the same data doesn't erode privacy because the underlying noise is the same each time. SynDiffix is designed to remain anonymous even in use cases where a query interface to SynDiffix is open to the public.

Even if GAN could overcome the problem of privacy leakage from multiple syntheses, it is unlikely to match SynDiffix' data accuracy. This is due to the fundamentally different way the two methods anonymize. 

All anonymization methods try to be as accurate as possible without revealing private information. A key aspect of any anonymization method is how it determines where to stop improving accuracy; the *stopping point*.

GAN synthesis exploits the fact that GANs have mechanisms for when to stop improving accuracy, relative to the training data, in order to avoid overfitting. It is a happy coincidence that avoiding overfitting both improves GANs and strengthens privacy.

It would be an even happier coincidence if the GAN overfitting stopping point was also the best privacy stopping point in terms of maximizing utility while providing strong-enough privacy. This appears not to be the case however. Some additional privacy mechanisms are needed to handle cases where data is not protected by the overfitting stopping point. More often, the overfitting stopping point is too conservative, as demonstrated by the fact that SynDiffix outperforms GAN synthesis.

This is illustrated in the following figure. Preprocessing or postprocessing is needed to overcome weaknesses in the GAN synthesis. If the downstream application is ML modeling, then overfitting avoidance is applied again. If the downstream application is not ML modeling, for instance descriptive analytics, then the overfitting avoidance of GAN synthesis is too conservative.

![overview14](https://github.com/diffix/syndiffix/assets/2162345/40a47568-d0ce-4c8b-9f9c-fe876951776c)

Rather than piggy-backing on a mechanism not designed for privacy per se, SynDiffix dynamically applies classic anonymization mechanisms (aggregation, suppression, and noise) as needed according to the data. If the downstream application is ML modeling, then overfitting avoidance is applied then.

![overview15](https://github.com/diffix/syndiffix/assets/2162345/78aed307-ff9d-421e-984a-770f44a9145e)

zzzz

 compared to existing approaches to synthetic data, the anonymization principles behind SynDiffix are both fundamentally more sound and better integrated into the data synthesis architecture.

SynDiffix' better anonymization principles lead to two important advantages:

1. For any given synthesis operation, SynDiffix is able to better push the boundaries of accuracy while remaining strongly anonymous. It is able to make fine-grained adjustments to precision and noise in different parts of the data to maximize accuracy.
2. It safely allows multiple different synthesis operations over the same data. SynDiffix remains anonymous even with multiple synthesis operations over different combinations of columns or different, overlapping ranges of the data, or for that matter repeated instances of the same synthesis operation.

We cannot overemphasize this second point. The ability to safely get multiple different views of the data, for instance focusing on individual columns or pairs of columns on one hand, or taking a view of many columns together on the other, is key to good data analysis. SynDiffix' dramatic improvement in data quality combined with the ability to get multiple views enables an entire class of new use cases for synthetic data; those that require basic statistical functions like count, sum, average, median, standard deviation, correlation, and so on. SynDiffix' improvement in execution time opens the door to interactive data exploration applications.


SynDiffix' smarter anonymization lays the foundation for [substantial improvements over the version 1](#improvements-and-other-features). Our current approach to producing synthetic data for ML applications is frankly simplistic. We have a long list of improvements in mind, and believe there is a good chance that we can go well beyond the ML efficacy of Generative Adversarial Network (GAN) learning approaches as well as continue to improve data quality and execution time.

In the following sections of Part 1, we look at the [performance of SynDiffix](#performance-of-syndiffix-v1), present the [Anonymeter privacy risk scores](#privacy-risk-scores), describe the [key anonymization concepts](#syndiffix-exploits-diffix-anonymization) and briefly discuss the [inference attack on CTGAN and mostly.ai](#syndiffix-anonymity-versus-gan-anonymity) and why it doesn't work against SynDiffix, and end with a discussion of [what kinds of improvements we can expect](#improvements-and-other-features).

Note that the purpose of the measurements presented here are for making a rough comparison of SynDiffix with other state-of-the-art synthetic data. Any of the methods may or may not work well for a given use case.

[Part 2](syndiffix-part-2) explores SynDiffix and Diffix anonymization mechanisms in more detail.


## Improvements and other features

Development on SynDiffix started in late 2022. In 10 months, we've gone from initial concept to a working implementation that far outperforms best-in-class commercial and open source designs in data accuracy, and is getting close in ML modeling efficacy.

We've gone through a process of designing mechanisms, testing and finding issues, and re-designing. This process is by no means over. The current design is really just a snapshot in the middle of that process. The design is pretty good, but frankly some ideas are quite naive and we believe there is significant room for improvement. For each of the steps of the process (tree building, refining, dependence measuring, sub-table selection, microdata assignment, and stitching), we have ideas on how to improve the mechanism.

SynDiffix' approach to anonymization makes it well-suited for adding additional features safely. A core design principle for adding new features to Diffix is that, so long as the identity of protected entities is preserved in the new feature, then the basic Diffix anonymization mechanisms (suppression, proportional sticky noise, etc.) will protect the entities.

An example of this is automatically capturing the structure of a text column while ensuring anonymity. One good reason for doing this is to make synthetic data more realistic as system/software testing data (without having to manually specify the structure, as is typical today). In principle, SynDiffix could run anonymized queries over text properties, like substrings, string lengths, and frequency of characters. In this way, SynDiffix could automatically discover structure like the part of the credit card that identifies the carrier, and represent that structure statistically (i.e. more Visa numbers than American Express). Because the underlying structure and statistics of the text is determined in an anonymized fashion, post-processing can be freely done without regard for anonymization.

Among the features that could be safely added to SynDiffix are:

* More datatypes such as geographic and the full spectrum of datetime (currently we support numeric, text, and some datetime).
* Hierarchical categories.
* Auto-discovery of constraints between columns (e.g. start time is always less than end time).
* Better "look and feel" of data (same numeric precision as in original data, good distribution of text lengths, character frequency, and so on).
* Auto-discovery of structure in text.
* Accurate reconstruction of time-series data, including time between events and constraints between events (follow-up visit always comes after initial visit).
* Accurate statistics across the protected entity population (e.g. what fraction of individuals are responsible for 90% of violent crime).

In short, SynDiffix is a better basis for synthetic data, and has the potential to increase use cases for synthetic data as well as make synthetic data easier to create.