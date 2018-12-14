* registerStorages() of registerStorages.h
* every storages must implement a read() method to return BlockInputStreams

* core classes


  databse --> table --> StorageMergeTree --> MergeTreeData --> MergeTreeDataPart


  MergeTreeBlockInputStream   ---> (MergeTreeData,MergeTreeDataPart) ---> MergeTreeReader

  MergeTreeBlockOutputStream  ---> (MergeTreeData,MergeTreeDataPart) ---> MergeTreeDataWriter


 StorageMergeTree ---> BlockInputStreams
                   ---> BlockOutputStreamPtr
                   ---> MergeTreeDataSelectExecutor
                   ---> MergeTreeDataWriter
                   ---> MergeTreeDataMergerMutator
