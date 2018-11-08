## MergeTreeData
---
storage formate of a part (format_version >=1):
* checksums.txt
* columns.txt
* primary.idx
* [Column].bin  - contains compressed column data
* [Column].mrk - marks ,pointing to seek positions allowing to skip n * k rows.
* count.txt
* partition.dat
* minmax_[Column].idx


---
operating class:

* MergeTreeDataSelectExecutor
* MergeTreeDataWriter
* MergeTreeDataMergerMutator 