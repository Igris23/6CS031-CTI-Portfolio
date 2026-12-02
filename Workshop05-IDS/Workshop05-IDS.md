# Workshop 5 - Machine Learning for Intrusion Detection (KDD Cup 99)

This workshop applied machine learning to an Intrusion Detection System (IDS) problem using the KDD Cup 99 dataset [2]. Each row is a network connection described by 41 features and labelled either normal or as one of several attack types. The work was carried out in a Jupyter notebook with scikit-learn [3], so no Azure lab was required. A personalised sample of 61,876 rows was drawn from the 10% file using my student number as the seed, and the task was to train a classifier, read its results honestly and reduce the feature set with Recursive Feature Elimination (RFE).

## The Personalised Dataset

The personalised dataset is not the full 10% file. It is a random sample of 61,876 rows out of its 494,021, which is roughly 12.5%. As a result, each class count is about 12.5% of the original. The large classes keep nearly the same proportion, but the rare attacks are affected much more. Only 19 of the 23 connection types are present: loadmodule, multihop, phf and perl are missing completely, and spy and rootkit appear just once each. The sampling is also done with replacement by default, so only 58,108 of the chosen indices are unique and about 3,800 records were selected twice. Finally, the data is heavily imbalanced: the two DoS attacks, smurf and neptune, account for 78.5% of the sample, while normal traffic makes up only 19.7%.

## Encoding the Features

Four text columns (protocol_type, service, flag and connection) were converted to integers with a LabelEncoder, which assigns each category a number in alphabetical order. This creates a subtle problem, because the numbers imply an order that does not really exist: udp is not "bigger" than tcp. Tree-based models such as Random Forest are not affected by this, but for distance-based models like KNN or SVM one-hot encoding would be the better choice. A second issue is that the same encoder object was reused for every column, so after the loop it only remembers the labels of the last column and the others cannot be decoded back.

## Random Forest Results

On the 20,420 test connections, Random Forest [1] achieved 99.96% accuracy and a weighted average F1 of 1.00. At first sight this looks perfect. The macro average F1, however, is only 0.83, because classes with just one test sample (buffer_overflow, imap, spy) were all predicted as normal. For an IDS this is the worst type of mistake: the huge DoS classes are easy to detect, but the rare R2L and U2R attacks are missed entirely, which means false negatives.

| Metric | Value | Interpretation |
| --- | --- | --- |
| Accuracy | 99.96% | Misleading on an imbalanced set dominated by DoS |
| Weighted F1 | 1.00 | Driven by the large classes |
| Macro F1 | 0.83 | Rare attacks (R2L, U2R) missed - the real weakness |
| RF, all 41 features | 0.99956 | Baseline accuracy |
| RF, 15 RFE features | 0.99931 | Almost identical with 63% fewer features |

*Table 1.1. Random Forest performance on the personalised test set*

The score is also too optimistic for two reasons. First, the KDD data contains a lot of duplicates: the sample has only 22,093 unique rows out of 61,876, so identical records end up in both the training and test sets [4]. Second, the scaler was fitted on the whole dataset before the split, which leaks information. For a proper evaluation I would remove the duplicates, use a stratified split, group the attacks into the five standard categories (normal, DoS, Probe, R2L, U2R), and judge the models by macro F1 and recall rather than accuracy.

## Feature Importance and RFE

The five most important features are protocol_type, count, srv_count, src_bytes and service (Figure 1.1). This fits what smurf and neptune actually do: both are flood attacks, so they open many connections to the same host and service within two seconds, which shows up in count and srv_count, while smurf's fixed-size ICMP echo replies make src_bytes constant. At the other end, several features have almost zero importance, and num_outbound_cmds is always 0 so it carries no information at all.

![](figures/W5_feature_importance.png)

*Figure 1.1. Random Forest feature importance for the personalised dataset*

RFE then selected 15 features, 14 of which match the workshop example; the one difference is that dst_host_serror_rate replaced num_compromised, which is expected because the personalised sample differs. A Random Forest trained on just these 15 features scored 99.93%, compared with 99.96% using all 41. In other words, almost two thirds of the features can be dropped with hardly any loss in accuracy, and the model becomes faster and simpler as a result.

## Reflection

The main lesson from this workshop is that accuracy is a dangerous metric on imbalanced security data. A model that misses every rare attack still scored 99.96%, yet for an IDS those missed R2L and U2R attacks are exactly the ones that matter. Looking at the macro F1 and the per-class results told a very different story from the headline number. RFE was a useful second lesson: it showed that a simpler 15-feature model performs almost as well, which matters when a detector has to run on live traffic.

## References

1. Breiman, L. (2001). Random forests. Machine Learning, 45(1), 5-32. https://doi.org/10.1023/A:1010933404324
2. Hettich, S., & Bay, S. D. (1999). KDD Cup 1999 data [Data set]. University of California, Irvine, KDD Archive. Retrieved December 2, 2026, from http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html
3. Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, E. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825-2830.
4. Tavallaee, M., Bagheri, E., Lu, W., & Ghorbani, A. A. (2009). A detailed analysis of the KDD CUP 99 data set. In 2009 IEEE Symposium on Computational Intelligence for Security and Defense Applications (pp. 1-6). IEEE. https://doi.org/10.1109/CISDA.2009.5356528
