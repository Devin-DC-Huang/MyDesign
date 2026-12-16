## 背景

这个设计的初衷是要解决开源社区的快速开始文档测试问题。社区文档很多都是非结构化的方式，即使交给agent也难以测试。

业界通常的优秀实践是由测试代码生成文档，直接看护测试用例，这样文档和测试就统一了。

对于一个单独的软件社区，形成一个测试框架和测试用例，但是这样的测试框架通常比较复杂，上手有成本。

那么我就想着，可以直接能不能直接测试markdown，用一些用户无法直接看到的内容做测试控制。

## 设计目标

实现一套**文档即测试**的契约与框架，满足：

1. **读者无感**：不新增渲染语法，不引入测试噪音，文档照常是操作手册
2. **一份真相**：被执行的命令与读者看到的命令是同一段文本
3. **契约错误提前暴露**：文档写错在跑第一条命令之前就失败
4. **多生态可复用**：同一套框架服务几十个不同生态的项目，只区分 `shell` / `python` 两种语言。
5. **实现简单**：不需要引入额外复杂的测试框架

## 设计逻辑

整个设计逻辑就是将文档中的代码块抽取出来，进行执行对比。一个执行的代码块的输出和一个测试展示的代码块里面的内容进行对比。

主要是借助markdown的代码块的 \`\`\` 支持拼接一段文字的能力，比如  \`\`\`python ，最终python并不会展示到代码块中，来实现对用户的屏蔽。

### 具体规则

设计以下规则：

1. 每个代码块有各种不同的标签开头，这个标签后面的同一行内容都会作为规则或者未来预留规则的一部分
2. 每个标签都需要定义一个id，同一个标签下，不能有重复的id（可以没有id，只有需要配对的，比如#test和#test-result）
3. 测试代码块用 #test 开头作为标签
4. 测试的预期输出用 #test-result 开头作为标签
5. 每个测试代码块（#test标签）如果要被测试到，需要有一个id相同的对应的#test-result标签
6. 如果只是一个不需要测试，但需要执行的代码块，称为加载代码块，用 #test-setup 开头作为标签
7. 每个测试代码块需要指定语言，目前支持 `shell` 和 `python`（`#test-result` 不需要）
8. 标签里的不同参数，用空格分隔
9. 整个代码块的加载顺序是按照文档的从前到后的顺序，无标签的代码块会跳过。
10. 用\<!-- -->注释可以用来加载一些隐藏的#test-setup代码块，也只能加载#test-setup

### 样例

下面用一个最小可跑的 quick-start 片段，把 10 条主要规则都演示到。

#### 规则 1 / 3 / 4 / 7 / 8：基本配对，指定语言（#test-result 不需要），多个空格分隔参数

````markdown
```python #test id="somke"

print(1 + 2)

print(2 + 2)

```

```python #test-result id="somke" fuzzy='xxx'

3

xxx

```
````

`#test` 块用 `id="somke"` 标记，`#test-result` 块用同 `id` 配对；`python` / `shell` 是 `#test` 块必填的语言前缀（规则 7），`#test-result` **不需要**语言前缀（也是规则 7）。`id="somke" fuzzy='xxx'` 这两个参数用空格分隔（规则 8）。

#### 规则 5：id 配对

````markdown
```shell #test id="pwd"

pwd

```

```shell #test-result id="pwd"

/hdc

```
````

`#test id="pwd"` 必须有**一个** `id="pwd"` 的 `#test-result` 配对；缺一个或多个都让 runner 报告"未配对 / 重复配对"并整体失败。

#### 规则 2：同标签下 id 必须唯一

````markdown
```shell #test id="dup"

echo a

```

```shell #test id="dup"

echo b

```

```shell #test-result id="dup"

b

```
````

同一 `#test` 标签下出现重复 `id="dup"` 是文档错误，runner 报告"重复 id"并整体失败；其他标签（`#test-result` / `#test-setup`）的 `id` 也各自独立唯一——`#test` 与 `#test-result` 的 `id` 在另一维度上必须配对相等。

