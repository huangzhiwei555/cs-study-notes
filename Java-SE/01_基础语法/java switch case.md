Java switch case 语句
switch case 语句判断一个变量与一系列值中某个值是否相等，每个值称为一个分支。

switch(expression){   // expression：要判断的变量/表达式，只能是int、char、String、枚举等
    case value :     // case：如果等于value，就执行这里面代码
        //语句
        break;       // break；跳出switch，非常关键！
    case value :
        //语句
        break;
    //可以写很多case
    default :        // 可选，上面所有case都不匹配的时候，执行default，相当于else
        //语句
}
switch case 语句的流程图如下：

switch(表达式)：拿这个表达式的值，挨个和下面case后面的值对比。
⚠️只能做等于判断，不能写大于、小于。
case 值:
如果 switch 括号算出来的值等于 case 后面 value，就从这个 case 开始往下跑代码。
break; 中断！
遇到break，直接跳出整个 switch 大括号，结束。
❗如果不写break，会发生case 穿透：匹配到之后，后面所有 case 的代码全部会执行，不会再判断 case！
default: 可选
所有 case 都没有匹配上，就跑 default 里面代码，相当于 if‑else 的最后的 else。default 放哪里都可以，一般写在最后。
switch 语句可以拥有多个 case 语句。每个 case 后面跟一个要比较的值和冒号。
switch 语句可以包含一个 default 分支，该分支一般是 switch 语句的最后一个分支（可以在任何位置，但建议在最后一个）。default 在没有 case 语句的值和变量值相等的时候执行。default 分支不需要 break 语句。