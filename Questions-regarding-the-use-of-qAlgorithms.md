This is a collection of more in-depth answers to questions we have received through github or in person. It is by no means comprehensive, but should serve as an overview of practical considerations to be made when using qAlgorithms. For details on the algorithms, refer to the published papers linked in the readme.

---

# Should I use centroided or profile data?
The short answer is: Always use profile.

qAlgorithms uses the centroid shape for binning, and that information is (obviously) lost during centroiding. While we offer the option of working with centroided data and a static ppm error, this is not recommended and will lead to less accurate results than using profile data. The results are still "good enough" for use, but if you have the option of generating and processing profile data, use it.

# How should I decide which ppm to use when reading in centroided data?
You should work with profile data. 

When working with centroids generated through other algorithms, we always run into the problem that the centroid mass uncertainty is not directly related to mass, retention time or intensity. In fact, you have a relatively even distribution over all three dimensions. For the datasets I tried, the R² was around 0.4 for relating uncertainty to mass, and that is mostly due to higher masses not having very low uncertainties below some cutoff point. We are unclear on the how and why of our uncertainty distribution, but there are some options you have when trying to get the best result. 

Thankfully, the uncertainty is only really relevant to qBinning. Here, you can try and maximise the performance by trying different values and generating the highest amount of bins possible. The more mass traces can be differentiated with statistical significance, the higher the likelihood of good features. When adjusting the ppm value, keep in mind that it is not the same as ppm tolerance to the mean such as in XCMS. The expected range is between 0.05 and 0.5 ppm, which you should only exceed if you have a concrete reason to. Lower ppm generally leave you with too many false negatives, while much higher will lead to very large bins in which no or few gaussian profiles can be found.

# What is the quality score below which I should discard a feature?
All features generated are mathematically viable. qAlgorithms uses an alpha of 0.05 for its individual tests, which translates to similar false positive and false negative rates. You should not discard features on score alone, but instead use the score to express the confidence of your final analysis more precisely. 

# What do the three scores (dqsCen, dqsBin, dqsPeak) mean?
dqsCen gives you information on how well the points in the profile data match a gaussian shape. Every centroid has its own score, and the dqsCen of a peak is the weighted mean (by intensity) of all centroids that were used to construct the peak. A high score means that the centroids a peak was constructed from follow a gaussian shape with little noise in the signal. Do note, however, that a high dqsCen does not automatically mean that you have a true positive signal. Especially when working with orbitrap data, noise signals can also have extremely high dqsCen scores. This is mostly relevant when you use the centroids directly, so in a normal use case it should not have an impact on your results.

dqsBin describes how well separated a mass trace is from its surrounding using a modified shilouette score. For every point in the bin, we consider the mean distance in m/z to all points that are within the same bin and within three scans, as well as the closest point not in the bin which is within three scans. We use three scans since our peak finding does not interpolate larger gaps, and every point four scans or more apart is fully separated anyway. The higher the dqsBin, the better we were able to isolate a given mass trace. we calculate the dqsBin per centroid and use the weighted mean for a peak, just like for the dqsCen. A high dqsBin correlates with reliable peaks, but we are still working on more model-specific quality parameters here. It only tells you how well separated a bin is from the rest of the dataset, not if it contains a lot of noise or multiple mass traces. Naturally, both correlate with a worse score, but it isn't a complete description of bin quality just yet.

dqsPeak is determined the same as dqsCen, only that now the centroids within a bin are checked for gaussian shape. We use a model that accounts for tailing and fronting. A higher score indicates a greater reliability of the peak, which does imply the detected signal has an overall high quality. We have shown that data recorded with a defective instrument has dramatically lower scores (taken by average) than undisturbed measurements. For a concrete example, refer to the dataset uploaded [here](https://zenodo.org/records/14046512).

# What are reasonable limits when checking if a feature was found in the feature list?
qAlgorithms returns uncertainties, which are the prediction interval in m/z and the standard error for retention times. The m/z uncertainty should generally work for matching fetures, but the retention time uncertainty is too small for reliable assignment. Even without accounting for shifts, you have to set a tolerance based on your experience with the instrument manually here - at least for now.

---