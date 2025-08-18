# Intro
Some CPU performance improvements were implemented to maximize performance of the system such as
heavy reliance on Burst and Jobs to reach peak performance and thus a lot of objects are low-level structures optimized for memory allocation size.

# Audio update method
Audio is updated using methodology similar to Wave Function Collapse, however all collapses start at specific audible sounds. Audio continues to be propagated to nearby nodes until it reaches 0dB (complete silence), in such case neighboring nodes are not notified and collapse finishes.

Sound level on specific node is always a maximum of all available audible sounds. This is not a significant issue in terms of reliability (theoretically sound level should be impacted by both audible sounds), however it yields ability to process all audible sounds in parallel which is a significant boost in terms of performance.

# Pre-caching of tile data
As tile data (muffling / dampening level) acquiring is very costly it was decided to store that data in cache indexed by every single Tilemap. For such case additional methods were created (and should be described in usage section) that allows to remove data for Tilemap that was removed.

# Real-world results
Analysis was conduced on Ryzen 9 3900X

Tilemap with a total of 5.3K tiles with a single Audio Source takes about 0.05ms to compute data on 24 cores.