### Overview
A rail track consists of multiple rail segments in a sequence. It is represented by the RailTrack object. Rail track segments are represented by 2 types of objects
* StraightSegment
* CircularSegment

The rail segments are not owned by the tracks. The segments are loaded and created by the Railway object when the sim loads. So the Railway owns the segments. The tracks refer to the segment objects in the proper sequence in which the train will encounter them as it moves along the track. This enables sharing the segments among multiple tracks. This is also the more accurate approach as multiple tracks if using the same segment, should refer to the same segment object rather than copies of the same segment. This simplifies things like signal changes on the segment - a signal change in a segment will be conveyed to both tracks simultaneously as they pass through(share) the same segment.So trains on both tracks will see it immediately.

Its important to note that the Railway object creates the segment objects and owns them. But it has no sequencing information for the segments. The segments are sequenced by the tracks to form a line on which a train can move.

An array is used for holding these references. The segment object references are inserted in the correct sequence in this array. This enables us to get the next segment by simply incrementing the array index. The indexes are 0 based. A looping track returns the index to 0 after the last segment index.



There can be multiple tracks within a railway. Each track has a specific forward direction which is the forward direction of the train moving on the track. To move a train in the reverse direction, the direction of the segment needs to be reversed. There is an unique track for every train in the railway.

Not all segments of a track are loaded all the time. Only the segments occupied by the train are loaded and one extra segment before and after the trains first and last segment. This saves memory if the track is really huge. Also as the segments themselves are huge, its expected that not more than 2 or 3 segments will be ever in memory at any point of time.

For reversing the direction of a train, the sequence of segments needs to be changed in its track. Also the direction, start point and end point needs to be changed in each segment. As this is done only for the segments which are loaded currently this is a pretty fast operation.

