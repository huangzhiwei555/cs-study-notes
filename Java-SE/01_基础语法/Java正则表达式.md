Java 正则表达式

正则表达式定义了字符串的模式。

正则表达式可以用来搜索、编辑或处理文本。

正则表达式并不仅限于某一种语言，但是在每种语言中有细微的差别。

Java 提供了 java.util.regex 包，它包含了 Pattern 和 Matcher 类，用于处理正则表达式的匹配操作。

正则表达式实例
正则表达式实例
一个字符串其实就是一个简单的正则表达式，例如 Hello World 正则表达式匹配 "Hello World" 字符串。

.（点号）也是一个正则表达式，它匹配任何一个字符如："a" 或 "1"。

下表列出了一些正则表达式的实例及描述：

正则表达式	描述
this is text

匹配字符串 "this is text"

this\s+is\s+text

注意字符串中的 \s+。

匹配单词 "this" 后面的 \s+ 可以匹配多个空格，之后匹配 is 字符串，再之后 \s+ 匹配多个空格然后再跟上 text 字符串。

可以匹配这个实例：this is text

^\d+(\.\d+)?

^ 定义了以什么开始

\d+ 匹配一个或多个数字

? 设置括号内的选项是可选的

\. 匹配 "."

可以匹配的实例："5", "1.5" 和 "2.21"。

java.util.regex 包
java.util.regex 包是 Java 标准库中用于支持正则表达式操作的包。

java.util.regex 包主要包括以下三个类：

Pattern 类：
pattern 对象是一个正则表达式的编译表示。Pattern 类没有公共构造方法。要创建一个 Pattern 对象，你必须首先调用其公共静态编译方法，它返回一个 Pattern 对象。该方法接受一个正则表达式作为它的第一个参数。

Matcher 类：
Matcher 对象是对输入字符串进行解释和匹配操作的引擎。与Pattern 类一样，Matcher 也没有公共构造方法。你需要调用 Pattern 对象的 matcher 方法来获得一个 Matcher 对象。

PatternSyntaxException：
PatternSyntaxException 是一个非强制异常类，它表示一个正则表达式模式中的语法错误。

以下实例中使用了正则表达式 .*runoob.* 用于查找字符串中是否包了 runoob 子串：




//## Pattern（模板）

类比：把正则字符串 “编译” 成机器能看懂的规则说明书。
正则只是普通字符串，直接传给 Matcher 效率很低，所以先编译。 <

// 把正则字符串编译成Pattern对象
Pattern pattern = Pattern.compile("this\\s+is\\s+text");

