### Overview
A rail track consists of multiple rail segments in a sequence. It is represented by the RailTrack object. Rail track segments are represented by 2 types of objects
* StraightSegment
* CircularSegment

The rail segments are not owned by the tracks. The segments are loaded and created by the Railway object when the sim loads. So the Railway owns the segments. The tracks refer to the segment objects in the proper sequence in which the train will encounter them as it moves along the track. This enables sharing the segments among multiple tracks. This is also the more accurate approach as multiple tracks if using the same segment, should refer to the same segment object rather than copies of the same segment. This simplifies things like signal changes on the segment - a signal change in a segment will be conveyed to both tracks simultaneously as they pass through(share) the same segment.So trains on both tracks will see it immediately.

Its important to note that the Railway object creates the segment objects and owns them. But it has no sequencing information for the segments. The segments are sequenced by the tracks to form a line on which a train can move. This sequencing is done by holding the segment object references in an array which inherently has a forward order.The segment object references are inserted in the correct sequence in this array. This enables us to get the next segment by simply incrementing the array index. The indexes are 0 based. A looping track returns the index to 0 after the last segment index.

There can be multiple tracks within a railway. There is an unique track for every train in the railway. Each track has a specific forward direction which is the forward direction of the train moving on the track. To move a train in the reverse direction, the array needs to be reversed so the segment objects are referred to in the reverse order. SO the track always holds the sequence of segments that the train will encounter in its current direction of motion whether it be forward or reverse with respect to the train. Also the direction, start point and end point needs to be changed in each segment. As this is done only for the segments which are loaded currently this is a pretty fast operation.

Not all segments of a track are loaded all the time. Only the segments occupied by the train are loaded and one extra segment before and after the trains first and last segment. This saves memory if the track is really huge. Also as the segments themselves are huge, its expected that not more than 2 or 3 segments will be ever in memory at any point of time.

### A StraightSegment
A straight segment represents a linear track segment in 3D space. It has a starting point, direction and length. It also has a starting and ending up-axis. These are for banking or twisting the train if needed as it travels along the line.

### A CircularSegment
A circular segment represents a track segment which is circular arc in 3D space.