#### 规则 6：加载代码块 #test-setup

````markdown
```shell #test-setup store="today"

date +%Y-%m-%d

```

# stdout: 2026-08-20
````

`#test-setup` 它的 stdout 全部由 `store='today'` 捕获，stderr 与退出码不参与（脚本非零退出让整个 doc fail）。

#### 规则 9：按文档顺序执行，无标签代码块被跳过

````markdown
```shell

# 无标签的代码块

echo "this block is skipped"

```

```shell #test id="after-skip"

echo "after skip"

```

```shell #test-result id="after-skip"

after skip

```
````

无任何标签前缀的代码块被 runner 完全跳过——既不执行也不参与测试。runner 按文档从前到后只处理有标签的块，块之间的相对顺序就是执行顺序；本例里 `#test id="after-skip"` 紧跟一个被跳过的块，runner 仍然只看到 `after-skip` 并执行它。

#### 规则 10：用 HTML 注释隐藏 #test-setup

````markdown
<!-- 这是一个隐藏的环境初始化块，markdown 渲染器会丢掉注释里的全部内容，读者看不到

```shell #test-setup store="home"

echo $HOME

```

-->
````

HTML 注释 `<!-- ... -->` 可用来包裹 `#test-setup` 块，让它**不渲染到页面上**——markdown 渲染器直接丢掉注释内容，读者看不到这段代码；但 runner 读的是源文件，仍会执行并 `store`。这条规则**只对 `#test-setup` 有效**：`#test` / `#test-result` 是给读者抄、给读者看的，注释隐藏它们会让 runner 也看不到对应块，整个 doc 直接 fail。

## 测试结果 #test-result的扩展规则

1. 默认模糊匹配的内容是 '...' 会被解析为正则的非贪婪匹配，支持多行
2. 如果要指定被模糊的字符，使用 fuzzy='xxx' ，这里 xxx 就会被替换成非贪婪匹配，可以指定多个，当指定了fuzzy，默认的'...'会被当作普通字符
3. 可以使用disable_fuzzy来取消所有的非贪婪匹配，包括默认的，配置了fuzzy，会报错

### 样例

#### 默认 `...`

````markdown
```shell #test id="hello-default"

echo "hello"

echo "world"

```

```shell #test-result id="hello-default"

hello

...

```
````

`...` 作为占位符匹配任意内容（正则非贪婪，支持跨行）；上面例子匹配 `world` 的一行。

#### `fuzzy='xxx'`

````markdown
```shell #test id="py-version"

python --version

```

```shell #test-result id="py-version" fuzzy='xxx'

Python 3.xxx

```
````

当默认 `...` 与文档中其他含义冲突，可用 `fuzzy='xxx'` 改用其他占位符；`xxx` 在本例里被解析为**非贪婪匹配**，可覆盖 `3.12.5`、`3.11.10` 等输出。

#### `disable_fuzzy`

````markdown
```shell #test id="literal-dots"

echo "output: ... here"

```

```shell #test-result id="literal-dots" disable_fuzzy

output: ... here

```
````

`disable_fuzzy` 是**无值参数**（直接写名字，不带 `=`）：所有 placeholder（包括默认的 `...` 和 `fuzzy=` 声明过的）都被视为字面字符匹配。本例中 expected 里的 `...` 不再是非贪婪通配，而是必须按字面出现的三个点。

**互斥约束**：和 `fuzzy=` 一起写会直接报错 `disable_fuzzy conflicts with fuzzy=`：

````markdown
```shell #test-result id="bad" fuzzy='xxx' disable_fuzzy

...

```
````

这条会抛 `LabelSpecError`，所以两者只能选一个。

## 加载代码块 #test-setup的扩展规则

