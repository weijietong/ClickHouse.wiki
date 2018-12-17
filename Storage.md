* registerStorages() of registerStorages.h
* every storages must implement a read() method to return BlockInputStreams

* core classes


  databse --> table --> StorageMergeTree --> MergeTreeData --> MergeTreeDataPart


  MergeTreeBlockInputStream   ---> (MergeTreeData,MergeTreeDataPart) ---> MergeTreeReader

  MergeTreeBlockOutputStream  ---> (MergeTreeData,MergeTreeDataPart) ---> MergeTreeDataWriter ---> MergedBlockOutputStream


 StorageMergeTree ---> BlockInputStreams
                   ---> BlockOutputStreamPtr
                   ---> MergeTreeDataSelectExecutor
                   ---> MergeTreeDataWriter
                   ---> MergeTreeDataMergerMutator
