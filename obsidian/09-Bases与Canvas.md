# 09 Bases 与 Canvas：把笔记变成可查询的视图和可读写的画布

> 对照 Obsidian 官方帮助文档（[Bases 语法](https://help.obsidian.md/bases/syntax)、[Bases 函数](https://help.obsidian.md/bases/functions)、[Bases 视图](https://help.obsidian.md/bases/views)、[属性](https://help.obsidian.md/properties)、[Canvas](https://help.obsidian.md/canvas)、[JSON Canvas 规范 1.0](https://jsoncanvas.org/spec/1.0/)）核实，核实日期 **2026-11-24**；版本以官方为准。

Bases 回答「笔记有了属性之后，怎么按属性去看」，Canvas 回答「笔记之间的关系，怎么摆出来」。对 Agent 来说，两者的价值都不在界面，而在文件：`.base` 是一段声明式 YAML，`.canvas` 是一份开放的 JSON。查询条件不必塞进提示词，画布结构也不必靠截图去猜。

这一篇只讲两件事：这两类文件怎么写，Agent 怎么用它们。更通用的检索通道见 [MCP 与 RAG 知识库](./03-MCP与RAG知识库.md)，命令行的安装与通用语法见 [Obsidian CLI 与 URI](./07-Obsidian-CLI与URI.md)。

## 一、Bases 是什么

先记三句话。

1. **base 是一个 `.base` 文件。** 在 Obsidian 里新建 base，它就按这个扩展名保存。平时用界面编辑，也可以手改语法，还能嵌进代码块。
2. **一个 base 定义视图、筛选、公式。** 它必须是合法 YAML，并符合官方定义的结构。
3. **默认包含 vault 里的每一个文件。** 官方语法页专门点明：这里没有 SQL 或 Dataview 里那种 `from`、`source`。数据集就是整个仓库，靠 `filters` 往下收。

第三句是理解 Bases 的关键。它不是一张需要你录入的表，而是盖在整个仓库上的一层视图：笔记留在原地，属性写在各自的 frontmatter 里，base 只负责「按什么条件挑、按什么样子摆」。所以一个 base 可以带多个视图，每个视图有自己的显示、排序、筛选配置。官方举的例子是一个叫 Books 的 base，里面同时有 Reading list 和 Recently finished 两个视图。

### 与社区查询插件的取舍

官方语法页自己拿 SQL 和 Dataview 做对照，说明它们是同一类需求的两种解法。下表只写官方页面能支撑的结论；Dataview 的语法和能力边界以插件文档为准，这里不下判断。

| 维度 | Bases | 社区查询插件（如 Dataview） |
| --- | --- | --- |
| 来源 | Obsidian 内置，视图类型分「内置」和「插件新增」两类 | 社区插件 |
| 数据源 | 不声明，默认全库，用 `filters` 收窄 | 官方页以它的 `from` / `source` 写法作对照 |
| 配置形态 | `.base` 文件，合法 YAML，界面与手改皆可 | 以插件文档为准 |
| 可扩展 | 视图类型可由插件补充；筛选函数现在就允许插件添加，公式函数的插件扩展官方写的是「将来支持」 | 以插件文档为准 |
| 适合谁 | 不想多装插件，又需要表格、卡片、列表、看板、地图多种布局 | 已经用熟插件，或依赖它特有能力的库 |

选型一句话：新库、需求是「按属性看」，先用 Bases；已经在插件上有大量积累，不必为了统一而迁移。

## 二、`.base` 文件语法

### 2.1 全貌示例

下面是官方给出的示例。五个顶层段落各管一件事，后面逐段拆。

```yaml
filters:
  or:
    - file.hasTag("tag")
    - and:
        - file.hasTag("book")
        - file.hasLink("Textbook")
    - not:
        - file.hasTag("book")
        - file.inFolder("Required Reading")
formulas:
  formatted_price: 'if(price, price.toFixed(2) + " dollars")'
  ppu: "(price / age).toFixed(2)"
properties:
  status:
    displayName: Status
  formula.formatted_price:
    displayName: "Price"
  file.ext:
    displayName: Extension
summaries:
  customAverage: 'values.mean().round(3)'
views:
  - type: table
    name: "My table"
    limit: 10
    groupBy:
      property: note.age
      direction: DESC
    filters:
      and:
        - 'status != "done"'
        - or:
            - "formula.ppu > 5"
            - "price > 2.1"
    order:
      - file.name
      - file.ext
      - note.age
      - formula.ppu
      - formula.formatted_price
    summaries:
      formula.ppu: Average
```

### 2.2 filters：收窄数据集

`filters` 里可以是一条字符串语句，也可以是一个递归定义的筛选对象。对象里只放 `and`、`or`、`not` 三者之一，值是列表；列表元素既可以是另一个筛选对象，也可以是一条字符串语句。

| 键 | 取值 | 语义 |
| --- | --- | --- |
| `filters` | 字符串语句，或筛选对象 | 入口 |
| `and` | 列表 | 组内条件全部成立 |
| `or` | 列表 | 组内任一条件成立 |
| `not` | 列表 | 组内任一条件成立，则该结果不显示 |

三条规则最容易漏：

- **筛选有两个层级。** 顶层 `filters` 对 base 的所有视图生效；视图自己的 `filters` 只对该视图生效。
- **两个层级是 `AND` 关系。** 对某个视图求值时，两处筛选会拼接起来。视图里少了一条笔记，先看是不是被顶层条件挡掉了。
- **语句只有两种形态。** 一种是基本比较，用比较运算符；一种是函数调用。筛选和公式共用同一套语法与函数。

看懂全貌示例里的复杂筛选：带 `tag` 标签的；或者带 `book` 标签且链接到 Textbook 的；或者既没有 `book` 标签、又不在 Required Reading 文件夹里的。

### 2.3 formulas：派生新列

`formulas` 定义公式属性，base 里所有视图都能显示。

| 要点 | 说明 |
| --- | --- |
| 存储形态 | 在 YAML 里永远是字符串 |
| 输出类型 | 由底层数据的类型和所用函数的返回值决定 |
| 可用的运算 | 基本算术运算符和一组内置函数 |
| 引用笔记属性 | `note.price` 或 `note["price"]`；不写前缀时默认就是 `note` 属性 |
| 引用文件属性 | `file.size`、`file.ext`；也可以直接引用文件对象，如 `file.hasLink()` |
| 引用别的公式 | `formula.formatted_price`；可以引用，但不能循环引用 |

写公式时最容易在引号上翻车。文本字面量必须用单引号或双引号包住，而公式本身在 YAML 里也是字符串，于是出现嵌套引号：外层用一种，内层用另一种。

```yaml
formulas:
  formatted_price: 'if(price, price.toFixed(2) + " dollars")'
  ppu: "(price / age).toFixed(2)"
```

### 2.4 properties：显示配置

`properties` 段存放每个属性的配置信息。怎么用这些配置由具体视图决定，比如表格拿 `displayName` 当列标题。

```yaml
properties:
  status:
    displayName: Status
  formula.formatted_price:
    displayName: "Price"
  file.ext:
    displayName: Extension
```

显示名不参与筛选和公式。公式里引用属性，写的是属性原名，不是显示名。

### 2.5 summaries：汇总

汇总有两个地方，别混淆：

- **顶层 `summaries`** 定义自定义汇总公式。公式里的 `values` 是一个列表，装着结果集里所有笔记在该属性上的值；公式要返回单个值。
- **视图里的 `summaries`** 把属性名映射到汇总名，对该属性的所有行做聚合。

```yaml
summaries:
  customAverage: 'values.mean().round(3)'
```

官方对这个例子的解释是：`customAverage` 与默认的 `Average` 相同，只是保留的小数位不同。注意 `values.mean()` 并没有出现在函数页的清单里，用法以官方为准。

不写自定义，也有一批默认汇总可用：

| 汇总名 | 输入类型 | 含义 |
| --- | --- | --- |
| Average | Number | 所有数字的算术平均 |
| Min | Number | 最小值 |
| Max | Number | 最大值 |
| Sum | Number | 所有数字之和 |
| Range | Number | 最大值与最小值之差 |
| Median | Number | 中位数 |
| Stddev | Number | 标准差 |
| Earliest | Date | 最早日期 |
| Latest | Date | 最晚日期 |
| Range | Date | 最晚与最早之差 |
| Checked | Boolean | `true` 的个数 |
| Unchecked | Boolean | `false` 的个数 |
| Empty | Any | 空值的个数 |
| Filled | Any | 非空值的个数 |
| Unique | Any | 不重复值的个数 |

`Range` 在官方表里出现两次，一次对数字，一次对日期。

### 2.6 views：视图列表

`views` 是一个列表，每一项定义同一份数据的一个视图，数量不限。

| 键 | 作用 | 说明 |
| --- | --- | --- |
| `type` | 视图类型 | 从内置和插件新增的类型里选，如 `table`、`kanban` |
| `name` | 显示名 | 可用来指定默认视图 |
| `filters` | 视图级筛选 | 写法同顶层，只作用于本视图 |
| `groupBy` | 按属性分组 | `property` 指定属性，`direction` 指定排序方向（`ASC` 或 `DESC`）；每行的属性值决定它进哪个组 |
| `groupOrder` | 分组的顺序与显隐 | 存在时只显示列出的分组，且按此顺序；空列表隐藏全部分组；删掉它则按 `groupBy` 的顺序显示全部分组 |
| `summaries` | 属性名到汇总名的映射 | 对所有行做聚合 |
| `limit` | 限制行数 | 官方示例中为 `limit: 10` |
| `order` | 列的顺序 | 官方示例中按给定顺序列出 `file.name`、`note.age` 等列 |

`limit` 和 `order` 出现在官方示例里，但语法页没有逐项解释；各视图专属的其余键以官方为准。

分组排序的例子，只显示 Planned、In progress、Done 三组，且按这个顺序：

```yaml
views:
  - type: kanban
    name: Projects
    groupBy:
      property: note.status
      direction: ASC
    groupOrder:
      - Planned
      - In progress
      - Done
```

在被分组属性上没有取值的文件，在 `groupOrder` 里用 `null` 收进来。

视图可以带自己的键，用来保存状态或渲染所需的信息。官方对插件作者提了一条：不要占用核心 Bases 已经在用的键。官方还说明，将来会通过 API 允许视图读写这些值。

### 2.7 三类属性

| 种类 | 存在哪 | 适用范围 | 引用方式 |
| --- | --- | --- | --- |
| 笔记属性（Note properties） | Markdown 文件的 frontmatter | 只有 Markdown 文件有 | `note.author`，或简写 `author` |
| 文件属性（File properties） | 文件自身 | 所有文件类型，包括附件 | `file.ext` 等 |
| 公式属性（Formula properties） | `.base` 文件本身 | 本 base 内 | `formula.xxx` |

文件属性在两张官方表里列出的字段略有出入，这里合并成一张并标出差异：

| 字段 | 类型 | 含义 | 备注 |
| --- | --- | --- | --- |
| `file.name` | String | 文件名 | |
| `file.basename` | String | 不含扩展名的文件名 | 仅函数页列出 |
| `file.path` | String | 文件路径，相对 vault 根目录 | |
| `file.folder` | String | 所在文件夹的路径 | |
| `file.ext` | String | 扩展名 | |
| `file.size` | Number | 文件大小，单位字节 | |
| `file.ctime` | Date | 创建时间 | |
| `file.mtime` | Date | 修改时间 | |
| `file.tags` | List | 所有标签 | 语法页：正文和 frontmatter 里的标签；函数页：含内联标签 |
| `file.links` | List | 所有内部链接 | 语法页：含 frontmatter 里的 |
| `file.embeds` | List | 笔记里所有嵌入 | 仅语法页列出 |
| `file.backlinks` | List | 反向链接文件列表 | 仅语法页列出；性能开销大，vault 变化时不自动刷新 |
| `file.properties` | Object | 文件上的全部属性 | vault 变化时不自动刷新 |
| `file.file` | File | 文件对象 | 仅语法页列出；只能在特定函数里用 |

文件属性对所有文件类型可用。比如 `file.ext == "md"` 对所有 Markdown 文件为真，对其余文件为假。

### 2.8 `this`：随位置变化的「当前文件」

用 `this` 对象可以访问文件属性。它指向谁，取决于 base 显示在哪里。

| base 的位置 | `this` 指向 | 例子 |
| --- | --- | --- |
| 主内容区 | base 文件自身的属性 | `this.file.folder` 返回 base 所在文件夹的路径 |
| 嵌在别的文件里 | 外层文件的属性，即包含这个 base 的笔记或 Canvas | `this.file.name` 返回外层文件的名字，不是 base 的 |
| 侧边栏 | 主内容区的当前文件 | `file.hasLink(this.file)` 可以复刻反向链接面板 |

第二行是「一个 base 多处复用」的基础：同一个 base 嵌进不同的笔记，`this` 就跟着变。

## 三、运算符与类型系统

Bases 有一套类型系统，公式和筛选靠它把函数应用到属性上。

### 3.1 运算符

| 类别 | 运算符 | 说明 |
| --- | --- | --- |
| 算术 | `+` `-` `*` `/` `%` `( )` | 加、减、乘、除、取模、括号，例如 `radius * (2 * 3.14)` |
| 比较 | `==` `!=` `>` `<` `>=` `<=` | 可比较数字和日期；相等与不等可用于任何类型的值 |
| 布尔 | `!` `&&` `\|\|` | 非、与、或，结果是 `true` 或 `false` |

### 3.2 日期算术

日期可以用加减时长来偏移。时长单位每种有三种写法：

| 单位 | 含义 |
| --- | --- |
| `y`、`year`、`years` | 年 |
| `M`、`month`、`months` | 月 |
| `d`、`day`、`days` | 日 |
| `w`、`week`、`weeks` | 周 |
| `h`、`hour`、`hours` | 时 |
| `m`、`minute`、`minutes` | 分 |
| `s`、`second`、`seconds` | 秒 |

注意大小写：月是大写 `M`，分是小写 `m`。

常用写法，均取自官方语法页：

| 写法 | 结果 |
| --- | --- |
| `now() + "1 day"` | 从执行时刻起恰好 24 小时后的日期时间 |
| `file.mtime > now() - "1 week"` | 文件在一周内修改过则为 `true` |
| `date("2024-12-01") + "1M" + "4h" + "3m"` | `2025-01-01 04:03:00` |
| `note.release_date - today()` | 两个日期相减，得到时长 |
| `datetime.date()` | 取出带时间的日期的日期部分 |
| `datetime.format("YYYY-MM-DD")` | 按格式串格式化日期 |

`today()` 返回当前日期，`now()` 返回带时间的当前日期。

### 3.3 类型

| 类型 | 怎么写 | 要点 |
| --- | --- | --- |
| 字符串 | 单引号或双引号，如 `"message"` | 基本类型，不需要函数构造 |
| 数字 | 数字字面量，如 `1`、`(2.5)` | 可以加括号提高可读性 |
| 布尔 | `true`、`false`，不加引号 | 同为基本类型 |
| 日期 | `date("2025-01-01 12:00:00")` 构造 | 可加减时长、互相比较、相减得时长；可用字段和函数取其中的部分 |
| 列表 | `list()` 把单个元素包成列表 | `property[0]` 取第一个元素，下标从 0 起 |
| 对象 | `property.subprop` 或 `property["subprop"]` | 用点或方括号取字段 |
| 链接 | `link("filename")` 构造 | frontmatter 里的 wikilink 会被自动识别为链接对象，在视图里渲染成可点击的链接 |
| URL | frontmatter 里的 URL 会被自动识别 | 同样渲染成可点击的链接 |

链接这一块，官方给了几条规则：

- 第二个参数可设显示文本：`link("filename", "display")`，也可以传图标 `link("filename", icon("plus"))`。
- 任意字符串都能变成链接，如 `link(file.ctime.date().toString())`。
- 文件对象用 `file.asLink()` 转成链接，可带显示文本。
- 链接之间用 `==`、`!=` 比较：指向同一个文件即相等；文件不存在时，链接文本相同即相等。
- 链接可以和文件对象比较，如 `author == this`；也可以放进列表判断，如 `authors.contains(this)`。
- URL 同样用 `link()` 构造，第二个参数也是显示文本。

## 四、函数速查

官方说明：Bases 函数的行为遵循 JavaScript。除全局函数外，其余函数都挂在具体类型的值上，写成 `值.函数(参数)`。下面的示例与返回值均取自官方函数页。

### 4.1 全局函数

| 函数 | 作用 | 示例与备注 |
| --- | --- | --- |
| `escapeHTML(html)` | 转义字符串中的特殊字符，使其可安全放进 HTML | 返回字符串 |
| `date(date)` | 把字符串解析成日期对象 | 字符串格式为 `YYYY-MM-DD HH:mm:ss` |
| `duration(value)` | 把字符串解析成时长 | 与标量做运算时，时长必须写在左边，如 `duration('5h') * 2`；日期算术本身不需要显式解析 |
| `file(path)` | 返回给定文件或路径的文件对象 | 入参可以是字符串、文件对象或 URL，如 `file("path to file")` |
| `html(html)` | 把字符串转成可渲染为 HTML 的片段 | |
| `if(condition, trueResult, falseResult?)` | 条件为真或真值时返回 `trueResult`，否则返回 `falseResult` | 省略 `falseResult` 时默认 `null`；`if(isModified, "Modified", "Unmodified")` |
| `image(path)` | 返回可在视图中渲染的图片对象 | 入参可以是路径、文件或 URL，如 `image("https://obsidian.md/images/obsidian-logo-gradient.svg")` |
| `icon(name)` | 返回在视图中渲染为图标的结果 | 名称必须是受支持的 Lucide 图标名，如 `icon("arrow-right")` |
| `link(path, display?)` | 把字符串解析成链接对象；`path` 是 URL 时返回 URL 对象 | 第二个参数设置链接的显示文本 |
| `list(element)` | 元素已是列表则原样返回，否则包成单元素列表 | 用于「有的笔记是单值、有的是列表」的属性；`list("value")` 得 `["value"]` |
| `max(value1, value2, ...)` | 返回所有数中最大的 | |
| `min(value1, value2, ...)` | 返回所有数中最小的 | |
| `now()` | 返回当前时刻的日期对象 | |
| `number(input)` | 尽力把值转成数字 | 日期对象返回 Unix 纪元起的毫秒数；布尔返回 `1` 或 `0`；字符串不是合法数字则报错；`number("3.4")` 得 `3.4` |
| `today()` | 返回当前日期，时间部分为零点 | |
| `random()` | 返回 0 到 1 之间的随机数 | 每次加载视图都会刷新，切换视图数字会变 |

### 4.2 任意类型

| 函数 | 作用 | 示例 |
| --- | --- | --- |
| `any.isTruthy()` | 把值强制转成布尔 | `(1).isTruthy()` 得 `true` |
| `any.isType(type)` | 值是否为给定类型 | `"example".isType("string")` 与 `true.isType("boolean")` 均为 `true` |
| `any.toString()` | 任意值的字符串表示 | `(123).toString()` 得 `"123"` |

### 4.3 日期

日期对象有七个字段：`year`、`month`（1 到 12）、`day`、`hour`（0 到 23）、`minute`（0 到 59）、`second`（0 到 59）、`millisecond`（0 到 999）。

| 函数 | 返回 | 作用 | 示例 |
| --- | --- | --- | --- |
| `date.date()` | date | 去掉时间部分 | `now().date().format("YYYY-MM-DD HH:mm:ss")` 得到形如 `"2025-12-31 00:00:00"` 的字符串 |
| `date.format(format)` | string | 按格式串格式化日期，格式串沿用 Moment.js 的写法 | `date.format("YYYY-MM-DD")` 得 `"2025-05-27"` |
| `date.time()` | string | 取时间部分 | `now().time()` 得到形如 `"23:59:59"` 的字符串 |
| `date.relative()` | string | 与当前日期时间的可读比较 | `file.mtime.relative()` 得到形如 `3 days ago` 的值 |
| `date.isEmpty()` | boolean | 恒返回 `false` | |

### 4.4 字符串

字符串有一个字段：`length`，即字符数。

| 函数 | 返回 | 作用 | 示例 |
| --- | --- | --- | --- |
| `string.contains(value)` | boolean | 是否包含子串 | `"hello".contains("ell")` 得 `true` |
| `string.containsAll(...values)` | boolean | 是否包含全部子串 | `"hello".containsAll("h", "e")` 得 `true` |
| `string.containsAny(...values)` | boolean | 是否至少包含其中一个子串 | `"hello".containsAny("x", "y", "e")` 得 `true` |
| `string.endsWith(query)` | boolean | 是否以该字符串结尾 | `"hello".endsWith("lo")` 得 `true` |
| `string.isEmpty()` | boolean | 字符串是否为空或不存在 | `"".isEmpty()` 得 `true`；`"Hello world".isEmpty()` 得 `false` |
| `string.lower()` | string | 转小写 | |
| `string.replace(pattern, replacement)` | string | 替换 | `pattern` 为字符串时替换全部匹配；为正则时由 `g` 标志决定只换第一个还是全换；正则时可用 `$1`、`$2` 引用捕获组。`"a:b:c:d".replace(/:/, "-")` 得 `"a-b:c:d"`，`"a:b:c:d".replace(/:/g, "-")` 得 `"a-b-c-d"`，`"John Smith".replace(/(\w+) (\w+)/, "$2, $1")` 得 `"Smith, John"` |
| `string.repeat(count)` | string | 重复若干次 | `"123".repeat(2)` 得 `"123123"` |
| `string.reverse()` | string | 反转字符串 | `"hello".reverse()` 得 `"olleh"` |
| `string.slice(start, end?)` | string | 取子串，起点含、终点不含 | `"hello".slice(1, 4)` 得 `"ell"`；省略 `end` 则取到末尾 |
| `string.split(separator, n?)` | list | 按分隔符拆分；给了 `n` 则只留前 `n` 个 | `"a,b,c,d".split(",", 3)` 得 `["a", "b", "c"]` |
| `string.startsWith(query)` | boolean | 是否以该字符串开头 | `"hello".startsWith("he")` 得 `true` |
| `string.title()` | string | 转成标题大小写，每个词首字母大写 | `"hello world".title()` 得 `"Hello World"` |
| `string.trim()` | string | 去掉两端的空白 | `"  hi  ".trim()` 得 `"hi"` |

### 4.5 数字

| 函数 | 返回 | 作用 | 示例 |
| --- | --- | --- | --- |
| `number.abs()` | number | 绝对值 | `(-5).abs()` 得 `5` |
| `number.ceil()` | number | 向上取整 | `(2.1).ceil()` 得 `3` |
| `number.floor()` | number | 向下取整 | `(2.9).floor()` 得 `2` |
| `number.isEmpty()` | boolean | 数字是否不存在 | `(5).isEmpty()` 得 `false` |
| `number.round(digits?)` | number | 四舍五入到整数；给了 `digits` 则保留相应小数位 | `(2.5).round()` 得 `3`，`(2.3333).round(2)` 得 `2.33` |
| `number.toFixed(precision)` | string | 定点表示法，返回字符串 | `(3.14159).toFixed(2)` 得 `"3.14"` |

`round` 返回数字，`toFixed` 返回字符串。要参与排序和数值汇总的列，用 `round`。

### 4.6 列表

列表有一个字段：`length`，即元素个数。`filter`、`map`、`reduce` 里，`value` 是当前元素，`index` 是它的下标。

| 函数 | 返回 | 作用 | 示例 |
| --- | --- | --- | --- |
| `list.contains(value)` | boolean | 是否包含该元素 | `[1,2,3].contains(2)` 得 `true` |
| `list.containsAll(...values)` | boolean | 是否包含全部元素 | `[1,2,3].containsAll(2,3)` 得 `true` |
| `list.containsAny(...values)` | boolean | 是否至少包含其中一个 | `[1,2,3].containsAny(3,4)` 得 `true` |
| `list.filter(expression)` | list | 只保留表达式为真的元素 | `[1,2,3,4].filter(value > 2)` 得 `[3,4]` |
| `list.flat()` | list | 把嵌套列表拍平 | `[1,[2,3]].flat()` 得 `[1,2,3]` |
| `list.isEmpty()` | boolean | 列表是否为空 | `[1,2,3].isEmpty()` 得 `false` |
| `list.join(separator)` | string | 用分隔符拼成一个字符串 | `[1,2,3].join(",")` 得 `"1,2,3"` |
| `list.map(expression)` | list | 对每个元素求值 | `[1,2,3,4].map(value + 1)` 得 `[2,3,4,5]` |
| `list.reduce(expression, acc)` | Any | 归约成单个值，表达式要返回 `acc` 的下一个值 | 求和：`[1,2,3].reduce(acc + value, 0)` 得 `6` |
| `list.reverse()` | list | 反转 | `[1,2,3].reverse()` 得 `[3,2,1]` |
| `list.slice(start, end?)` | list | 取一部分，起点含、终点不含 | `[1,2,3,4].slice(1,3)` 得 `[2,3]` |
| `list.sort()` | list | 从小到大排序 | `[3, 1, 2].sort()` 得 `[1, 2, 3]`；`["c", "a", "b"].sort()` 得 `["a", "b", "c"]` |
| `list.unique()` | list | 去重 | `[1,2,2,3].unique()` 得 `[1,2,3]` |

`reduce` 的第二个例子来自官方：`values.filter(value.isType("number")).reduce(if(acc == null \|\| value > acc, value, acc), null)` 返回其中最大的数字，没有数字则返回 `null`。

### 4.7 链接、URL、文件、对象、正则

| 类型 | 函数或字段 | 说明 |
| --- | --- | --- |
| 链接 | `link.asFile()` | 链接指向有效的本地文件时，返回文件对象，如 `link("[[filename]]").asFile()` |
| 链接 | `link.linksTo(file)` | 链接所指的文件是否有指向 `file` 的链接 |
| URL | 字符串函数 | URL 可以使用字符串类型的全部函数，但不能用链接类型的函数 |
| 文件 | `file.asLink(display?)` | 转成可点击的链接，显示文本可选 |
| 文件 | `file.hasLink(otherFile)` | 本文件是否链接到另一个文件，参数可以是文件对象或字符串路径 |
| 文件 | `file.hasProperty(name)` | 文件是否有给定属性 |
| 文件 | `file.hasTag(...values)` | 是否带有列出的任一标签；嵌套标签也算，如 `file.hasTag("tag1")` 对 `#tag1/a` 同样为真 |
| 文件 | `file.inFolder(folder)` | 是否在该文件夹或其子文件夹内，如 `file.inFolder("notes")` |
| 对象 | `object.isEmpty()` | 是否没有自有属性，如 `file.properties.isEmpty()` |
| 对象 | `object.keys()` | 所有键组成的列表 |
| 对象 | `object.values()` | 所有值组成的列表 |
| 正则 | `regexp.matches(value)` | 正则是否匹配该字符串，如 `/abc/.matches("abcde")` 得 `true` |

### 4.8 一个可直接用的 demo

把前面的语法拼成一个项目管理视图。`status`、`owner`、`done`、`total` 是笔记 frontmatter 里的属性。

```yaml
filters:
  and:
    - file.inFolder("Projects")
    - file.ext == "md"
    - 'status != "archived"'
formulas:
  progress: 'if(total == 0, 0, (done / total).round(3))'
  owner_label: 'owner.title()'
  is_stale: 'file.mtime < now() - "30d"'
  tag_line: 'list(file.tags).join(", ")'
properties:
  formula.progress:
    displayName: 进度
  formula.is_stale:
    displayName: 是否停滞
views:
  - type: table
    name: 进行中
    filters:
      and:
        - 'status == "doing"'
    order:
      - file.name
      - owner
      - formula.progress
      - formula.is_stale
      - formula.tag_line
    groupBy:
      property: note.owner
      direction: ASC
    summaries:
      formula.progress: Average
```

逐行对应一下：顶层只留 Projects 文件夹里的 Markdown 文件，并排掉已归档的；视图再收窄到「进行中」，和顶层是 `AND` 关系；按负责人分组；`progress` 避开了 `toFixed`，所以能求平均；`is_stale` 用的是官方给出的「当前时刻减时长」写法，只是把 `"1 week"` 换成了 `"30d"`。

## 五、视图：同一份数据的多种摆法

### 5.1 工具栏

| 菜单 | 能做什么 |
| --- | --- |
| 视图菜单 | 新建、编辑、切换视图 |
| Results（结果） | 限制数量、复制、导出 |
| Sort（排序） | 按属性排序 |
| Group（分组） | 分组，并管理分组的顺序与显隐 |
| Filter（筛选） | 添加筛选 |
| Properties（属性） | 选择要显示的属性，创建公式 |
| Search（搜索） | 按已显示的属性搜索条目 |
| New（新建） | 在当前视图里新建文件 |

手机上，Results、Sort、Group、Properties 收进了 Display 菜单。

### 5.2 五种布局

| 布局 | 说明 | App 版本（官方表） |
| --- | --- | --- |
| Table | 文件显示为表格的行，列由笔记的属性填充 | 1.9 |
| Cards | 文件显示为卡片网格，适合带图的画廊式视图 | 1.9 |
| List | 带项目符号或编号的列表 | 1.10 |
| Kanban | 按分组属性把文件分到各列的看板 | 1.14 |
| Map | 在交互地图上用图钉显示文件，需要 Maps 插件 | 1.10 |

社区插件可以补充更多布局。

### 5.3 添加、切换、配置

- 添加视图：点左上角的视图名选 Add view；或在命令面板里选 `Bases: Add view`。
- 默认加载列表里的第一个视图。拖动视图图标可以调整顺序。
- 配置某个视图：点视图名，点该视图右侧的右箭头。右键工具栏里的视图名可以直接进设置。

### 5.4 筛选的界面写法

没有任何筛选的 base 显示 vault 里的全部文件。筛选菜单分两段：All views 对应顶层 `filters`，This view 对应视图自己的 `filters`。

一条筛选由三部分组成：

| 组件 | 含义 |
| --- | --- |
| Property | 选一个属性，可以是笔记属性，也可以是文件属性 |
| Operator | 怎么比。可选的运算符随属性类型变化，如文本、日期、数字各不相同 |
| Value | 和什么比。值里可以写数学运算和函数 |

三种连接词，对应到 YAML 里就是三个键：

| 界面上的说法 | YAML 键 | 含义 |
| --- | --- | --- |
| All the following are true | `and` | 组内条件全部满足才显示 |
| Any of the following are true | `or` | 组内任一条件满足就显示 |
| None of the following are true | `not` | 组内任一条件满足就不显示 |

筛选组可以互相组合，表达更复杂的逻辑。点代码按钮进入高级筛选编辑器，看到的是筛选的原始语法；界面上点不出来的复杂函数，在这里写。

### 5.5 排序与分组

- **排序可以有多个**，按属性升序或降序，公式也能当排序依据；多个排序之间用抓握柄拖动来调整优先级。可用的顺序随属性类型变化：文本按字母或倒序，数字从小到大或从大到小，日期从旧到新或从新到旧。删除某个排序：点它旁边的垃圾桶按钮。
- **分组只能按一个属性。** 在 Group 菜单的 Group by 里选属性；手机上是 Display 下的 Group。停止分组：点分组属性旁边的垃圾桶。
- **手动管理分组。** 在排序顺序菜单里选 Manual：勾选或取消勾选来显示、隐藏分组，Show all 和 Hide all 一次改全部；拖动调整位置；Add group 可以新建一个空分组，它不会创建笔记，也不会改动已有笔记。
- **折叠分组。** 在 Table、Cards、List 三种布局里，点分组标题可以折叠或展开。折叠只是暂时隐藏条目，不改它们的属性。

想恢复自动顺序并显示全部分组，把 Manual 换回任意一种自动排序即可。

### 5.6 结果：限制、复制、导出

| 操作 | 说明 |
| --- | --- |
| 限制数量 | 结果按钮显示当前结果数，点它可以限制结果数量，并进入更多操作 |
| 复制到剪贴板 | 把当前视图复制走，可粘贴进 Markdown 文件，也可粘贴进表格软件 |
| 导出 CSV | 把当前视图保存为 CSV 文件 |

### 5.7 嵌入

| 目的 | 写法 | 说明 |
| --- | --- | --- |
| 把 base 嵌进任意其他文件 | `![[File.base]]` | 使用列表里的第一个视图 |
| 指定用哪个视图 | `![[File.base#View]]` | |
| 在代码块里直接写语法 | 语言标记以官方为准 | 官方只说明语法可以嵌在代码块里 |

要改 `![[File.base]]` 默认显示的视图，在视图菜单里拖动视图顺序即可。

## 六、属性：Bases 的数据从哪来

Bases 查的是属性。属性的格式写错了，查询就落空。

### 6.1 添加属性

四种方式：命令面板里的 `Add file property`；快捷键 `Cmd/Ctrl+;`；笔记的 More options 菜单，即三个点图标或右键标签页，里面选 `Add file property`；在文件最开头输入 `---`。

Obsidian 自带三个默认属性：`tags`、`cssclasses`、`aliases`。

### 6.2 七种类型

属性除了名字和值，还有类型。类型决定它能存什么、Obsidian 怎么处理它。改类型：点属性名旁边的类型图标；也可以在 Properties view 核心插件里统一管理。

**类型按名字全库统一**：一个属性名一旦被指定了类型，全库同名的属性都用这个类型。所以 Agent 回写属性值时，格式必须和既定类型对得上。

| 类型 | 写法 | 要点 |
| --- | --- | --- |
| Text | `title: A New Hope` | 单行文本；不渲染 Markdown；文本里的 `#` 不会生成标签；可以放 URL 和内部链接，内部链接必须加引号 |
| List | 每个值一行，以 `- ` 开头 | 值可以是文本、数字、内部链接；内部链接同样要加引号 |
| Number | `year: 1977`、`pie: 3.14` | 必须是字面量数字，不能是带运算符的表达式；整数、小数皆可 |
| Checkbox | `favorite: true` 或 `reply: false` | 实时预览里显示为复选框；不写值是不确定态，通常按 `false` 处理 |
| Date | `date: 2020-08-21` | 开启 Daily notes 插件后，日期属性会同时成为指向当天日记的内部链接 |
| Date & time | `time: 2020-08-21T10:30:00` | |
| Tags | 写成列表 | 只给 `tags` 属性用，不能指派给别的属性 |

下面这段把官方各类型的示例合成了一份，可直接粘贴：

```yaml
---
title: A New Hope
link: "[[Episode IV]]"
url: https://www.example.com
cast:
  - Mark Hamill
  - Harrison Ford
year: 1977
pie: 3.14
favorite: true
date: 2020-08-21
time: 2020-08-21T10:30:00
tags:
  - journal
  - personal
---
```

属性以 YAML 格式存在文件顶部，名字和值之间是冒号加空格。每个名字在单篇笔记内必须唯一，比如不能有两个 `tags`。

### 6.3 JSON 属性

也可以用 JSON 写 frontmatter：

```yaml
---
{
  "tags": ["journal"],
  "publish": false
}
---
```

Obsidian 会把这段 JSON 读取、解释，然后以 YAML 保存回去。对 Agent 的含义是：写进去的是 JSON，读回来的是 YAML，别指望原样保留。

### 6.4 默认属性、Publish 属性与废弃属性

| 默认属性 | 类型 | 用途 |
| --- | --- | --- |
| `tags` | List | 标签 |
| `aliases` | List | 别名 |
| `cssclasses` | List | 用 CSS snippets 给单篇笔记改样式 |

| Publish 属性 | 用途 |
| --- | --- |
| `publish` | 控制是否自动选入发布内容 |
| `permalink` | 固定链接 |
| `description` | 描述 |
| `image`、`cover` | 图片 |

| 废弃属性 | 替换为 |
| --- | --- |
| `tag` | `tags` |
| `alias` | `aliases` |
| `cssclass` | `cssclasses` |

这三个旧属性在 1.4 被废弃，1.9 起不再作为默认属性被支持。旧库要批量转换，官方推荐用 Format converter。

### 6.5 官方明说不支持的三件事

| 不支持 | 官方建议 |
| --- | --- |
| 嵌套属性 | 用源码模式查看 |
| 批量编辑属性 | 在 Properties view 之外，用 VSCode、脚本、社区插件等批量工具 |
| 属性里写 Markdown | 这是有意为之的限制：属性只放小而原子、人和机器都能读的信息 |

第三条对 Agent 很重要。想让 Agent 稳定读到结构化信息，就放属性；长文本放正文。

### 6.6 与模板联动

可以把属性加进模板。把模板插入当前笔记时，模板里的属性会全部加到这篇笔记上；笔记里已有的属性会和模板里的合并。这是「属性自动化」的起点：新建笔记自带一组属性，base 视图立刻就能查到它。

### 6.7 管理与显示

| 事项 | 做法 |
| --- | --- |
| 搜索属性 | 属性有自己的搜索语法，可以和其他搜索词、运算符混用 |
| 重命名属性 | 在 All properties view 里右键该属性 |
| 显示模式 | Settings → Editor → Properties in document，三档：Visible 是默认，显示在笔记顶部；Hidden 隐藏，可在侧边栏的 Properties view 里看；Source 以纯文本 YAML 显示 |
| 改外观 | 用 CSS snippets 针对特定笔记调整 |

### 6.8 快捷键

| 场景 | 操作 | 快捷键 |
| --- | --- | --- |
| 添加 | 新增属性 | `Cmd + ;` |
| 属性聚焦时 | 跳到下一个属性 | `Down` 或 `Tab` |
| 属性聚焦时 | 跳到上一个属性 | `Up` 或 `Shift+Tab` |
| 属性聚焦时 | 跳到正文编辑器 | `Alt+Down` |
| 选择 | 向上扩展选择 | `Shift+Up` |
| 选择 | 向下扩展选择 | `Shift+Down` |
| 选择 | 全选 | `Cmd+A` |
| 编辑 | 编辑属性名 | `Left` |
| 编辑 | 编辑属性值 | `Right` |
| 编辑 | 回到属性本身 | `Escape` |
| 编辑 | 删除属性 | `Cmd+Backspace`；若选中了若干属性，删的是选中项 |
| 编辑 | 撤销与重做 | `Cmd+Z`、`Cmd+Shift+Z` |
| Vim 模式 | 上移、下移 | `k`、`j` |
| Vim 模式 | 聚焦键、聚焦值 | `h`、`l` |
| Vim 模式 | 聚焦值，光标在末尾、在开头 | `A`、`i` |
| Vim 模式 | 新建属性 | `o` |

## 七、Canvas：把关系摆到二维平面上

Canvas 是一个核心插件，用于可视化笔记。它给你一块无限大的二维空间，摆放笔记、附件、网页，再用线把它们连起来。画布保存为 `.canvas` 文件，用的是开放的 JSON Canvas 格式。

### 7.1 新建

| 入口 | 操作 |
| --- | --- |
| 命令面板 | 选 `Canvas: Create new canvas`，画布建在当前文件所在的文件夹 |
| 文件管理器 | 右键文件夹，选 `New canvas` |

### 7.2 六种卡片来源

可以把 Markdown、图片、音频、PDF，甚至 Obsidian 不认识的文件类型拖进画布。

| 来源 | 怎么加 | 要点 |
| --- | --- | --- |
| 文本卡片 | 选或拖画布底部的空白文件图标；双击画布也行 | 不引用文件；可以像笔记一样写 Markdown、链接、代码块 |
| 笔记 | 底部的文档图标；右键画布选 `Add note from vault`；从文件管理器拖 | 右键卡片选 `Narrow to heading...` 或 `Narrow to block...`，只显示笔记的一部分 |
| 媒体 | 底部的图片文件图标；右键画布选 `Add media from vault`；从文件管理器拖 | |
| 网页 | 右键画布选 `Add web page`，输入 URL；或把浏览器里选中的 URL 拖进来 | 按住 `Ctrl`，macOS 上是 `Cmd`，再点卡片标签，可在浏览器里打开 |
| base | 把 base 文件从文件管理器拖进画布 | 卡片显示 base 的默认视图 |
| 文件夹 | 把文件夹拖进画布 | 该文件夹下所有文件都会加进来 |

几条补充：

- **文本卡片可以转成文件**：右键选 `Convert to file...`，输入笔记名后保存。只有文本的卡片不会出现在反向链接里，想被链到就得转成文件。
- **base 卡片换视图**：右键卡片选 `Pin view...`，选目标视图。想回默认视图，再次选 `Pin view...`，然后选 `Show default view`。
- **网页卡片的右键菜单**：`Copy URL`、`Change URL...`、`Reload page`。

### 7.3 编辑、删除、交换

| 操作 | 做法 |
| --- | --- |
| 编辑 | 双击文本卡片或笔记卡片进入编辑；点卡片外面或按 `Escape` 退出。也可以右键选 `Edit`，或选中后在选择控件里点 `Edit` |
| 删除 | 选中后右键选 `Remove`；或按 `Backspace`，macOS 上是 `Delete` |
| 交换 | 右键卡片选 `Swap file`，换成同类型的另一张卡片 |

### 7.4 选择与排列

| 操作 | 做法 |
| --- | --- |
| 选择 | 点选，或拖出一个框选多张。按住 `Shift` 点选，可以在已有选择里加、减卡片 |
| 全选 | `Ctrl+a`，macOS 上是 `Cmd+a` |
| 滚动卡片内容 | 先选中这张卡片 |
| 移动 | 拖动。按住 `Alt`，macOS 上是 `Option`，再拖是复制。按住 `Shift` 拖只沿一个方向移动。移动时按 `Space` 关闭吸附 |
| 调整大小 | 拖任意一条边。按住 `Shift` 保持宽高比，按住 `Space` 关闭吸附 |

选中一张卡片，它就会被移到最前面。

对齐与排列：选中两张以上的卡片，在选择控件里点 `Align`。

| 类别 | 选项 | 效果 |
| --- | --- | --- |
| 对齐 | `Align left`、`Align center`、`Align right` | 在一条竖线上对齐 |
| 对齐 | `Align top`、`Align middle`、`Align bottom` | 在一条横线上对齐 |
| 排列 | `Arrange in a row`、`Arrange in a column`、`Arrange in a grid` | 排成一行、一列或网格 |
| 分布 | `Distribute horizontal spacing`、`Distribute vertical spacing` | 间距均分 |
| 统一尺寸 | `Justify horizontally`、`Justify vertically` | 每张卡片拉伸到与选择区域等宽或等高 |

### 7.5 连接

用线把卡片连起来，可以加颜色和标签来说明它们的关系。

| 操作 | 做法 |
| --- | --- |
| 连接两张卡片 | 把光标移到卡片边缘，出现实心圆点后，把它拖到另一张卡片的边缘 |
| 断开连接 | 把光标移到线上，出现两个小圆点后，把其中一个拖走，不要连到别的卡片上；也可以右键线选 `Remove`，或选中线后按 `Backspace` |
| 改接另一张卡片 | 把线端的小圆点拖到另一张卡片上 |
| 顺着连接跳转 | 右键靠近一端的线，选 `Follow connection`，画布移到另一端的卡片 |
| 加标签 | 双击线，输入标签，按 `Escape` 或点画布空白处。也可以选中线后在选择控件里点 `Edit label`；右键线同样有 `Edit label` |
| 去掉标签 | 选中线，在选择控件里点 `Remove label` |
| 改方向 | 选中线，在选择控件里点 `Line direction`，选 `Nondirectional`、`Unidirectional` 或 `Bidirectional` |
| 改颜色 | 选中卡片或连线，在选择控件里点 `Set color` |

默认的连接在末端有一个箭头，指向第二张卡片。

### 7.6 分组

- **建空分组**：右键画布选 `Create group`。
- **给已有卡片建分组**：选中这些卡片，右键其中一张，选 `Create group`。
- **重命名**：双击分组名，改完按 `Enter`。
- **加背景图**：选中分组，在选择控件里点 `Set background`，从仓库里选图。

背景的后续操作都在 `Edit background` 里：

| 选项 | 效果 |
| --- | --- |
| `Replace background` | 换一张图 |
| `Remove background` | 去掉图 |
| `Cover` | 让图填满分组 |
| `Keep aspect ratio` | 保持图的比例 |
| `Repeat` | 把图平铺满分组 |

### 7.7 导航

| 操作 | 做法 |
| --- | --- |
| 平移 | 按住 `Space` 拖动；或按住鼠标中键拖动；滚轮竖向平移，按住 `Shift` 滚动则横向平移 |
| 缩放 | 按住 `Space` 或 `Ctrl`，macOS 上是 `Cmd`，再滚动滚轮；或用右上角的 `Zoom in`、`Zoom out` |
| 缩放到全部可见 | `Zoom to fit`，快捷键 `Shift+1` |
| 缩放到选区 | `Zoom to selection`，快捷键 `Shift+2` |
| 恢复默认缩放 | 右上角的 `Reset zoom` |
| 跳到某个分组 | 命令面板里选 `Canvas: Jump to group`，在列表里选分组 |

### 7.8 设置、导出、撤销

Canvas settings 有三项：`Snap to grid` 让卡片在移动和缩放时吸附背景网格；`Snap to objects` 吸附附近的卡片；`Read-only` 禁止修改画布。

导出图片只在桌面端提供，把画布导成 PNG：

| 选项 | 含义 |
| --- | --- |
| `Viewport` | 导出范围：`Full canvas` 是整张画布，`Viewport only` 是当前可见部分 |
| `Zoom` | 图像质量，倍率越高图越大越清晰；对话框会显示估计的图片大小 |
| `Show logo` | 在左下角加 Obsidian 标志，默认开启 |
| `Privacy mode` | 隐藏画布上的所有文字，默认关闭 |

文件名默认是画布名加 `.png`。空画布不能导出。

撤销：`Ctrl+Z`，macOS 上是 `Command+Z`。重做：`Ctrl+Y` 或 `Ctrl+Shift+Z`，macOS 上是 `Command+Y` 或 `Command+Shift+Z`。画布右侧的控制条上也有 `Undo` 和 `Redo`。

桌面端画布下方有 `Canvas help`，列出平移、缩放、选择、移动卡片的快捷键。

### 7.9 嵌入与移动端

把画布嵌进笔记，用标准的嵌入语法即可。手机和平板上打开画布时，Obsidian 会给三条提示：拖动平移、双指缩放、长按来添加、移动或选择。

| 手机上的操作 | 做法 |
| --- | --- |
| 打开菜单 | 长按画布空白处。菜单有 `Add card`、`Add note from vault`、`Add media from vault`、`Add web page`、`Create group`，以及和设置里相同的三项开关 |
| 加卡片 | 从菜单加；或点画布底部的图标：空白文件图标是文本卡片，文档图标是仓库里的笔记，图片图标是媒体 |
| 操作选中卡片 | 点卡片选中，上方的工具条有 `Remove`、`Set color`、`Zoom to selection`、`Edit` |
| 移动卡片 | 点选，长按选中的卡片后拖动 |
| 调整大小 | 点选后拖动卡片的边 |

## 八、`.canvas` 文件与 JSON Canvas 规范

`.canvas` 是开放格式，规范版本 1.0 发布于 2024-03-11。Agent 不需要界面就能读写它。

### 8.1 顶层与节点

顶层只有两个数组，都是可选的：`nodes` 是节点数组，`edges` 是边数组。节点可以是文本、文件、链接或分组。

节点在数组里按 z 轴顺序升序排列：第一个节点显示在最下面，最后一个显示在最上面。

所有节点共有的属性：

| 属性 | 必填 | 类型 | 含义 |
| --- | --- | --- | --- |
| `id` | 是 | string | 节点的唯一标识 |
| `type` | 是 | string | 节点类型：`text`、`file`、`link`、`group` |
| `x`、`y` | 是 | integer | 位置，单位像素 |
| `width`、`height` | 是 | integer | 宽高，单位像素 |
| `color` | 否 | `canvasColor` | 颜色，见 8.3 |

四种类型各自的专有属性：

| 类型 | 专有属性 | 含义 |
| --- | --- | --- |
| `text` | `text`，必填 | 纯文本，可以带 Markdown 语法 |
| `file` | `file`，必填 | 文件在系统中的路径 |
| `file` | `subpath`，可选 | 指向某个标题或某个块，总是以 `#` 开头 |
| `link` | `url`，必填 | 网页地址 |
| `group` | `label`，可选 | 分组的文字标签 |
| `group` | `background`，可选 | 背景图的路径 |
| `group` | `backgroundStyle`，可选 | 背景的渲染方式：`cover` 填满整个节点；`ratio` 保持宽高比；`repeat` 在横向和纵向平铺成图案 |

### 8.2 边

边把一个节点连到另一个节点。

| 属性 | 必填 | 类型 | 含义 |
| --- | --- | --- | --- |
| `id` | 是 | string | 边的唯一标识 |
| `fromNode` | 是 | string | 起点节点的 `id` |
| `fromSide` | 否 | string | 起点所在的边：`top`、`right`、`bottom`、`left` |
| `fromEnd` | 否 | string | 起点端点的形状：`none` 或 `arrow`；不写时默认 `none` |
| `toNode` | 是 | string | 终点节点的 `id` |
| `toSide` | 否 | string | 终点所在的边：`top`、`right`、`bottom`、`left` |
| `toEnd` | 否 | string | 终点端点的形状：`none` 或 `arrow`；不写时默认 `arrow` |
| `color` | 否 | `canvasColor` | 线的颜色 |
| `label` | 否 | string | 边的文字标签 |

默认值解释了界面上的现象：`toEnd` 默认是 `arrow`、`fromEnd` 默认是 `none`，所以新建的连接在末端带一个指向第二张卡片的箭头。

### 8.3 颜色

`canvasColor` 是字符串，两种写法：十六进制，如 `"#FF0000"`；或六个预设之一。

| 预设 | 颜色 |
| --- | --- |
| `"1"` | 红 |
| `"2"` | 橙 |
| `"3"` | 黄 |
| `"4"` | 绿 |
| `"5"` | 青 |
| `"6"` | 紫 |

规范有意不定义预设色的具体色值，留给各应用按自己的品牌色和配色方案去定。所以同一个 `"4"` 在不同应用里看起来可能不一样。

### 8.4 一份可直接保存的 `.canvas`

把下面内容存成 `demo.canvas`，用 Obsidian 打开即可：

```json
{
  "nodes": [
    { "id": "g1", "type": "group", "x": 0, "y": 0, "width": 660, "height": 300, "label": "需求梳理" },
    { "id": "t1", "type": "text", "x": 40, "y": 80, "width": 250, "height": 160, "text": "## 问题\n用户找不到上周的会议纪要" },
    { "id": "f1", "type": "file", "x": 370, "y": 80, "width": 250, "height": 160, "file": "会议/2026-11-20 周会.md", "color": "4" },
    { "id": "l1", "type": "link", "x": 40, "y": 380, "width": 400, "height": 200, "url": "https://help.obsidian.md/canvas" }
  ],
  "edges": [
    { "id": "e1", "fromNode": "t1", "fromSide": "right", "toNode": "f1", "toSide": "left", "label": "对应纪要" },
    { "id": "e2", "fromNode": "f1", "fromSide": "bottom", "toNode": "l1", "toSide": "top", "fromEnd": "arrow", "color": "6" }
  ]
}
```

分组 `g1` 放在数组第一位，所以它在最下层，另外两个节点显示在它上面。`e1` 没写 `toEnd`，所以带箭头；`e2` 两端都是箭头，是双向的。

### 8.5 界面操作与 JSON 字段的对应

| 界面上的操作 | 落到文件里 |
| --- | --- |
| 给卡片或连线 `Set color` | 节点或边的 `color` |
| 给连接 `Edit label` | 边的 `label` |
| 双击改分组名 | 分组节点的 `label` |
| `Set background` 及其 `Cover`、`Keep aspect ratio`、`Repeat` | `background` 与 `backgroundStyle` 的 `cover`、`ratio`、`repeat` |
| `Narrow to heading...` 或 `Narrow to block...` | 文件节点的 `subpath`，以 `#` 开头 |
| `Line direction` 选 `Nondirectional`、`Unidirectional`、`Bidirectional` | `fromEnd` 与 `toEnd` 取 `none` 或 `arrow` 的组合 |

对应关系是由两边的事实推出来的：一边是界面文档，一边是规范。Obsidian 具体如何落盘，以实际文件为准。

## 九、用 Agent 读写 Bases 与 Canvas

### 9.1 读写 base 的四条命令

Obsidian CLI 提供四条 base 相关命令。CLI 的安装、目标 vault 与文件的写法见 [Obsidian CLI 与 URI](./07-Obsidian-CLI与URI.md)。

| 命令 | 作用 | 参数 | flag |
| --- | --- | --- | --- |
| `bases` | 列出 vault 里所有 `.base` 文件 | 无 | 无 |
| `base:views` | 列出当前 base 文件的视图 | 无 | 无 |
| `base:create` | 在 base 里新建一个条目 | `file`、`path`、`view`、`name`、`content` | `open`、`newtab` |
| `base:query` | 查询 base 并返回结果 | `file`、`path`、`view`；`format` 取 `json`、`csv`、`tsv`、`md`、`paths`，默认 `json` | 无 |

`base:create` 不指定文件时，作用于当前激活的 base 视图。

一个完整的回合：先看有哪些 base，再看它有哪些视图，然后查询，最后新建。

```shell
# 有哪些 base
obsidian bases

# 某个 base 有哪些视图
obsidian base:views file=Projects

# 只取符合条件的文件路径
obsidian base:query file=Projects view=进行中 format=paths

# 要喂给表格软件的数据
obsidian base:query path="Projects/Projects.base" view=进行中 format=csv

# 在视图里新建一个条目
obsidian base:create file=Projects view=进行中 name="接入 CLI" content="status: todo\n"
```

最后一条里的 `\n` 是 CLI 的换行写法。新建的笔记带上属性后，是否符合视图的筛选条件，由视图自己判断。

### 9.2 改属性就是改视图

base 不存数据，数据在笔记的属性里。所以让 Agent 改一条「记录」，实际是改属性。

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `properties` | 列出 vault 里的属性；用 `active` 或 `file`、`path` 可以只看某个文件 | `file`、`path`、`name`、`sort=count`、`format` 取 `yaml`、`json`、`tsv`，默认 `yaml`；flag：`total`、`counts`、`active` |
| `property:set` | 给文件设置属性 | `name` 和 `value` 必填；`type` 取 `text`、`list`、`number`、`checkbox`、`date`、`datetime`；`file`、`path` |
| `property:read` | 读取某个属性值 | `name` 必填；`file`、`path` |
| `property:remove` | 删除某个属性 | `name` 必填；`file`、`path` |
| `aliases` | 列出别名 | `file`、`path`；flag：`total`、`verbose`、`active` |

三条属性命令在不指定文件时，都作用于当前激活的文件。

```shell
# 把一篇笔记标记为进行中
obsidian property:set path="Projects/接入 CLI.md" name=status value=doing type=text

# 读回来
obsidian property:read path="Projects/接入 CLI.md" name=status

# 全库的属性名按出现次数排序
obsidian properties counts sort=count
```

### 9.3 模板联动

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `create` | 创建或覆盖文件 | `name`、`path`、`content`、`template`；flag：`overwrite`、`open`、`newtab` |
| `templates` | 列出模板 | flag：`total` |
| `template:read` | 读取模板内容 | `name` 必填；`title`；flag：`resolve` 会解析 `{{date}}`、`{{time}}`、`{{title}}` 变量 |
| `template:insert` | 把模板插入当前文件 | `name` 必填 |

```shell
# 用模板建一篇带属性的笔记
obsidian create path="Projects/新任务.md" template=任务模板
```

### 9.4 Agent 读写 Canvas

没有针对画布的专用命令。但 `.canvas` 是开放 JSON，Agent 可以把它当普通文件读写。写的时候守住规范里的硬约束：

- 节点必填 `id`、`type`、`x`、`y`、`width`、`height`；边必填 `id`、`fromNode`、`toNode`。
- `id` 在同一文件内唯一，是字符串；坐标和宽高是整数。
- 边引用的 `fromNode`、`toNode` 必须是存在的节点 `id`，否则这条边悬空。
- 节点在数组里的先后决定上下层次，分组应排在它包含的节点前面。
- 文件节点的 `subpath` 以 `#` 开头。

读的时候，`nodes` 给出实体，`edges` 给出有向关系，`group` 给出归类。三者合起来是一张现成的图，不需要从正文里抽。

### 9.5 给 Agent 的规则文本

下面这段可以直接放进你的项目说明，按需删改：

```text
查笔记先走 base，不要全库扫正文：
1. obsidian bases 列出可用的 .base 文件；
2. obsidian base:views file=<base> 看有哪些视图，挑最贴近任务的一个；
3. obsidian base:query file=<base> view=<视图> format=paths 只取路径；
4. 需要正文时，再用 obsidian read path=<路径> 逐篇读。

回写只改属性：obsidian property:set path=<路径> name=<属性> value=<值>。
每条命令都显式写出目标文件，不要依赖「当前激活的文件」。

读画布直接读 .canvas 文件：节点看 type 和 file/text/url/label，关系看 edges。
改画布保持 id 唯一，新增节点必须带 x、y、width、height。
```

## 十、把知识库喂给 Agent 的结构化姿势

让 Agent 用好知识库，靠的不是把更多内容塞进上下文，而是把结构露出来。

| 步骤 | 做法 | 用到的东西 |
| --- | --- | --- |
| 1 约定属性 | 给一类笔记定一组固定属性，例如 `status`、`owner`、`due`，类型全库统一 | 属性的七种类型 |
| 2 用模板落地 | 把属性写进模板，新建的笔记自带这些属性 | 模板；`create template=<模板>` |
| 3 视图即查询 | 把「Agent 该看哪些笔记」写成一个视图 | `.base` 里的 `filters` 与 `views` |
| 4 按需取数 | Agent 查视图拿路径，再按需读正文 | `base:query format=paths`；`read` |
| 5 回写状态 | Agent 改属性，视图随之更新 | `property:set` |
| 6 关系外化 | 把实体和关系画成画布，供 Agent 直接读 | `.canvas` 的 `nodes` 与 `edges` |

四条经验：

- **结构化信息放属性，长文本放正文。** 属性不支持嵌套，也不渲染 Markdown，它是给机器读的。
- **查询逻辑写在 base 里，不写在提示词里。** 提示词里只留「用哪个视图」。条件变了改 base，不动 Agent。
- **给 Agent 的输出按用途选格式。** 要路径选 `paths`，要算选 `csv` 或 `tsv`，要程序解析用默认的 `json`，其字段形状以官方为准。
- **要给人看的材料另走界面。** 视图可以复制到剪贴板或导出 CSV；画布可以导出 PNG，含敏感文字时开 `Privacy mode`。

## 十一、决策指引

### 什么时候用 Bases，什么时候别用

| 场景 | 判断 |
| --- | --- |
| 按属性筛选、排序、分组一批笔记 | 用 Bases |
| 数据只在一个文件夹里 | 用 `file.inFolder()` 收窄，Bases 没有数据源声明 |
| 需要清单之外的函数 | 别指望 Bases：函数只有内置的那些，公式函数的插件扩展尚未开放 |
| 属性里需要嵌套结构 | 属性本身不支持嵌套，考虑拆成多个属性 |
| 需要脚本级的自由查询 | 看社区插件，以插件文档为准 |

### 取数走哪条路

| 需要 | 做法 | 理由 |
| --- | --- | --- |
| 只要符合条件的文件路径 | `base:query format=paths` | 结果最小，后面再逐篇读 |
| 给表格软件或继续计算 | `format=csv` 或 `tsv`；界面里的 Export CSV | 通用格式 |
| 程序解析 | `format=json`，默认值 | 结构化 |
| 人读的摘要 | `format=md`；界面里的复制到剪贴板 | 直接粘贴 |
| 画布结构 | 直接读 `.canvas` | 开放 JSON，无需界面 |

### 画布里放什么

| 要表达 | 用 |
| --- | --- |
| 一个想法片段 | 文本卡片 |
| 一篇已有笔记的局部 | 文件卡片，配合 `Narrow to heading` 或 `Narrow to block` |
| 外部资料 | 网页卡片 |
| 一组符合条件的笔记 | base 卡片 |
| 阶段或主题 | 分组，可加背景图 |
| 因果、依赖、顺序 | 带方向的连接，可加标签和颜色 |

## 十二、踩坑

**1. 视图里少了笔记。** 症状：视图筛选写对了，结果却比预期少。原因：顶层 `filters` 与视图 `filters` 是 `AND` 拼接。解法：所有视图都要的条件放顶层，只这个视图要的放视图里；排查时先看顶层。

**2. 按某列排序，顺序是乱的。** 原因：`toFixed()` 返回字符串，`(3.14159).toFixed(2)` 的结果是 `"3.14"`。解法：参与排序和数值汇总的列用 `round(digits)`，它返回数字；只在纯展示的列上用 `toFixed`。

**3. 用了 `file.backlinks`，视图变慢，改了链接结果也不变。** 原因：官方标注它性能开销大，且 vault 变化时不自动刷新；`file.properties` 同样不自动刷新。解法：官方建议反过来查，用 `file.links`；不要拿这两个属性做实时判断。

**4. `hasTag` 把子标签也算进来了。** `file.hasTag("tag1")` 对 `#tag1/a` 同样为真。`file.inFolder()` 同理，子文件夹里的文件也算。这不是 bug，是设计；需要精确匹配时另想办法，以官方为准。

**5. 公式保存后报错。** 原因：公式是 YAML 字符串，里面的文本字面量又必须带引号，嵌套引号写错了。解法：外层单引号配内层双引号，或反过来。

**6. 同一个属性，有的笔记是单值，有的是列表，公式时灵时不灵。** 解法：先用 `list()` 包一层，再调用列表函数。

**7. 给属性设了显示名，公式里却引用不到。** 原因：`displayName` 只管显示，不用于筛选和公式。解法：公式里写属性原名。

**8. 内部链接属性没被识别。** 原因：文本属性和列表属性里的内部链接必须加引号。手动输入时 Obsidian 会自动加，用模板插件时不会。解法：模板和 Agent 写 frontmatter 时，给 `[[...]]` 加上引号。

**9. 旧库里的 `tag`、`alias`、`cssclass` 突然不生效。** 原因：它们在 1.9 起不再被当作默认属性支持。解法：改成 `tags`、`aliases`、`cssclasses`，量大时用 Format converter。

**10. 新布局找不到。** List 和 Map 需要 1.10，Kanban 需要 1.14，Map 还要另装 Maps 插件。先对版本。

**11. Agent 调 `base:create`，条目建到了别处。** 原因：不指定文件时，命令作用于当前激活的 base 视图；「激活」对人来说是上下文，对 Agent 来说不可控。解法：每条命令都显式传 `file` 或 `path`，必要时再加 `view`。

**12. `random()` 生成的列每次看都不一样。** 它在每次加载视图时刷新，切换视图也会变。不要用它存需要稳定的值。

**13. 时长和数字相乘，结果不对。** 时长必须写在左边：`duration('5h') * 2`。日期算术本身不需要 `duration()`，但时长要和标量做运算时就需要。

**14. 用 JSON 写的 frontmatter，保存后变了样。** JSON 会被读取、解释，并以 YAML 保存回去。要什么格式，就按什么格式写。

**15. 文本卡片在反向链接里找不到。** 只有文本的卡片不进反向链接。右键选 `Convert to file...` 转成文件。

**16. 画布导不出图片。** 空画布不能导出；移动端不提供导出图片。

## 参考来源

- [Bases syntax](https://help.obsidian.md/bases/syntax)，Obsidian 官方帮助，核实于 2026-11-24
- [Functions](https://help.obsidian.md/bases/functions)，Obsidian 官方帮助，核实于 2026-11-24
- [Views](https://help.obsidian.md/bases/views)，Obsidian 官方帮助，核实于 2026-11-24
- [Properties](https://help.obsidian.md/properties)，Obsidian 官方帮助，核实于 2026-11-24
- [Canvas](https://help.obsidian.md/canvas)，Obsidian 官方帮助，核实于 2026-11-24
- [JSON Canvas Spec 1.0](https://jsoncanvas.org/spec/1.0/)，开放规范，版本 1.0 发布于 2024-03-11，核实于 2026-11-24
- [Obsidian CLI](https://help.obsidian.md/cli)，Obsidian 官方帮助，Bases、属性、模板相关命令，核实于 2026-11-24

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
