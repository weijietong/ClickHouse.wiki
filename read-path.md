##  class digragam

                      MergeTreeBaseSelectBlockInputStream ---->  MergeTreeReader
                                        |
                                        |
                                      /    \
    MergeTreeThreadSelectBlockInputStream   MergeTreeSelectBlockInputStream


InterpreterSelectQuery.executeFetchColumns:1028行 --> storage.read

### path 1

*  StorageMergeTree.read ==> MergeTreeDataSelectExecutor.read ==> MergeTreeSelectBlockInputStream

* MergeTreeSelectBlockInputStream ==> MergeTreeBaseSelectBlockInputStream

### path 2


*  StorageMergeTree.read ==> MergeTreeDataSelectExecutor.read ==> MergeTreeThreadSelectBlockInputStream
*  MergeTreeThreadSelectBlockInputStream ==>MergeTreeReadPool