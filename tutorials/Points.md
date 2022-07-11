# Pointsets Preprocessing and Reconstruction

Input data is available [here](Data).

Graphite has functions to pre-process pointsets obtained from 3D
scanners, and reconstruct surfaces from them.

## Removing spurious points (outliers)

[[detect_outliers.png]]

Raw scanned pointsets often have spurious points that one needs to
remove. For instance, the raw armadillo from Stanford scanning
archives is surrounded by a cloud of outliers.

Invoke the command `Points/preprocessing/detect outliers`. It finds
the outliers by detecting  points that have their `nb` nearest neighbors
further away than `radius`. Detected outliers are displayed as red dots.
Depending on the dataset, you may need to play a bit with the parameters.
For the Armadillo, default parameters miss a couple of points, so use
`nb`=30 and `radius`=0.005.

Once you are happy with the result, invoke `Points/delete selected points`.

[[manual_select.gif]]
If tuning the parameters is hard, you may also manually pick some
points, using the `select vertex` tool.

## Pointset smoothing


