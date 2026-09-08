null：代表 “什么对象都没有”，空引用。
记住核心：
null只能给对象类型（引用类型）赋值，不能给基本类型赋值。
基本类型：byte short int long float double char boolean，存真实数值，不能等于null。
包装类、String、数组、自己写的类，都是对象，可以赋值null。
1. 什么是对象，什么是基本类型
① 基本类型（8 种，存实实在在的值，在栈上）
int、char、double、boolean等，变量里面直接装数据。

int a;
a = 10; //a里面直接存数字10
char c;
c = 'A'; //直接存字符'A'

基本类型变量里面放的是真实的值，不存在 “啥也没有”，所以不能赋值 null

int x = null;  //❌编译报错！int是基本类型
char ch = null;//❌编译报错！char基本类型

对象（引用类型）
Integer、Character、String、Double、自定义类。
对象变量不存真正数据，存的是 “地址（引用）”，指向堆里面真正的对象。
如果变量写 null：这个引用什么对象都不指向。

Integer num = null; //✅可以！Integer是包装类（对象）
Character cc = null;//✅可以！Character对象
String s = null;    //✅String对象，可以null

2.null 能干什么、怎么用
用法 1：给对象变量赋值，表示 “目前没有实例，没有对象”

String name = null;
//name这个纸条，不指向任何字符串对象

Character c = null;
Integer i = null;

用法 2：判断对象是不是空，防止报错
⚠大坑：如果一个变量是 null，你调用它的方法，直接抛出空指针异常 NullPointerException，程序崩溃！

String str = null;
str.length(); //❌报错！null没有对象，不能调用方法

所以要先判断不等于 null 再使用：

if(str != null){
    //只有str不是null，才执行
    System.out.println(str.length());
}
用法 3：方法返回值，返回 null 代表 “找不到、没有结果”

public String getInfo(){
    return null; //返回，代表没有有效数据
}

3. 对比：基本类型 vs 包装类（null 对比）

//基本类型，不能null
int a;
a = null; //❌报错

//包装类对象，可以null
Integer b = null; //✅合法

Integer b = null：b 这个引用，不指向任何 Integer 对象。
注意：这不等于数字 0！null≠0！！
null：没有对象；0是实实在在数字。
Integer x = null;
Integer y = 0;
//完全两码事！

4. 自动装箱拆箱时的巨大坑（考试高频）
Integer obj = null;
int real = obj; //拆箱！！运行时报空指针！

解析：
obj 是 null（没有对象），拆箱要拿对象里面的 int 值，但是对象不存在，直接崩溃。
只要包装类对象有可能是 null，不要直接拆成基本类型，先判断obj != null。
5.null 不能做的事
不能赋值给 8 种基本类型 int char double boolean...
null不是数字 0，不是字符 '\0'，不是 false。
不能调用null.方法()，直接空指针。

汇总记忆
基本类型：char、int、boolean → 一律不能 = null
对应的包装类：Character、Integer、Boolean → 对象，可以 = null