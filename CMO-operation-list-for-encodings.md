
The list below ... + I Have annotated according to priority.
* B = base - surely must have
* +x?? - possible extensions


| por | bits | name | description |
| --- | --- | --- | --- |
| n   | 1 | LG | 0=>local, 1=> global |



| priority | rw  | name | detail |
| ---      | --- | ---  | ---    |
| B | r   |  FLUSH DIRTY --> CLEAN |


| B | r   |  FLUSH DIRTY + CLEAN --> INVALID |
| B | w   |  INVALIDATE |   clean --> invalid <br/>  dirty -- no wb -->  invalid 
| +xIO | r   |  INVALIDATE CLEAN | clean --> invalid <br/>  dirty --> unaffected <br/>  secure version suitable for NC I/O 
| |
| +xLRU| r | Set LRU |
| | 
| B | | r |  PREFETCH-R | PREFETCH-X has I$ target |
| B | | r |  PREFETCH-W |  prefetch to write, may be clean or dirty <
| +xP| r |  ? PREFETCH-E |  prefetch as if to write, but must be clean <br/>  may need to update
|  |
| +xL | r | FETCH-W + LOCK |  like creating local  writable copy of shared RAM
| +xL | r | FETCH-R + LOCK |  like creating  local copy of  shared ROM
| +xXLP | r | FETCH-E + LOCK |  like creating  private ROM
| +xxLP | r | FETCH-EW + LOCK |  like creating  private RAM
| |
| .xZ | w | ZALLOC + LOCK  |  like creating local RAM <br/> TBD:   private / shared 
| |
| .xW | r | way locking |  beyond scope,  way mask separate 

