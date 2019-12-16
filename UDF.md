# scala udf 1:1

## IPreparedFunction
IPreparedFunction 是UDF被ExpressionAction执行的接口类，接口函数是execute 方法

为了方便开发UDF ，开发者只需要继承IFunction类，实现executeImpl函数即可
实现如下函数：

static FunctionPtr create(const Context &);
String getName();
bool isVariadic();
size_t getNumberOfArguments();

DataTypePtr getReturnTypeImpl(Const DataTypes & arguments)
bool useDefaultImplementationForConstants();
void executeImpl(Block & block, const ColumnNumbers & numbers, size_t result, size_t input_rows_count)

# aggregate udf n:1

## IAggregateFunction

为了方便开发者实现聚合函数，只需要继承IAggregateFunctionDataHelper类即可;

IAggregateFunction 源头调用，来自于InterpreterSelectQuery.cpp的executeAggregation, 通过ExpressionAnalyzer 分析(ExpressionAnalyzer::构造函数 ==> ExpressionAnalyzer::analyzeAggregation ==> ExpressionAnalyzer::getAggregates)得到聚合函数的参数描述，进而构造Aggregator 及对应的聚合blockStream (ParallelAggregatingBlockInputStream或AggregatingBlockInputStream)