1. 支持将代码块执行的输出到变量里为后续使用，使用 store='xxx' , xxx 作为变量名，可以被后续其他标签引用，如果重复设置，后面的store='xxx'会覆盖前面的。其中代码块执行失败的输出不会被store。

### 样例

````markdown
```shell #test-setup store="today"

date +%Y-%m-%d

```

```shell #test-setup store="today"

date +%H:%M:%S

```
````

执行后 `today` 被存为 `2026-08-20`，然后**被第二次 `store='today'` 覆盖为 `14:23:45`**——后面的 `#test` 块引用到的是覆盖后的值。stderr 与退出码不参与（失败退出让整个 doc fail）。

## 获取被#test-setup store的变量

1. 在标签里使用 load='xxx>>yyy' ，其中xxx是当前代码块之前历史用store='xxx' 存储过的xxx，yyy是当前代码块里希望被加载进去的，以<yyy>的格式。如果有多个，可以写多次load='xxx>>yyy'

### 样例

````markdown
```shell #test-setup store="user"

whoami

```

# 比如这里whoami输出：hdc

```shell #test id="greet" load="user>>name"

echo "hello <name>"

```

```shell #test-result id="greet"

hello hdc

```
````

`xxx>>yyy` 中 `xxx` 是 `store` 时用的变量名，`yyy` 是当前块里**新**的占位符名。`<name>` 在命令执行和预期输出比对前都会被 `load` 替换为 `store` 捕获的实际值（如 `hdc`）。

#### 多个 `load`

````markdown
```shell #test-setup store="host"

hostname

```

# 这里输出：host

```shell #test-setup store="user"

whoami

```

# 这里输出：hdc

```shell #test id="prompt" load="host>>h" load="user>>u"

echo "<u>@<h>"

```

```shell #test-result id="prompt"

hdc@host

```
````

多次 `load` 用空格分隔，分别注入不同占位符；`<h>` / `<u>` 在命令与预期输出里都会被替换为实际值。

## 实现

整个实现是一条固定的流水线，四个阶段顺序执行，每个阶段的输入输出都是明确的数据结构：

| 阶段 | 做什么 | 输入 | 输出 | 失败时 |
|---|---|---|---|---|
| **取文档** | 按地址把被看护的 markdown 拉下来 | 环境变量指定的文档地址 | 文档全文 | 拉取失败 → 直接失败，**不降级读本地副本** |
| **解析** | 抽出代码块、识别标签、校验契约 | 文档全文 | 执行计划 + 期望注册表 | 契约违规 → 报「文档写错了」，此时一条命令都还没跑 |
| **执行** | 按计划逐块跑、比对输出 | 执行计划 + 期望注册表 | 逐步日志 | 命令非零退出 / 输出不匹配 → 报「行为不符」 |

两个中间数据结构把四段串起来：

| 数据结构 | 内容 | 作用 |
|---|---|---|
| **执行计划** | 一个按文档顺序排好序的命令列表（准备命令 / 被测命令） | 顺序即语义：文档怎么写，命令就怎么跑 |
| **期望注册表** | 一张「编号 → 期望输出」的表 | 期望不进执行计划，只在比对时按编号取 |

这样切分有一处关键收益：**「解析期」和「执行期」的失败语义被彻底分开**。契约问题（缺配对、编号重复、参数拼错）报「文档写错了」，行为问题（命令崩了、输出对不上）报「行为不符」——两者在看护日志里一眼可分：前者要改文档，后者要查环境或上游。

总览流程：

```mermaid
flowchart TD
D["文档地址"] --> P["取文档"]
P --> S["解析<br/>抽块 + 读标签 + 校验"]
S -->|违反契约| E1["文档写错了<br/>尚未执行任何命令"]
S -->|契约合法| C[("执行计划<br/>按文档顺序")]
S -->|契约合法| R[("期望注册表<br/>编号 → 期望")]
C --> X["执行<br/>逐块跑 + 比对"]
R --> X
X -->|退出码非 0 / 输出不匹配| E2["行为不符"]
X -->|全部通过| OK["通过"]
```

