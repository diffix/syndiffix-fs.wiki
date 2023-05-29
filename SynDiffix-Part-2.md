
# SynDiffix: Better synthetic data quality from smarter anonymization

# Part 2: Details of SynDiffix and Diffix anonymization

This is Part 2 of the article presenting [SynDiffix V1](https://github.com/diffix/syndiffix), a new approach to creating statistically-accurate and strongly anonymous synthetic data from structured data. (Part 1 is [here](synDiffix%3A-better-synthetic-data-quality-from-smarter-anonymization).)

This part describes in greater detail how SynDiffix exploits Diffix to produce high-quality, strongly-anonymous synthetic data.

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

**Snapping:** All aggregate ranges are forced into predetermined sizes and offsets along exponentially growing values (... 0.1, 0.2, 0.5, 1, 2, 5, 10, 20, 50, ...). This prevents attacks that infer individual data values by incrementally sliding range values.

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

For individual columns (one dimension), good aggregates are discovered by building a binary tree. At each branch, the range of data is cut in half. Note that text values are converted to integers, and datetime values are converted to seconds since some past date.

The range of the root node in the tree is set to the smallest snapped power-of-two range that encompasses the range of data for the column after outliers have been flattened. This prevents inference of upper and lower values in the data by reverse engineering the nodes of the tree.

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

