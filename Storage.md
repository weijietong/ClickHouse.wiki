* registerStorages() of registerStorages.h
* every storages must implement a read() method to return BlockInputStreams

* core classes

  databse --> table --> StorageMergeTree --> MergeTreeData --> MergeTreeDataPart

  MergeTreeBlockInputStream   ---> (MergeTreeData,MergeTreeDataPart)
  MergeTreeBlockOutputStream  ---> (MergeTreeData,MergeTreeDataPart)

 StorageMergeTree ---> BlockInputStreams
                   ---> BlockOutputStreamPtr
                   ---> MergeTreeDataSelectExecutor
                   ---> MergeTreeDataWriter
                   ---> MergeTreeDataMergerMutator
