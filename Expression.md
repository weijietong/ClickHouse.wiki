* ExpressionAction.h
ExpressionAction结构体定义了各种表达式行为
种类有：
  ADD_COLUMN
  REMOVE_COLUMN
  COPY_COLUMN
  APPLY_FUNCTION
  ARRAY_JOIN
  JOIN
  PROJECT
  ADD_ALIASES

  同时定义了存储执行各种表达式需要的属性及函数

  ExressionAction 的入口函数是 void Expression::execute(Block & block, bool dry_run)
   这里是函数UDF,JOIN 等行为触发执行的地方

* ExpressionActions 
解析表达式，翻译成各种ExpressionAction