- 注意 Java 字符串内部`\`要转义，写`\\s`，不是`\s`。
- 只编译一次，重复使用，性能更好。


//## Matcher（执行者，干活的人）

拿着上面编译好的 Pattern，绑定你要处理的目标字符串，做匹配工作。

Matcher matcher = pattern.matcher("this   is    text");


### Matcher 三个最核心方法

1. **`matches()`**：**整个字符串从头到尾必须完全匹配模板**，全部对上才返回 true。

> 
> 好比校验输入是不是数字，整个输入必须是数字，前后不能多出别的字符。
> 对应截图正则例子：`^\\d+(\\.\\d+)?$`，用来校验整数 / 小数，用`matches()`。

2. **`find()`**：不需要全部匹配，**在字符串里面向后搜索，找到任意一处子串符合规则就返回 true**。
可以放在 while 循环，遍历找出文本里全部匹配片段。
3. **`group()` 获取捕获分组**
正则里小括号`()`代表捕获分组，可以把括号匹配到的内容单独抓出来。

- `group(0)`：整个完整匹配到的全部内容
- `group(1)`：第一个括号捕获的内容
- `group(2)`：第二个括号捕获的内容

示例正则：`^\\d+(\\.\\d+)?$`
`(\\.\\d+)` 是第 1 分组，用来抓取小数部分。

String numStr = "12.34";
Pattern p = Pattern.compile("^\\d+(\\.\\d+)?$");
Matcher m = p.matcher(numStr);
if(m.matches()){
    System.out.println(m.group(0)); // 12.34 全部匹配结果
    System.out.println(m.group(1)); // .34  括号抓到的小数部分
}

//

## 极简流程口诀（费曼记忆）

1. 写正则字符串；
2. `Pattern.compile()`编译模板；
3. `pattern.matcher(待处理字符串)`得到 Matcher；
4. 调用`matches()`全匹配校验 / `find()`查找子串；
5. `group()`拿出括号捕获到的数据。

import java.util.regex.*;
 
class RegexExample1{
   public static void main(String[] args){
      String content = "I am noob " +
        "from runoob.com.";
 
      String pattern = ".*runoob.*";
 
      boolean isMatch = Pattern.matches(pattern, content);
      System.out.println("字符串中是否包含了 'runoob' 子字符串? " + isMatch);
   }
}
## 1. 正则模板 `".*runoob.*"` 拆开讲

- `.`：匹配**任意 1 个字符**（换行除外）
- `*`：代表前面这个东西，可以出现 **0 次～无数次**
- `.*` = 随便什么字符，有没有都行，随便多长

所以整句：
`.*runoob.*`


翻译：**前面随便一堆东西 + 必须有 runoob + 后面随便一堆东西**

2. `Pattern.matches(a,b)` 重点！

`Pattern.matches(正则, 待检查字符串)`
👉 **它等价于 `Pattern.compile(a).matcher(b).matches()`**
也就是：**做完整字符串匹配，整个字符串必须完全符合正则规则，才返回 true**。

这里`.*runoob.*`刚好适配完整匹配：
整个字符串，前面随便，中间有 runoob，后面随便 → 返回`true`。

这里`.*runoob.*`刚好适配完整匹配：
整个字符串，前面随便，中间有 runoob，后面随便 → 返回`true`。

> 
> ⚠️坑：很多初学者以为`Pattern.matches`是 “查找有没有子串”，不是！它永远校验**整个字符串**。
> 如果你写正则只写 `"runoob"`，调用`Pattern.matches("runoob", content)`，直接返回 false！
> 因为 content 整串不等于 runoob，只是里面包含 runoob。想要用 matches 判断 “是否包含某词”，前后必须带上`.*`。

## 3. 和之前学的两套用法对比

### 方式 1：这个示例里的静态方法（一次性简单校验）

Pattern.matches(pattern,content);


好处：代码短，一行写完。
坏处：**每次调用，内部都会重新编译正则模板**。循环里面大量调用，性能差。

###方式 2：Pattern+Matcher 分开（正式推荐，循环 / 多次匹配）
//只编译1次
Pattern p = Pattern.compile(".*runoob.*");
Matcher m = p.matcher(content);
boolean isMatch = m.matches();

把编译抽出来，多次复用 Pattern 对象，效率更高

### 想要 “查找子串” 不用全匹配？用 find ()

如果你不想写前后`.*`，只想找字符串里面有没有出现 runoob 这个片段：

Pattern p = Pattern.compile("runoob");
Matcher m = p.matcher(content);
boolean found = m.find(); //find：只要找到一处子片段就true
System.out.println(found); //true


记忆口诀：
`matches()`：**从头到尾全部对上**，需要`.*`包裹关键词。
`find()`：**只要找到一小块就可以**，不需要前后`.*`

## 4. 运行流程梳理一遍

1. content 完整字符串：`I am noob from runoob.com.`
2. 正则模板：`.*runoob.*`，要求：整串，中间必须存在 runoob。
3. `Pattern.matches`把模板编译，拿 content 做全匹配。
4. content 确实中间包含 runoob，返回`true`，打印输出。

### 极简总结

1. `.*xxx.*` 专门配合`matches()`，用来表达：**整个字符串里面包含 xxx**。
2. `Pattern.matches()`底层调用的是`matcher.matches()`，做**完整字符串校验**，不是找子串。
3. 如果只想搜索片段，优先用`matcher.find()`，不用写`.*`。
4. 频繁循环匹配，不要用静态`Pattern.matches`，手动`compile`编译一次复用 Pattern。

捕获组
捕获组是把多个字符当一个单独单元进行处理的方法，它通过对括号内的字符分组来创建。

例如，正则表达式 (dog) 创建了单一分组，组里包含"d"，"o"，和"g"。

捕获组是通过从左至右计算其开括号来编号。例如，在表达式（（A）（B（C））），有四个这样的组：

((A)(B(C)))
(A)
(B(C))
(C)
可以通过调用 matcher 对象的 groupCount 方法来查看表达式有多少个分组。groupCount 方法返回一个 int 值，表示matcher对象当前有多个捕获组。

还有一个特殊的组（group(0)），它总是代表整个表达式。该组不包括在 groupCount 的返回值中。

实例
下面的例子说明如何从一个给定的字符串中找到数字串：

import java.util.regex.Matcher;
import java.util.regex.Pattern;
 
public class RegexMatches
{
    public static void main( String[] args ){
 
      // 按指定模式在字符串查找
      String line = "This order was placed for QT3000! OK?";
      String pattern = "(\\D*)(\\d+)(.*)";
 
      // 创建 Pattern 对象
      Pattern r = Pattern.compile(pattern);
 
      // 现在创建 matcher 对象
      Matcher m = r.matcher(line);
      if (m.find( )) {
         System.out.println("Found value: " + m.group(0) );
         System.out.println("Found value: " + m.group(1) );
         System.out.println("Found value: " + m.group(2) );
         System.out.println("Found value: " + m.group(3) ); 
      } else {
         System.out.println("NO MATCH");
      }
   }
}


## 1. 把正则 `"(\\D*)(\\d+)(.*)"`拆开

> 
> Java 字符串，`\\D`才代表正则的`\D`
> 一共**3 个括号，3 个捕获分组**

1. `(\\D*)` 👉 group(1)`\D` = **非数字字符**；`*` = 0 个或多个
含义：抓**数字出现之前所有不是数字的文本**。
2. `(\\d+)` 👉 group(2)`\d` = 数字；`+` = 至少 1 个
含义：抓**连续的一串数字**。
3. `(.*)` 👉 group(3)`.`任意字符，`*`任意多，抓**数字后面剩下全部内容**。

`group(0)`：特殊，代表**整个 find 匹配成功的完整一大段**，不是括号分组。

### 拿测试字符串：`This order was placed for QT3000! OK?`做实例

- group0：`This order was placed for QT3000! OK?`（全部匹配到的串）
- group1：`This order was placed for QT` 👉 **数字 3000 之前的非数字**
- group2：`3000` 👉 **抓到的数字串**
- group3：`! OK?` 👉 **数字后面剩下的内容**