More coming soon! A start:...

***
## Detailed description of output
A `trackingResult` output from `runTrackPoints.m` has several fields, described below:
* `coordinateArray`: This is the quickest way to get into the data. This is a _M_ x _2N_ matrix, where _M_ is the number of points that were tracked at some point and _N_ is the number of frames in the movie. Each row contains the coordinates for a specific point _x1, y1, x2, y2, ..., xN, yN_. If a point was not tracked in a particular frame its coordinates in that frame are `NaN`. 
* `Params` is a struct of the parameters set for that particular movie and run of the algorithm.
* `finalFrame` is the last frame to be tracked in the movie (you may wish to make this shorter than the end of the movie for testing purposes).
* `reader` is the Bio-Formats BFReader object used to load in the images.
* `TrackedPointStruct`: is the most detailed description of the tracking data. It is a struct array with _N_ elements, where _N_ is the number of frames in the movie. Each frame has several properties:
    * `coordinates`: a _m x 2_ array of _xy_ coordinates (in pixels) for the _m_ points in that frame.
    * `isTracked`: _m x 1_ logical vector saying whether each point in the array was successfully tracked in the current frame (or if it was lost and is just being kept as a holdout).
    * `ID`: an integer identifier for each point that is unique across the entire movie (for comparing points from different frames). 