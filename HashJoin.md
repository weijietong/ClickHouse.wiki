* stream

CreatingSetsBlockInputStream and Join


Subquery_for_set 的源stream 来自与右表，用于 build HashTable

Join 对象，在ExpressionAnalyzer.appenJoin 方法构建Subquery_for_set 对象时，构建了Join 对象，使得右表构建HashTable时，Join 对象准备好，同时，也将左表的probe ExpressionAction 构建好，及其需要的这个Join对象
