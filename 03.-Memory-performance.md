# Basic memory blocks
System consists of several objects that are considered `basic blocks` of memory. They're usually wrappers for common value types that provide additional functionality such as `TileIndex`, which can navigate on Tilemap.

## Allocation sizes
| Object type                | Size     |
|----------------------------|----------|
| AudioLoudnessLevel (short) | 2 bytes  |
| TileIndex (int)            | 4 bytes  |
| AudioSourceInfo            | 10 bytes |
| AudioTileInfo              | 8 bytes  |
| TilemapInfo                | 48 bytes |
| AudioTileDebugInfo         | 16 bytes |

# Tilemap allocations
## Tilemap information
Basic information about `Tilemap` such as origin, size, world start position or cell spacing is stored within `TilemapInfo` struct. This struct is created every time a calculation is performed (as it's pretty lightweight computationally) and thus does not allocate anything persistently.

## Tile data allocation
Tile data uses `AudioTileInfo` object and is recommended to be allocated persistently to reduce computation time wasted on array per-calculation. You can enable and disable specific `Tilemap`(s) to handle levels with multiple `Tilemap`s running at same time, what may be useful with some larger areas. Theoretical allocation size (excluding array overhead) is provided below:

| Tilemap Size | Tile data allocation |
|--------------|----------------------|
| 1 x 1        | 8 bytes              |
| 25 x 25      | 5kB                  |
| 100 x 100    | 80kB                 |
| 1K x 1K      | 8MB                  |
| 10K x 10K    | 800MB                |

## Tile dampening properties allocation
Also some data about Tilemap (specifically AudioLoudnessLevel describing tile sound dampening properties) is stored peristently for each single tilemap within the system. It's size is based on tilemap and approximately equals:
| Tilemap Size | Tile dampening data allocation |
|--------------|--------------------------------|
| 1 x 1        | 2 bytes                        |
| 25 x 25      | 1.25kB                         |
| 100 x 100    | 20kB                           |
| 1K x 1K      | 2MB                            |
| 10K x 10K    | 200MB                          |

## Recommendation
Allocations end up being about 1GB for 10K by 10K tiles (if you do this thing your project will probably die from other issues) or more reasonably 100kB for 100x100 Tilemap, which is common size of a game level. This should be an acceptable level of allocation for such a system.

# Audio source allocations
For each `AudibleSound` one allocation is stored in memory. It's recommended to allocate this data persistently to ensure space for it always exists, however it's not necessary. Approximate allocation sizes are provided below.

| Audio tiles count | Tile dampening data allocation |
|-------------------|--------------------------------|
| 1                 | 10 bytes                       |
| 25                | 250 bytes                      |
| 100               | 1kB                            |

# Summary
Technically speaking a typical map of 100x100 with 100 audio sources should take circa 101kB of RAM, which is a reasonable amount. If you're planning bigger maps you should think about dividing them into smaller segments as other non-related performance issues will also kick in and total sum of performance loss will be hard to swallow.