### 解析

| 标签 | 变成什么 | 关键字段 |
|---|---|---|
| `#test-setup` | 准备命令 | 命令内容、变量名（可空）、是否藏在注释里、语言、要注入的占位符 |
| `#test` | 被测命令 | 编号、命令内容、语言、要注入的占位符（**不带期望**） |
| `#test-result` | 期望输出（进注册表） | 编号、期望文本、生效的通配符集合、是否关闭模糊匹配、要注入的占位符 |

流程：

```mermaid
sequenceDiagram
autonumber
participant D as 文档文本
participant S as 扫描器
participant P as 解析器
participant V as 校验器
participant Q as 执行计划 + 期望注册表
D->>S: markdown 全文
S->>S: 按标准语法扫代码围栏
S->>S: 再扫一遍 HTML 注释里的围栏
S->>P: 块列表 [(信息串, 内容, 是否在注释里)]
loop 每个块
P->>P: 切信息串 → 语言 + 标签 + 参数
alt 无标签
P-->>P: 丢弃 (规则 9)
else 有标签
P->>P: 校验参数形态 (引号 / 无值参数 / 未知参数名)
end
end
P->>V: 解析后的块列表
alt 违反契约
V-->>D: 报「文档写错了」 (带出错的块内容)
else 契约合法
V->>Q: 执行计划 + 期望注册表
end
```

### 校验

| 检查 | 依据 | 违反时报什么 |
|---|---|---|
| 注释里只允许准备块 | 规则 10 | 注释里出现了给读者看的标签 |
| 执行类块必须写白名单内的语言 | 规则 7 | 缺语言，或语言不支持 |
| 同一标签下编号不能重复 | 规则 2 | 编号重复，并指出是哪个标签下 |
| 每个被测块必须有同编号的期望 | 规则 5 | 缺配对（反向不查：多出来的期望被忽略） |
| 引用的变量必须更早出现过 | 扩展规则 | 顺序错了 |

流程：

```mermaid
sequenceDiagram
autonumber
participant V as 校验器
participant R as 规则集
participant E as 契约错误
V->>R: 规则 10 — 注释里的标签是不是准备块?
alt 不是
R-->>E: 报「注释里只能放准备块」
end
V->>R: 规则 7 — 执行类块的语言是否在白名单内?
alt 缺语言或不在白名单
R-->>E: 报「缺语言 / 语言不支持」(带块内容)
end
V->>R: 规则 2 — 同一标签下编号是否重复?
alt 重复
R-->>E: 报「编号重复」
end
V->>R: 规则 5 — 每个被测块是否有同编号的期望?
alt 缺配对
R-->>E: 报「没有配对的期望」
end
V->>R: 扩展规则 — 引用的变量是否在更早处出现过?
alt 顺序错
R-->>E: 报「引用了还没出现的变量」
end
```

### 执行

执行阶段按文档顺序逐块处理：

1. **先做占位符替换**
2. **执行命令**
3. **比对**

流程：

```mermaid
sequenceDiagram
autonumber
participant E as 执行器
participant B as 代码块
participant R as 期望注册表
E->>E: 变量表 = {}
loop 按文档顺序逐块
E->>E: 替换占位符 (把变量值注入本块占位符)
E->>B: 子进程: bash / python (参数列表, 不经外层 shell)
B-->>E: 退出码 / 标准输出 / 错误输出
alt 退出码非 0
E-->>E: 报「行为不符」(附错误输出)
else 是准备块且有变量名
E->>E: 变量表["x"] = 标准输出 (去尾部空白)
else 是被测块 (按编号取期望)
E->>R: 按编号取期望
R-->>E: 期望文本 (占位符已替换)
alt 正则匹配 (通配符位置换成非贪婪匹配)
E-->>E: OK
else 不匹配
E-->>E: 逐行列出期望 / 实际 → 报「行为不符」
end
end
end
```
