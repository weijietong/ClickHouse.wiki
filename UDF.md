* IPreparedFunction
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
