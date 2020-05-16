# 以下内容以V8引擎为例说明
# 前言
Javascript是一门动态语言，采用的是解释型的方式进行执行代码，对于V8来说，采用的是字节码+JIT（即时编译器）的方式，现将代码通过解析器转成AST，然后通过解释器解析成字节码，再通过JIT虚拟机解释成对应机器码，交付硬件进行执行。


# V8引擎执行一段Javascript原理
### 涉及概念
1. AST抽象语法树：由解析器解析源代码生成的数据对象
   1.1 词法分析
   1.2 语法分析
   1.3 
2. 解释器Ignition：负责将AST-》字节码（二进制文件）
   2.1 负责将AST->字节码
   2.2 也负责将字节码->机器码交付CPU执行
3. 编译器TurboFan：负责将字节码优化并缓存可以提效的机器码
4. 字节码配合解释器和编译器的技术成为即时编译器(JIT)
##### 示例代码：
```
let a = 1;
function aa(){
    console.log(a);
}
```
##### V8 执行流程图
1. v8启动，初始化执行环境(堆和栈控件，全局作用域，全局执行上下文，事件循环系统，其他如内置对象，函数库等)
2. 读取一段js代码获取一个js文件
3. 交付AST解析器解析生成AST（[v8自研解析器区别于esprima扩展](https://msd.misuland.com/pd/4146263708462486656)）
   3.1 词法分析分词tokenize
       3.1.1 分词将代码分割成语法单元数组（tokens）
```
[
    {
        "type": "Keyword",
        "value": "let",
        "range": [
            0,
            3
        ]
    },
    {
        "type": "Identifier",
        "value": "a",
        "range": [
            4,
            5
        ]
    },
    {
        "type": "Punctuator",
        "value": "=",
        "range": [
            7,
            8
        ]
    },
    {
        "type": "Numeric",
        "value": "1",
        "range": [
            10,
            11
        ]
    },
    ...
]
```
       3.1.2 
   3.2 语法分析分析语义parse
```
//AST
{
  "type": "Program",
  "start": 0,
  "end": 47,
  "body": [
    {
      "type": "VariableDeclaration",
      "start": 0,
      "end": 10,
      "declarations": [
        {
          "type": "VariableDeclarator",
          "start": 4,
          "end": 9,
          "id": {
            "type": "Identifier",
            "start": 4,
            "end": 5,
            "name": "a"
          },
          "init": {
            "type": "Literal",
            "start": 8,
            "end": 9,
            "value": 1,
            "raw": "1"
          }
        }
      ],
      "kind": "let"
    },
    {
      "type": "FunctionDeclaration",
      "start": 11,
      "end": 47,
      "id": {
        "type": "Identifier",
        "start": 20,
        "end": 22,
        "name": "aa"
      },
      "expression": false,
      "generator": false,
      "async": false,
      "params": [],
      "body": {
        "type": "BlockStatement",
        "start": 24,
        "end": 47,
        "body": [
          {
            "type": "ExpressionStatement",
            "start": 30,
            "end": 45,
            "expression": {
              "type": "CallExpression",
              "start": 30,
              "end": 44,
              "callee": {
                "type": "MemberExpression",
                "start": 30,
                "end": 41,
                "object": {
                  "type": "Identifier",
                  "start": 30,
                  "end": 37,
                  "name": "console"
                },
                "property": {
                  "type": "Identifier",
                  "start": 38,
                  "end": 41,
                  "name": "log"
                },
                "computed": false
              },
              "arguments": [
                {
                  "type": "Identifier",
                  "start": 42,
                  "end": 43,
                  "name": "a"
                }
              ]
            }
          }
        ]
      }
    }
  ],
  "sourceType": "module"
}
```
   3.3 生成相关作用域存放相关变量
```

Global scope:
global { // (0x7fd974022048) (0, 24)
  // will be compiled
  // 1 stack slots
  // temporary vars:
  TEMPORARY .result;  // (0x7fd9740223c8) local[0]
  // local vars:
  VAR a;  // (0x7fd974022298)
}
```
4. AST交付编译器Ignition编译生成字节码(平台无关的中间代码，中间做了很多优化)
5. Ignition通过TurborFan优化编译器检查是否有热点代码，无解释成机器语言执行，有则直接读取热点机器码执行
6. Ignition执行过程中会有个监控器监控解释执行过程，如符合热点代码规则会提取交付TurboFan编译器优化并直接生成缓存二进制代码，用于Ignition执行时优化执行速度

# 


# 问题question
1. V8解释执行代码是一行一行还是大段？
2. 全局作用域与全局执行上下文区别？

# 参考
1. [编译器和解释器：V8是如何执行一段JavaScript代码的？](https://time.geekbang.org/column/article/131887?utm_source=pinpaizhuanqu&utm_medium=geektime&utm_campaign=guanwang&utm_term=guanwang&utm_content=0511)
2. [V8是如何执行一段JavaScript代码的？](https://time.geekbang.org/column/article/211682?utm_source=pinpaizhuanqu&utm_medium=geektime&utm_campaign=guanwang&utm_term=guanwang&utm_content=0511)
3.[JavaScript 引擎 V8 执行流程概述](https://www.cnblogs.com/vivotech/p/12029523.html)
4.[平庸前端码农之蜕变 — AST](https://juejin.im/post/5bfc21d2e51d4544313df666)