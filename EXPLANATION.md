Task 2:
- Identify which lines of code need changing and describe the changes made;
- briefly explain what was wrong with the original script and how you fixed it;
- summarise what the corrected demo script now does.

## TASK 2

### Code Correction

Note: Line numbers cited in this section refer to the final revised version of cluster_plot.py, not the original one.

Line 46: The original code was performing PCA on unstandardised X. It was changed to taking standardised X in line 47.

Line 51: The original code was selecting two principal components with smallest explained variance, since line 50 sorted the indices in ascending order. This was contrary to our intention, as we want to select the components with largest explained variance. Hence, it is changed to selecting the first two columns of the Z array, as PCA already orders the principal components by decreasing explained variance. Line 50 was removed since it was no longer needed.

Line 62: The original code was colouring the data points each individually. However, the intention of the visualisation is to demonstrate distinct clusters. Hence, it was changed in order to colour the data points according to the cluster label they have in line 63.

Line 67: The original code was plotting the original centroids, which would not allign with the standarised data points. An extra line of code (line 58) was added to transform the centroids into PCA space. In line 68, the transformed centroids are plotted, so that they would allign with the clusters in the plot output.


