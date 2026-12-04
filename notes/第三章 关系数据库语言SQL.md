## 3.1 SQL简介
### 3.1.1 SQL 的产生和发展

**发展历程**

- **1970 年**：美国 IBM 研究中心的 E.F.Codd 连续发表多篇论文，提出关系模型。
- **1972 年**：IBM 公司开始研制实验型关系数据库管理系统 SYSTEM R，配制的查询语言称为 SQUARE 语言。
- **1974 年**：Boyce 和 Chamberlin 把 SQUARE 修改为 SEQUEL。
- **1978 年**：SEQUEL 简称为 SQL，即 "结构式查询语言"，但其发音仍为 "sequel"。

**标准演进**

时间轴节点（编号 1～6）：

1. **ANSI SQL 1986**
2. **ISO SQL 1987**
    - 二者共同指向 → **SQL/86**
3. **SQL/89**（约 120 页）
4. **SQL/92**（约 622 页）
5. **SQL/99**（约 1700 页）
6. **SQL/2003**

> 在未来很长一段时间里，SQL 仍将是关系数据库领域的主流语言。在软件工程、人工智能领域，SQL 已显示出相当大的潜力。

---

### 3.1.2 SQL 数据库的体系结构

**术语对照**

SQL 数据库的体系结构也是 3 层结构，但术语与传统的关系模型术语不同。

- 关系模式 → 基本表（Base Table）
- 存储模式 → 存储文件（Stored File）
- 子模式 → 视图（View）
- 元组 → 行（Row）
- 属性 → 列（Column）

**基本表、存储文件与视图**

基本表：

- 本身独立存在的表
- SQL 中一个关系就对应一个基本表
- 一个（或多个）基本表对应一个存储文件
- 一个表可以带若干索引

存储文件：

视图：

- 从一个或几个基本表导出的表
- 数据库中只存放视图的定义而不存放视图对应的数据
- 视图是一个虚表
- 用户可以在视图上再定义视图

**体系结构要点**

① 一个 SQL 模式（Schema）是表和约束的集合。 ② 一个表由行集构成，一行是列的序列。 ③ 表有三种类型：基本表、视图和导出表。 ④ 基本表与存储文件间的联系是 M:N。每个存储文件与外部存储器上一个物理文件对应。 ⑤ 用户可以用 SQL 语句对基本表和视图进行查询等操作。在用户看来，两者是一样的，都是表。 ⑥ SQL 用户可以是应用程序，也可以是终端用户。

---

### 3.1.3 SQL 的组成

核心 SQL 主要有四个部分：

① **数据定义语言**，即 SQL DDL。

- 用于定义 SQL 模式、基本表、视图、索引等结构。

② **数据操纵语言**，即 SQL DML。

- 数据操纵分成数据查询和数据更新两类。
- 其中数据更新又分成插入、删除和修改三种操作。

③ **嵌入式 SQL 语言的使用规定。**

- SQL 语句嵌入在宿主语言程序中的规则。

④ **数据控制语言**，即 SQL DCL。

- 对基本表和视图的授权、完整性规则的描述、事务控制等内容。

---

### 3.1.4 SQL 的特点

① SQL 具有十分灵活和强大的查询功能，其 SELECT 语句能完成相当复杂的查询操作。 ② SQL 不是一个应用开发语言，它只提供对数据库的操作功能，不能完成屏幕控制、菜单管理、报表生成等功能。 ③ SQL 是国际标准语言，有利于各种数据库之间交换数据，有利于程序的移植，有利于实现高度的数据独立性，有利于实现标准化。 ④ SQL 的词汇不多，完成核心功能只用了 9 个英语动词，它的语法结构接近英语，因此容易学习和使用。

表格

|SQL 功能|动词|
|---|---|
|数据查询|SELECT|
|数据定义|CREATE, DROP, ALTER|
|数据操纵|INSERT, UPDATE, DELETE|
|数据控制|GRANT, REVOKE|

⑤ **综合统一**

- 集数据定义语言（DDL），数据操纵语言（DML），数据控制语言（DCL）功能于一体。

⑥ **高度非过程化**

- SQL 只要提出 "做什么"，无须了解存取路径。

⑦ **面向集合的操作方式**

- 非关系数据模型采用面向记录的操作方式，操作对象是一条记录。
- SQL 采用集合操作方式，操作对象和查找结果都是元组的集合。

⑧ **以同一种语法结构提供多种使用方式**

- 既是独立语言，又是嵌入式语言。

## 3.2 SQL的数据定义 ★★★★★

**SQL模式、基本表和索引的创建和撤销**
### 3.2.1 SQL模式的创建和撤销

#### （1）SQL模式的创建
CREAT SCHEMA <模式名> AUTHORZIATION 用户名/拥有者;

#### （2）SQL模式的撤销
DROP SCHEMA <模式名> CASCADE/RESTRICT;

（1）CASCADE(级联式)方式：执行DROP语句时，把SQL模式及其下属的基本表、视图、索引等所有元素全部撤销

（2）RESTRICT(约束式)方式：执行DROP语句时，只有当SQL模式中没有任何下属元素时，才能撤销SQL模式，否则拒绝执行DROP语句

### 3.2.2 基本数据类型

**SQL提供的主要数据类型（也成为“域类型”）有：**
#### （1）数值型

|类型|说明|
|---|---|
|INTEGER|长整数（也可写成 INT），长度为 4B|
|SMALLINT|短整数，长度为 2B|
|REAL|浮点数|
|DOUBLE PRECISION|双精度浮点数|
|FLOAT(n)|浮点数，精度至少为 n 位数字|
|NUMERIC(p, d)|定点数，由 p 位数字（不包括符号、小数点）组成，小数点后面有 d 位数字，也可写成 DECIMAL (p, d) 或 DEC (p, d)|

#### （2）字符串型
| 类型         | 说明               |
| ---------- | ---------------- |
| CHAR(n)    | 长度为 n 的定长字符串     |
| VARCHAR(n) | 具有最大长度为 n 的变长字符串 |
#### （3）位串型

| 类型             | 说明               |
| -------------- | ---------------- |
| BIT(n)         | 长度为 n 的二进制位串     |
| BIT VARYING(n) | 最大长度为 n 的变长二进制位串 |
#### （4）时间型
|类型|说明|
|---|---|
|DATE|日期，包含年、月、日，形为 YYYY-MM-DD|
|TIME|时间，包含一日的时、分、秒，形为 HH:MM:SS|

SQL允许在上面列出的类型的值上执行比较操作，但算术操作只限于数值类型。SQL还提供一种时间间隔(INTERVAL)的数据类型，例如两个日期类型值的差，就是一个间隔类型的值，如果一个日期类型值加上一个间隔类型的值，或减去一个间隔类型的值，就可得到另外一个日期

SQL允许用户使用“CREATEDOMAIN”语句定义新的域，例如定义一个新的域
PERSON_NAME:

CREATE DOMAIN PERSON_NAME CHAR(8);
这样就可以像使用基本类型一样，用域名PERSON_NAME来定义属性的类型

### 3.2.3 基本表的创建、修改和撤销

#### （1）基本表的创建

创建基本表，可用 CREATE TABLE 语句实现：

```
CREATE TABLE <基本表名>
     (<列名 类型>,
      ...
      <完整性约束>,
      ...)
```

表中每个列的类型可以是基本数据类型，也可以是用户预先定义的域名。完整性约束主要有 3 种子句：主键子句（PRIMARY KEY）、外键子句（FOREIGN KEY）和检查子句（CHECK）。

每个基本表的创建定义中包含了若干列的定义和若干个完整性约束。下面举例说明。

**例 3.1** 对于教学数据库中的 4 个关系：

- 教师关系　　`T(T#, TNAME, TITLE)`
- 课程关系　　`C(C#, CNAME, T#)`
- 学生关系　　`S(S#, SNAME, AGE, SEX)`
- 选课关系　　`SC(S#, C#, SCORE)`

基本表 T 可用下列语句创建：

```
CREATE TABLE T
     (T#    CHAR(4)  NOT NULL,
      TNAME CHAR(8)  NOT NULL,
      TITLE CHAR(10),
      PRIMARY KEY(T#));
```

SQL 中允许列值是空值，但当要求某一列的值不允许空值时就应在定义该列时写上关键字 "NOT NULL"，就像这里的 T# 和 TNAME 后有 "NOT NULL" 字样。但在此处，由于主键子句（PRIMARY KEY）已定义 T# 是主键，因此列 T# 的定义中 "NOT NULL" 是冗余的，可以不写。但为了提高可读性，写上也无妨。

对于基本表 C、S 和 SC 可以用下列语句创建：

```
CREATE TABLE C
     (C#    CHAR(4),
      CNAME CHAR(10) NOT NULL,
      T#    CHAR(4),
      PRIMARY KEY(C#),
      FOREIGN KEY(T#) REFERENCES T(T#));
```

在基本表 C 的定义中说明了主键是 C#，外键是 T#，并指出外键 T# 和基本表 T 中的 T# 列对应，此处对应的列名恰好同名，实际上也可以不同名，只要指出其对应性即可。外键体现了关系数据库的参照完整性。

```
CREATE TABLE S
     (S#    CHAR(4)  NOT NULL,
      SNAME CHAR(8)  NOT NULL,
      AGE   SMALLINT,
      SEX   CHAR(1),
      PRIMARY KEY(S#));

CREATE TABLE SC
     (S#    CHAR(4),
      C#    CHAR(4),
      SCORE SMALLINT,
      PRIMARY KEY(S#,C#),
      FOREIGN KEY(S#) REFERENCES S(S#),
      FOREIGN KEY(C#) REFERENCES C(C#));
```

在基本表 SC 的定义中说明了主键是 (S#,C#)，定义了两个外键，并指出外键 S# 和基本表 S 中的 S# 列对应，外键 C# 和基本表 C 中的 C# 列对应。

在上例中，每个语句结束时都加了分号 ";"。但读者应注意，在 SQL 标准中，分号不是语句的组成部分。在具体 DBMS 中，有的系统规定必须加分号，表示语句结束，有的系统规定不加。本书为了醒目，特在每个语句结束处加上分号。

在用 CREATE 语句创建基本表时，最初只是一个空的框架，接下来，用户可使用 INSERT 命令把数据插入基本表。关系数据库产品都有数据装载程序，可以把大量原始数据装入基本表。

#### （2）基本表结构的修改
在基本表建立并使用一段时期后，可以根据实际需要对基本表的结构进行修改，即增加新的列、删除原有的列或修改数据类型、宽度等。

**(1) 增加新的列**用 "ALTER … ADD …" 语句，其句法如下：

```
ALTER TABLE <基本表名> ADD <列名> <类型>
```

**例 3.2** 在基本表 S 中增加一个地址（ADDRESS）列，可用下列语句：

```
ALTER TABLE S ADD ADDRESS VARCHAR(30);
```

应注意，新增加的列不能定义为 "NOT NULL"。基本表在增加一列后，原有元组在新增加的列上的值都被定义为空值（NULL）。

**(2) 删除原有的列**用 "ALTER … DROP …" 语句，其句法如下：

```
ALTER TABLE <基本表名> DROP <列名> [CASCADE | RESTRICT]
```

此处 CASCADE 方式表示：在基本表中删除某列时，所有引用到该列的视图和约束也要一起自动地被删除。而 RESTRICT 方式表示在没有视图或约束引用该属性时，才能在基本表中删除该列，否则拒绝删除操作。

**例 3.3** 在基本表 S 中删除年龄（AGE）列，并且把引用该列的所有视图和约束也一起删除，可用下列语句：

```
ALTER TABLE S DROP AGE CASCADE;
```

**(3) 修改原有列的类型、宽度**用 "ALTER … MODIFY …" 语句，其句法如下：

```
ALTER TABLE <基本表名> MODIFY <列名> <类型>
```

**例 3.4** 在基本表 S 中 S# 的长度修改为 6，可用下列语句：

```
ALTER TABLE S MODIFY S# CHAR(6);
```

#### （3）基本表的撤销
在基本表不需要时，可以用 "DROP TABLE" 语句撤销。在一个基本表撤销后，其所有数据也就丢失了。

撤销语句的句法如下：

```
DROP TABLE <基本表名> [CASCADE | RESTRICT]
```

此处的 CASCADE、RESTRICT 的语义同前面句法中的语义一样。

**例 3.5** 需要撤销基本表 S，但只有在没有视图或约束引用基本表 S 中的列时才能撤销，否则拒绝撤销。可用下列语句实现：

```
DROP TABLE S RESTRICT;
```

### 3.2.4 索引的创建和撤销

#### （1）索引的创建
创建索引可用 "CREATE INDEX" 语句实现。其句法如下：

```
CREATE [UNIQUE] INDEX <索引名> ON <基本表名>(<列名序列>)
```

**例 3.6** 如果在创建学生基本表 S 时未使用主键子句，那么可用建索引的方法来起到建主键的作用：

```
CREATE UNIQUE INDEX S#_INDEX ON S(S#);
```

此处关键字 UNIQUE 表示每个索引值对应唯一的数据记录。

SQL 中的索引是非显式索引，也就是在索引创建以后，用户在索引撤销前不会再用到该索引键的名，但是索引在用户查询时会自动起作用。

一个索引键也可以对应多个列。索引可以升序排列，也可以降序排列，升序排列用 ASC 表示，降序排列用 DESC 表示，默认时表示升序排列。例如，可以对基本表 SC 中的 (S#, C#) 建立索引：

```
CREATE UNIQUE INDEX SC_INDEX ON SC(S# ASC, C# DESC);
```
#### （2）索引的撤销

当索引不需要时，可以用 "DROP INDEX" 语句撤销，其句法如下：

```
DROP INDEX <索引名>
```

**例 3.7** 撤销索引 S#_INDEX 和 SC_INDEX，可用下列语句：

```
DROP INDEX S#_INDEX, SC_INDEX;
```

## 3.3 SQL 的数据查询
数据查询是关系运算理论在 SQL 中的具体体现。数据查询语句既有关系代数的特点，又有关系演算的特点。本节先介绍 SELECT 查询语句的基本结构和使用技术，再介绍该语句使用中的各种限制和规定。在学习时，应注意把 SELECT 语句和关系代数表达式联系起来考虑问题。

### 3.3.1 SELECT 查询语句的基本结构

**1. SELECT 句型**

在关系代数中最常用的式子是下列表达式：

π<sub>A₁,…,Aₙ</sub>(σ<sub>F</sub>(R₁ × … × R<sub>m</sub>))

这里 R₁，…，R<sub>m</sub> 为关系，F 是公式，A₁，…，A<sub>n</sub> 为属性。
#### SELECT-FROM-WHERE 句型

针对上述表达式，SQL 为此设计了 SELECT-FROM-WHERE 句型：

```
SELECT A₁,…,Aₙ
FROM   R₁,…,Rₘ
WHERE  F
```

这个句型是从关系代数表达式演变来的，但 WHERE 子句中的条件表达式 F 要比关系代数中的公式更灵活。

在 WHERE 子句的条件表达式 F 中可使用下列运算符：

1. 算术比较运算符：`<`、`<=`、`>`、`>=`、`=`、`<>` 或 `!=`。
2. 逻辑运算符：AND、OR、NOT。
3. 集合成员资格运算符：IN、NOT IN。
4. 谓词：EXISTS（存在量词）、ALL、SOME、UNIQUE。
5. 聚合函数：AVG（平均值）、MIN（最小值）、MAX（最大值）、SUM（和）、COUNT（计数）。
6. F 中的运算对象还可以是另一个 SELECT 语句，即 SELECT 语句可以嵌套。

另外，SELECT 语句的查询结果之间还可以进行集合的并、交、差操作，其运算符是：UNION（并）、INTERSECT（交）、EXCEPT（差）。

由于 WHERE 子句中的条件表达式可以很复杂，因此 SELECT 句型能表达的语义远比演变前的关系代数表达式复杂得多，SELECT 语句能表达所有的关系代数表达式。

#### SELECT 语句的使用技术

SELECT 语句使用时有 3 种写法：连接查询、嵌套查询和带存在量词的嵌套查询。下面例 3.8 中给出了这 3 种写法。例 3.9 是最常用到的一些查询写法。

**例 3.8** 对于教学数据库中的 4 个关系：

- 教师关系　　`T(T#,TNAME,TITLE)`
- 课程关系　　`C(C#,CNAME,T#)`
- 学生关系　　`S(S#,SNAME,AGE,SEX)`
- 选课关系　　`SC(S#,C#,SCORE)`

用户有一个查询语句：检索学习课程号为 C2 课程的学生学号与姓名。这个查询要从基本表 S 和 SC 中检索数据，因此可以有下面 3 种写法。

**第一种写法（连接查询）：**

```
SELECT S.S#,SNAME
FROM S,SC
WHERE S.S#=SC.S# AND C#='C2';
```

这个语句执行时，要先对 FROM 后的基本表 S 和 SC 做笛卡儿积操作，然后再做等值连接（S.S#=SC.S#）、选择（C#='C2'）和投影等操作。由于 S# 在 S 和 SC 中都出现，因此引用时需注上基本表名，如 S.S#、SC.S# 等。

**第二种写法（嵌套查询）：**

```
SELECT S#,SNAME
FROM S
WHERE S# IN(SELECT S#
            FROM SC
            WHERE C#='C2');
```

这里外层 WHERE 子句中嵌有一个 SELECT 语句，SQL 允许多层嵌套。这里嵌套的子查询在外层查询处理之前执行。即先在基本表 SC 中求出选修课程 C2 的 S# 值，然后再在表 S 中据 S# 值求出 SNAME 值。

由此可见，查询涉及多个基本表时用嵌套结构逐次求解，层次分明，具有结构程序设计特点，并且嵌套查询的执行效率也比连接查询的笛卡儿积效率高。在嵌套查询中，IN 是常用到的谓词，其结构为 "元组 IN（集合）"，表示元组在集合内。

在上述查询中，S 是基本表名，但应看成是元组变量，取自于基本表 S 中的元组。而列名 S#、C# 等应看成是元组分量。从这里可以看出，SQL 语句有元组演算特点。

这个查询的嵌套写法还可以有另外一种：

```
SELECT S#,SNAME
FROM S
WHERE 'C2' IN(SELECT C#
               FROM SC
               WHERE S#=S.S#);
```

此处内层查询称为 "相关子查询"，子查询中的查询条件依赖于外层查询中的某个值，所以子查询的处理不止一次，要反复求值，以供外层查询使用。

**第三种写法（使用存在量词的嵌套查询）：**

```
SELECT S#,SNAME
FROM S
WHERE EXISTS(SELECT *
              FROM SC
              WHERE SC.S#=S.S# AND C#='C2');
```

此处 "SELECT *" 表示从表中取出所有列。谓词 EXISTS 表示存在量词符号 ∃，其语义是内层查询的结果应该为非空（即至少存在一个元组）。

**例 3.9** 对于教学数据库中的 4 个基本表 T、C、S、SC，下面用 SELECT 语句表达第 2 章例 2.6 中的各个查询语句。

① 检索学习课程号为 C2 的学生学号与成绩。

```
SELECT S#,SCORE
FROM SC
WHERE C#='C2';
```

② 该语句已在例 3.8 中介绍过。

③ 检索至少选修 LIU 老师所授课程中一门课程的学生学号与姓名。

```
SELECT S.S#,SNAME
FROM S,SC,C,T
WHERE S.S#=SC.S# AND SC.C#=C.C# AND C.T#=T.T# AND TNAME='LIU';
```

与②一样，本例也有多种写法，例如，嵌套查询写法：

```
SELECT S#,SNAME
FROM S
WHERE S# IN(SELECT S#
             FROM SC
             WHERE C# IN(SELECT C#
                          FROM C
                          WHERE T# IN(SELECT T#
                                       FROM T
                                       WHERE TNAME='LIU')));
```

④ 检索选修课程号为 C2 或 C4 的学生学号。

```
SELECT S#
FROM SC
WHERE C#='C2' OR C#='C4';
```

⑤ 检索至少选修课程号为 C2 和 C4 的学生学号。

```
SELECT X.S#
FROM SC AS X,SC AS Y
WHERE X.S#=Y.S# AND X.C#='C2' AND Y.C#='C4';
```

同一个基本表 SC 在一层中出现了两次，为加以区别，引入别名 X 和 Y。也可看成定义了两个元组变量 X 和 Y。在语句中应用别名对列名加以限定，如 X.S#、Y.S# 等。书写时，保留字 AS 在语句中可省略，可直接写成 "SC X,SC Y"。

⑥ 检索不学 C2 课程的学生姓名与年龄。

```
SELECT SNAME,AGE
FROM S
WHERE S# NOT IN(SELECT S#
                 FROM SC
                 WHERE C#='C2');
```

或者：

```
SELECT SNAME,AGE
FROM S
WHERE NOT EXISTS(SELECT *
                  FROM SC
                  WHERE SC.S#=S.S# AND C#='C2');
```

这个查询不能使用连接查询写法。

⑦ 检索学习全部课程的学生姓名。

在表 S 中找学生，要求这个学生学了全部课程。换言之，在表 S 中找学生，在 C 中不存在一门课程，这个学生没有学。按照此语义，就可写出查询语句的 SELECT 表达方式：

```
SELECT SNAME
FROM S
WHERE NOT EXISTS              /* C表中不存在一门课程 */
    (SELECT *
     FROM C
     WHERE NOT EXISTS         /* 该学生没有学 */
         (SELECT *
          FROM SC
          WHERE SC.S#=S.S# AND SC.C#=C.C#));
```

⑧ 检索所学课程包含学生 S3 所学课程的学生学号。

这一查询的写法类似于⑦的写法。其思路如下：

- 在 SC 表中找一个学生 (S#)
- 对于 S3 学的每一门课 (C#)
- 该学生都学了。

然后，改写成双重否定形式：在 SC 表中找一个学生 (S#)，不存在 S3 学的一门课 (C#)，该学生没有学。这样就能很容易地写出 SELECT 语句：

```
SELECT DISTINCT S#
FROM SC AS X
WHERE NOT EXISTS                 /* 不存在S3学的一门课 */
    (SELECT *
     FROM SC AS Y
     WHERE Y.S#='S3'
       AND NOT EXISTS            /* 该学生没有学 */
         (SELECT *
          FROM SC AS Z
          WHERE Z.S#=X.S# AND Z.C#=Y.C#));
```

此处关键字 DISTINCT 表示要去掉重复的 S# 值，否则查询结果中可能有重复的 S# 值。

#### SELECT 语句的图示形式

为了加深对 SELECT 语句的理解，下面用图示形式来解释 SELECT 语句的语义。

**例 3.10** 对于例 3.9 中的 8 个查询语句的图示形式如下所述（图 3.2～图 3.9）。

- ① 检索学习课程号为 C2 课程的学生学号与成绩，见图 3.2。图中 "P."（即 Print）表示用户需要的数据，"C2" 为常量。
- ② 检索学习课程号为 C2 课程的学生学号与姓名，见图 3.3。图中 "_X" 表示表格等值连接的条件。
- ③ 检索至少选修 LIU 老师所授课程中一门课程的学生学号与姓名，见图 3.4。图中用 "_X"、"_Y" 和 "_Z" 表示表格等值连接的条件，"LIU" 为常量。
- ④ 检索选修课程号为 C2 或 C4 课程的学生学号，见图 3.5。图中两行之间的关系为 "逻辑或"。
- ⑤ 检索至少选修课程号为 C2 和 C4 课程的学生学号，见图 3.6。图中两行的 "_X" 前不能都加上 "P."。
- ⑥ 检索不学 C2 课程的学生姓名与年龄，见图 3.7。图中 "┐" 表示 "NOT EXISTS"，即 "不存在满足此条件的元组"。
- ⑦ 检索学习全部课程的学生姓名，见图 3.8。
- ⑧ 检索所学课程包含学生 S3 所学课程的学号，见图 3.9。

（以上为元组演算风格的图示，原图为表格连线示意图，此处以文字描述其语义。）
### 3.3.2 SELECT 语句的完整结构

**1. 聚合函数**

SQL 提供了下列聚合函数：

表格

|聚合函数|含义|
|---|---|
|`COUNT(*)`|计算元组的个数|
|`COUNT(<列名>)`|对一列中的值计算个数|
|`SUM(<列名>)`|求某一列值的总和（此列的值必须是数值型）|
|`AVG(<列名>)`|求某一列值的平均值（此列的值必须是数值型）|
|`MAX(<列名>)`|求某一列值的最大值|
|`MIN(<列名>)`|求某一列值的最小值|

**例 3.11** 对教学数据库中的基本表 T、C、S、SC 的数据进行查询和计算。

① 求男学生的总人数和平均年龄。

```
SELECT COUNT(*),AVG(AGE)
FROM S
WHERE SEX='M';
```

② 统计选修了课程的学生人数。

```
SELECT COUNT(DISTINCT S#)
FROM SC;
```

这里如果不加保留字 DISTINCT，那么统计出表的值是选修课程的学生人次数。由于有的学生选修了多门课，在统计时只能计做一人，因此，在 COUNT 函数的列名前面要加 DISTINCT，统计出来的值才是学生人数。

**2. SELECT 语句完整的句法**

```
SELECT <目标表的列名或列表达式序列>
FROM <基本表名和（或）视图序列>
[WHERE <行条件表达式>]
[GROUP BY <列名序列>
    [HAVING <组条件表达式>]]
[ORDER BY <列名[ASC|DESC]>[,...]]
```

句法中 `[]` 表示该选项可选。

整个语句的执行过程如下：

1. 读取 FROM 子句中基本表、视图的数据，执行笛卡儿积操作。
2. 选取满足 WHERE 子句中给出的条件表达式的元组。
3. 按 GROUP 子句中指定列的值分组，同时提取满足 HAVING 子句中组条件表达式的那些组。
4. 按 SELECT 子句中给出的列名或列表达式求值输出。
5. ORDER 子句对输出的目标表进行排序，附加说明按 ASC 升序排列，或按 DESC 降序排列。

在 SELECT 语句中，WHERE 子句称为 "行条件子句"，GROUP 子句称为 "分组子句"，HAVING 子句称为 "组条件子句"，ORDER 子句称为 "排序子句"。

**例 3.12** 对教学数据库的基本表 T、C、S、SC 中的数据进行查询和计算。

① 统计每门课程的学生选修人数，要求显示课程号、课程名和学生人数。

```
SELECT C.C#,CNAME,COUNT(S#)
FROM C,SC
WHERE C.C#=SC.C#
GROUP BY C.C#,CNAME;
```

由于要统计每一门课程的学生人数，因此把满足 WHERE 子句中条件的查询结果按课程号和课程名（C.C#,CNAME）分组，在每一组中的课程号和课程名相同。此时的 SELECT 子句应对每一分组进行操作，在每一组中，（C.C#,CNAME）只有一个值，统计出的 S# 值个数就是这一组中的学生人数。

② 求每一教师每门课程的学生选修人数（超过 50 人），要求显示教师工号、课程号和学生人数。显示时，查询结果按人数升序排列，人数相同按工号升序、课程号降序排列。

```
SELECT T#,C.C#,COUNT(S#)
FROM C,SC
WHERE C.C#=SC.C#
GROUP BY T#,C.C#
    HAVING COUNT(*)>50
ORDER BY 3,T#,C.C# DESC;
```

该语句先求出表 C 和 SC 中学生选修教师课程的那些元组，然后根据教师工号和课程号分组，去掉小于等于 50 人的组，对余下的组统计元组个数，再显示余下组的教师工号、课程号和人数。ORDER BY 子句中的数字 3 表示对 SELECT 子句中第 3 个属性值（学生人数）进行升序排列，若人数相同，则按工号升序、课程号降序排列。
### 3.3.3 数据查询中的限制和规定

在具体使用 SELECT 语句时，还有许多限制和规定，下面分别介绍。

**1. SELECT 子句的规定**

SELECT 子句用于描述查询输出的表格结构，即输出值的列名或表达式。其形式如下：

```
SELECT [ALL|DISTINCT] <列名或列表达式序列>|*
```

① DISTINCT 选项保证重复的行将从结果中去除；而 ALL 选项是默认的，将保证重复的行留在结果中，一般不必写出。 ② 星号 `*` 是对于在 FROM 子句中命名表的所有列的简写。 ③ 列表达式是对于一个单列求聚合值的表达式。 ④ 允许表达式中出现包含 `+`、`-`、`*`、`/` 以及列名、常数的算术表达式。

**例 3.13** 对基本表 T、C、S、SC 进行查询。

① 在基本表 SC 中检索男同学选修的课程的课程号。

```
SELECT DISTINCT C#
FROM S,SC
WHERE S.S#=SC.S# AND SEX='M';
```

由于一门课程可以有许多男同学选修，因此为避免输出重复的课程号，需在 SELECT 后面加上 DISTINCT。

② 检索每个学生的出生年份。

```
SELECT S#,SNAME,2008-AGE
FROM S;
```

这里 "2008-AGE" 不是列名，而是一个表达式。

**2. 列和基本表的改名操作**

有时，一个基本表在 SELECT 语句中多次出现，即这个表被多次调用。为区别不同的引用，应给每次的引用标上不同的名字，也就是把基本表定义为一个元组变量。这种情况已在前面例 3.9 的⑤、⑧中出现过。

有时，用户也可以要求输出的列名与基本表中的列名不一致，可在 SELECT 子句中用 "旧名 AS 新名 " 形式改名，下例说明了这一点。

**例 3.14** 在基本表 S 中检索每个学生的姓名和出生年份，输出的列名为 STUDENT_NAME 和 BIRTH_YEAR。

```
SELECT SNAME AS STUDENT_NAME,2006-AGE AS BIRTH_YEAR
FROM S;
```

在实际使用时，AS 字样可省略。

#### 集合的并、交、差操作

当两个子查询结果的结构完全一致时，可以让这两个子查询执行并、交、差操作。并、交、差的运算符为 UNION、INTERSECT 和 EXCEPT。

```
(SELECT 查询语句1)
UNION [ALL]
(SELECT 查询语句2)

(SELECT 查询语句1)
INTERSECT [ALL]
(SELECT 查询语句2)

(SELECT 查询语句1)
EXCEPT [ALL]
(SELECT 查询语句2)
```

上述操作中不带关键字 ALL 时，返回结果消除了重复元组；而带 ALL 时，返回结果中未消除重复元组。



### 3.3.4 条件表达式中的比较操作

条件表达式可以用各种运算符组合而成，常用的比较运算符见表 3.1。下面分别介绍。

**表 3.1 常用的比较运算符**

表格

|运算符名称|符号及格式|说明|
|---|---|---|
|算术比较判断|`<表达式1>θ<表达式2>`|比较两个表达式的值|
|之间判断|`<表达式1>[NOT] BETWEEN <表达式2> AND <表达式3>`|查找（不）在给定范围内的数据|
|相同判断|`<字符串>[NOT] LIKE <匹配模式>`|查找（不）包含给定模式的值|
|空值判断|`<表达式> IS [NOT] NULL`|判断某值是否为空值|
|之内判断|`<元组>[NOT] IN (<集合>)`|判断某元组是否在某集合内|
|限定比较判断|`<元组>θ ALL\|SOME\|ANY (<集合>)`|元组与集合中的每（某）一个元组满足 θ 比较|
|存在判断|`[NOT] EXISTS (<集合>)`|判断集合是否至少存在一个元组|
|唯一判断|`[NOT] UNIQUE (<集合>)`|判断集合是否没有重复元组|

**1. 算术比较操作**

条件表达式中可出现算术比较运算符（`<,<=,>,>=,=,!=`），也可以用 "BETWEEN … AND …" 比较运算符限定一个值的范围。

**例 3.15** 在基本表 S 中检索 18～20 岁的学生姓名，可用下列语句实现：

```
SELECT SNAME
FROM S
WHERE AGE>=18 AND AGE<=20;
```

若使用 "BETWEEN … AND …"，就更容易理解了：

```
SELECT SNAME
FROM S
WHERE AGE BETWEEN 18 AND 20;
```

类似地，不在某个范围内可以用 "NOT BETWEEN … AND …" 比较运算符。

**2. 字符串的匹配操作**

条件表达式中字符串的匹配操作符是 "LIKE"。在表达式中可使用两个通配符：

- 百分号（%）：与零个或多个字符组成的字符串匹配。
- 下画线（_）：与单个字符匹配。

**例 3.16** 在基本表 S 中检索姓名以字符 D 打头的学生姓名。

```
SELECT SNAME
FROM S
WHERE SNAME LIKE 'D%';
```

在需要时，也可使用 "NOT LIKE" 比较运算符。

为了使字符串中包含特殊字符（即 % 和 _），SQL 允许定义转义字符。转义字符紧靠特殊字符并放在它前面，表示该特殊字符将被当成普通字符。在 LIKE 比较中使用 ESCAPE 关键字来定义转义符。如果使用反斜线（`\`）作为转义符，那么：

- `LIKE 'ab\%cd' ESCAPE '\'`　匹配所有以 "ab% cd" 开头的字符串。
- `LIKE 'ab\\cd' ESCAPE '\'`　匹配所有以 "ab\cd" 开头的字符串。

SQL 允许使用 NOT LIKE 比较运算符查找不匹配项。

SQL 还允许在字符上使用多种函数，例如连接（`||`）、提取子串、计算字符串长度、大小写转换操作。

**3. 空值的比较操作**

SQL 中允许列值为空，空值用保留字 NULL 表示。

**例 3.17** 在基本表 S 中检索年龄为空值的学生姓名。

```
SELECT SNAME
FROM S
WHERE AGE IS NULL;
```

这里用 "IS NULL" 测试列值是否为空值。如果要测试非空值，可用短语 "IS NOT NULL"。

空值的存在增加了算术操作和比较操作的复杂性。SQL 中规定，涉及 `+、-、*、/` 的算术表达式中有一个值是空值时，表达式的值也是空值。涉及空值的比较操作的结果认为是 "false"。

在聚合函数中遇到空值时，除了 `COUNT(*)` 外，都跳过空值而去处理非空值。

**4. 集成员资格的比较**

SQL 提供 SELECT 语句的嵌套子查询机制。子查询是嵌套在另一个查询中的 SELECT 语句。判断元组是否在子查询的结果（即集合）中的操作，称为 "集成员资格比较"。其形式如下：

```
<元组> [NOT] IN (<集合>)
```

这里的集合可以是一个 SELECT 查询语句，或者是元组的集合，但其结构应与前面元组的结构相同。IN 操作符表示：如果元组在集合内，那么其逻辑值为 true，否则为 false。这些操作在例 3.8、例 3.9 中已使用过，下面再举一例。

**例 3.18** 在基本表 S 和 SC 中检索至少不学 C2 和 C4 两门课程的学生学号。可用下列形式表示：

```
SELECT S#
FROM S
WHERE S# NOT IN(SELECT S#
                FROM SC
                WHERE C# IN ('C2','C4'));
```

上式中的子查询表示选修 C2 课程或 C4 课程的学生学号，这个查询的否定是表示至少不学 C2 和 C4 两门课程的学生学号，就是外层查询的形式。

**5. 集成员的算术比较**

其形式如下：

```
<元组>θ ALL|SOME|ANY (<集合>)
```

这里要求 "元组" 与集合中 "元组" 的结构一致。θ 是算术比较运算符，"θ ALL" 操作表示左边那个元组与右边集合中的每一个元组满足 θ 运算，"θ SOME" 操作表示左边那个元组与右边集合中至少一个元组满足 θ 运算。ANY 和 SOME 是同义词，早期的 SQL 标准用 ANY，为避免与英语中 ANY 意思混淆，后来的标准都改为 SOME。

这里应该注意，元组比较操作与字符串比较类似。例如 `(a1,a2)<=(b1,b2)`，其意义与 `(a1<b1) OR ((a1=b1) AND (a2<=b2))` 等价。两个元组相等，则要求其对应的列值都相等。

**例 3.19** 对基本表 S、SC、C 的数据进行检索。

① 检索学习课程号为 C2 课程的学生学号与姓名。

此查询在例 3.8 中用 IN 表达。实际上 IN 可用 "=SOME" 代替：

```
SELECT S#,SNAME
FROM S
WHERE S# = SOME(SELECT S#
                FROM SC
                WHERE C#='C2');
```

② 检索至少有一门成绩超过学生 S4 一门成绩的学生学号。

```
SELECT DISTINCT S#
FROM SC
WHERE SCORE > SOME(SELECT SCORE
                   FROM SC
                   WHERE S#='S4');
```

③ 检索不学 C2 课程的学生姓名与年龄。

此查询在例 3.9 的⑥中用 NOT IN 表示，现在也可以用 "<> ALL" 表示：

```
SELECT SNAME,AGE
FROM S
WHERE S# <> ALL(SELECT S#
                FROM SC
                WHERE C#='C2');
```

④ 检索平均成绩最高的学生学号。

```
SELECT S#
FROM SC
GROUP BY S#
HAVING AVG(SCORE)>= ALL(SELECT AVG(SCORE)
                        FROM SC
                        GROUP BY S#);
```

在 SQL 中，不允许对聚合函数进行复合运算，因此不能写成 "SELECT MAX (AVG (SCORE))" 的形式。

**6. 集合空否的测试**

可以用谓词 EXISTS 来测试一个集合是否为非空，或空。其形式如下：

```
[NOT] EXISTS(<集合>)
```

不带 NOT 的操作，当集合非空时（即至少存在一个元组），其逻辑值为 true，否则为 false。带 NOT 的操作，当集合为空时，其值为 true，否则为 false。

这些操作在例 3.8、例 3.9 中已使用过，此处不再举例。

**7. 集合中重复元组是否存在的测试**

可以用谓词 UNIQUE 来测试一个集合里是否有重复元组存在。形式如下：

```
[NOT] UNIQUE(<集合>)
```

不带 NOT 的操作，当集合中不存在重复元组时，其逻辑值为 true，否则为 false。带 NOT 的操作，当集合中存在重复元组时，其逻辑值为 true，否则为 false。

**例 3.20** 在基本表 T 和 C 中检索只开设了一门课程的教师工号和姓名。

```
SELECT T#,TNAME
FROM T
WHERE UNIQUE(SELECT T#
             FROM C
             WHERE C.T#=T.T#);
```



### 3.3.5 嵌套查询的改进写法

由于 SELECT 语句中可以嵌套，使得查询非常复杂，并且难于理解。为降低复杂度，SQL 标准提供了两个方法来改进：导出表和临时视图。这两种数据结构只在自身的语句中有效。

**1. 导出表的使用**

SQL2 允许在 FROM 子句中使用子查询。如果在 FROM 子句中使用了子查询，那么要给子查询的结果起个表名和相应的列名。

**例 3.21** 在基本表 SC 中检索平均成绩最高的学生学号。

这个查询在例 3.19④中是使用嵌套的方法书写的。现在可以把子查询定义为导出表（命名为 RESULT），移到外层查询的 FROM 子句中，得到如下形式：

```
SELECT SC.S#
FROM SC,(SELECT AVG(SCORE)
         FROM SC
         GROUP BY S#) AS RESULT(AVG_SCORE)
GROUP BY SC.S#
HAVING AVG(SC.SCORE)>= ALL(RESULT.AVG_SCORE);
```

**2. WITH 子句和临时视图**

SQL3 允许用户用 WITH 子句定义一个临时视图（即子查询），置于 SELECT 语句的开始处。而临时视图本身是用 SELECT 语句定义的。

**例 3.22** 例 3.21 的 SELECT 语句还可以改写成使用 WITH 子句的形式。也就是把子查询定义成临时视图（RESULT），置于 SELECT 语句的开始处，得到如下形式：

```
WITH RESULT(AVG_SCORE)AS
    (SELECT AVG(SCORE)
     FROM SC
     GROUP BY S#)
SELECT S#
FROM SC,RESULT
GROUP BY S#
HAVING AVG(SCORE)>=ALL(RESULT.AVG_SCORE);
```

用 FROM 子句或 WHERE 子句中的嵌套子查询，在阅读时晦涩难懂。把子查询组织成 WITH 子句可以使查询在逻辑上更加清晰。
### 3.3.6 基本表的连接操作


人们对 20 世纪 80 年代的 SQL 标准提出批评，认为 SELECT 语句中无直接的连接或自然连接操作。SQL 吸收了这个意见，用较为直接的形式表示各式各样的连接操作，这些操作可在 FROM 子句中以直接的形式指出。

在书写两个关系的连接操作时，SQL2 把连接操作符分成连接类型和连接条件两部分（见图 3.10）。连接类型决定了如何处理连接条件中不匹配的元组。连接条件决定了两个关系中哪些元组应该匹配，以及连接结果中出现哪些属性。

**图 3.10 连接类型和连接条件**

表格

|连接类型|连接条件|
|---|---|
|`INNER JOIN`（内连接）|`NATURAL`（应写在连接类型的左边）|
|`LEFT OUTER JOIN`（左外连接）|`ON 等值连接条件`（应写在连接类型的右边）|
|`RIGHT OUTER JOIN`（右外连接）|`USING (A₁,A₂,…,Aₙ)`（应写在连接类型的右边）|
|`FULL OUTER JOIN`（完全外连接）||

下面是与连接操作有关的解释和说明：

1. 连接类型分成内连接和外连接两种。内连接是等值连接，外连接又分成左、右和完全外连接 3 种。连接类型中 INNER、OUTER 字样可不写。
2. 连接条件分成 3 种。
    - **NATURAL**：表示两个关系执行自然连接操作，即在两个关系的公共属性上做等值连接，运算结果中公共属性只出现一次。
    - **ON 等值连接条件**：具体列出两个关系在哪些相应属性上做等值连接。
    - **USING (A₁,A₂,…,Aₙ)**：类似于 NATURAL 形式，这里 A₁,A₂,…,Aₙ 是两个关系上的公共属性，但可以不是全部公共属性。在连接的结果中，公共属性 A₁,A₂,…,Aₙ 只出现一次。
3. 若连接操作是 "INNER JOIN"，未提及连接条件，那么这个操作等价于笛卡儿积，SQL2 把此操作定义为 "CROSS JOIN" 操作。
4. 若连接操作是 "FULL OUTER JOIN ON false"，这里连接的条件总是 false，那么这个操作类似于前面 2.2.4 节提到的 "外部并" 操作，但也有区别。这里操作结果要把两个关系的属性全部包括进去。SQL2 把此操作定义为 "UNION JOIN" 操作。

**例 3.23** 设有关系 R 和 S [图 3.11 的 (a) 和 (b)]。图 3.11 的 (c)、(d)、(e) 分别表示下面 3 个连接操作的结果：

```
E1: R NATURAL LEFT OUTER JOIN S
E2: R LEFT OUTER JOIN S ON R.B = S.B AND R.C = S.C
E3: R LEFT OUTER JOIN S USING(B)
```

（图 3.11 为关系 R、S 及 E1、E2、E3 的结果表格，此处从略。）
### 3.3.7 SQL3 中的递归查询
SQL3 用 WITH RECURSIVE 子句来支持递归查询的有限形式。这个方法是以 2.5 节的关系逻辑为基础。在前面 3.3.5 节中提到的子句，是创建一个临时视图，现在再附加一个关键字 RECURSIVE，指明这个临时视图是递归的。下面仍以第 2 章中的例 2.36 为例说明。

**例 3.24** 设课程之间有先修与后继的联系，其关系模式如下：

```
COURSE(C#,CNAME,PC#)
```

其属性表示课程号、课程名、直接先修课的课程号。

设临时视图 PRE (C#,PC#) 的属性表示课程号、直接或间接先修课的课程号。求 PRE，可以利用如下两个规则：

- (a) `PRE(x,y) ← COURSE(x,u,y)`
- (b) `PRE(x,y) ← COURSE(x,u,z) ∧ PRE(z,y)`

从这两个规则中可以开发出同样意义的 SQL 临时视图 PRE 的定义。下面的 SELECT 语句表示了这个递归查询：

```
WITH RECURSIVE PRE(C#,PC#)AS
    ((SELECT C#,PC# FROM COURSE)              -- ①
     UNION                                     -- ②
     (SELECT COURSE.C#,PRE.PC#                 -- ③
      FROM COURSE,PRE                          -- ④
      WHERE COURSE.PC#=PRE.C#))                -- ⑤
SELECT * FROM PRE;                            -- ⑥
```

上面第①行引入了临时视图 PRE 的定义，该关系实际的定义在第②～⑥行给出。该定义由两个查询的并集组成，对应于定义 PRE 的两个规则。第②行是并集的第一项，对应于规则 (a)，也就是基本规则。它表明，关系 COURSE 中每个元组的第一和第三个分量（C#,PC#）构成 PRE 的一个元组。

第④～⑥行对应于 PRE 定义的规则 (b)，也就是归纳规则。FROM 子句中 COURSE 和 PRE 代表规则中的两个子目标。COURSE 的第一个分量对应于规则 (b) 中的 x，PRE 的第二个分量对应于 y。COURSE 的第二个分量和 PRE 的第一个分量共同代表变量 z，也就是第⑥行这两个分量应相等。

最后，第⑦行描述了由整个查询生成的关系，它是关系 PRE 的一个副本。如果需要，也可以用更复杂的查询代替第⑦行。例如：

```
SELECT PC# FROM PRE WHERE C#='C4';    -- ⑧
```

将产生 C4 课程的所有先修课的课程号。

递归查询已在商业系统中崭露头角。本教材只是介绍了一个简单的概念。相信很快就会在许多 DBMS 中实现。


## 3.4 SQL 的数据更新
#### 3.4.1 数据插入

数据插入分 4 种：

1. 单元组的插入
2. 多元组的插入
3. 查询结果的插入
4. 表的插入

##### 单元组的插入

**语法：**

```
INSERT INTO 基本表名 [(列名表)] VALUES (元组值)
```

**例 3.25**

① 往基本表 S 中插入一个元组（S36，GU，20，M）。

```
INSERT INTO S(S#,SNAME,AGE,SEX)
     VALUES('S36','GU',20,'M');
```

② 往基本表 SC 中插入一个选课元组（S5，C8），此处成绩值为空值。

```
INSERT INTO SC(S#,C#)
     VALUES('S5','C8');
```

##### 多元组的插入

**语法：**

```
INSERT INTO 基本表名 [(列名表)]
     VALUES (元组值),(元组值),……,(元组值)
```

例③ 往基本表 SC 中连续插入三个元组。

```
INSERT INTO SC
     VALUES('S4','C4',85),
            ('S3','C6',90),
            ('S7','C2',70);
```

##### 查询结果的插入

**语法：**

```
INSERT INTO 基本表名 [(列名表)] <SELECT查询语句>
```

这个语句可把一个 SELECT 语句的查询结果插到某个基本表中。

④ 在基本表 SC 中，把平均成绩大于 80 分的男同学的学号和平均成绩存入另一个已知的表 S_SCORE (S#,AVG_SCORE) 中。

```
INSERT INTO S_SCORE(S#,AVG_SCORE)
     SELECT S#,AVG(SCORE)
     FROM SC
     WHERE S# IN
          (SELECT S# FROM S WHERE SEX='M')
     GROUP BY S#
     HAVING AVG(SCORE)>80;
```

##### 表的插入

**语法：**

```
INSERT INTO 基本表名1 [(列名表)] TABLE 基本表名2
```

这个语句可把基本表 2 的值插入到基本表 1 中。

⑤ 某一个班级的选课情况已在基本表 SC4 (S#,C#) 中，把 SC4 的数据插入到表 SC 中。

```
INSERT INTO SC(S#,C#)
     TABLE SC4;
```

#### 3.4.2 数据删除

- SQL 的删除操作是指从基本表中删除元组，其句法如下：

```
DELETE FROM 基本表名
[WHERE 条件表达式]
```

- 其语义是从基本表中删除满足条件表达式的元组。删除语句实际上是 "SELECT * FROM 基本表名 [WHERE 条件表达式]" 和 DELETE 操作的结合，每找到一个元组，就把它删去。
- 应该注意，DELETE 语句**只能从一个基本表中删除元组**。WHERE 子句中条件可以嵌套，也可以是来自几个基本表的复合条件。
- 如果省略 WHERE 子句，`DELETE FROM 基本表名;` 则基本表中的所有元组被删除。

**例 3.26**

① 把课程名为 MATHS 的成绩从基本表 SC 中删除。

```
DELETE FROM SC
WHERE C# IN (SELECT C#
             FROM C
             WHERE CNAME='MATHS');
```

② 把 C4 课程中小于该课程平均成绩的成绩元组从基本表 SC 中删除。

```
DELETE FROM SC
WHERE C#='C4' AND SCORE<(SELECT AVG(SCORE)
                         FROM SC
                         WHERE C#='C4');
```

#### 3.4.3 数据修改

- 当需要修改基本表中元组的某些列值时，可以用 UPDATE 语句实现，其句法如下：

```
UPDATE 基本表名
SET 列名=值表达式[,列名=值表达式...]|ROW=(元组)
[WHERE 条件表达式]
```

- 其语义是：修改基本表中满足条件表达式的那些元组中的列值，需修改的列值在 SET 子句中指出。

**例 3.27**

① 把 C5 的课程名改为 DB。

```
UPDATE C
SET CNAME='DB'
WHERE C#='C5';
```

② 把女同学的成绩提高 10%。

```
UPDATE SC
SET SCORE=SCORE*1.1
WHERE S# IN (SELECT S#
             FROM S
             WHERE SEX='F');
```

③ 当 C4 课程的成绩低于该门课程平均成绩时，提高 5%。

```
UPDATE SC
SET SCORE=SCORE*1.05
WHERE C#='C4' AND SCORE<(SELECT AVG(SCORE)
                         FROM SC
                         WHERE C#='C4');
```

④ 在 C 中，把课程号为 C5 的元组修改为 (C5, DB, T3)。

```
UPDATE C
SET ROW=('C5','DB','T3')
WHERE C#='C5';
```

### 小试牛刀

学生关系　`S(S#,SNAME,AGE,SEX)`　　选课关系　`SC(S#,C#,SCORE)`

课程关系　`C(C#,CNAME,T#)`　　　　　教师关系　`T(T#,TNAME,TITLE)`

其中属性 S#,C#,T#,SNAME,AGE,SEX,SCORE,CNAME,TNAME,TITLE 的含义分别为学号，课程号，教师工号，姓名，年龄，性别，成绩，课程名，教师名和职称。

1. 在表 SC 中插入一个元组（S10，C2，90）。
2. 把低于 60 分的男同学的成绩提高 5%。
3. 在 S 表中删除所有女同学的信息。





## 3.5 SQL 的数据更新

### 视图

视图的三个要点：

1. **虚表**，是从一个或几个基本表（或视图）导出的表。
2. 只存放视图的定义，不存放视图对应的数据。
3. 基本表中的数据发生变化，从视图中查询出的数据也随之改变。

### 3.5.1 视图的创建和撤销

**1、视图的创建**

创建视图可用 "CREATE VIEW" 语句实现。其句法如下：

```
CREATE VIEW <视图名>(<列名序列>)
AS <SELECT 查询语句>
```

在对视图查询时，按视图的定义从基本表中将数据查出。

视图创建分 5 种：

1. 基于单个基本表的视图
2. 基于多个基本表的视图
3. 基于视图的视图
4. 基于表达式的视图
5. 分组视图

**(1) 基于单个基本表的视图**

[例] 建立男学生学号、姓名和年龄的视图。

```
CREATE VIEW M_S(S#,SNAME,Age)
AS
SELECT S#,SNAME,Age
FROM S
WHERE Sex='M';
```

此处，视图中的列名、顺序与 SELECT 子句中的列名、顺序一致，因此视图名后的列名可省略。

**(2) 基于多个基本表的视图**

例 3.27 对于教学数据库中基本表 S、SC、C，用户经常要用到 S#、SNAME、CNAME 和 SCORE 等列的数据，那么可用下列语句建立视图：

```
CREATE VIEW STUDENT_SCORE(S#,SNAME,CNAME,SCORE)
AS
SELECT S.S#,SNAME,CNAME,SCORE
FROM S,SC,C
WHERE S.S#=SC.S# AND SC.C#=C.C#;
```

**(3) 基于视图的视图**

[例] 建立成绩大于 80 的学生的学号、姓名、课程名和成绩。

```
CREATE VIEW STUDENT_SCORE2
AS
SELECT S#,SNAME,CNAME,SCORE
FROM STUDENT_SCORE
WHERE Score>80;
```

**(4) 基于表达式的视图**

[例] 定义一个反映学生出生年份的视图。

```
CREATE VIEW BT_S(S#,SNAME,Sbirth)
AS
SELECT S#,SNAME,2025-Age
FROM S;
```

**(5) 分组视图**

[例] 将学生的学号及他的平均成绩定义为一个视图，假设 SC 表中 "成绩" 列 Score 为数字型。

```
CREATE VIEW S_G(S#,Gavg)
AS
SELECT S#,AVG(Score)
FROM SC
GROUP BY S#;
```

**2、视图的撤销**

在视图不需要时，可以用 "DROP VIEW" 语句把其从系统中撤销。其句法如下：

```
DROP VIEW 视图名 [CASCADE|RESTRICT]
```

例 3.28 撤销 STUDENT_SCORE 视图，可用下列语句实现：

```
DROP VIEW STUDENT_SCORE;
```


### 3.5.2 视图的更新

- 在视图定义以后，对于**视图的查询（SELECT）操作**，与基本表一样，没有什么区别。但对于视图中元组的**更新操作**就不一样了。

**定义 3.1**　如果视图是从**单个基本表**只使用**选择、投影**操作导出的，并且包含了基本表的**主键**，那么这样的视图称为 "**行列子集视图**"，并且可以被执行更新操作。允许用户更新的视图在定义时必须加上"WITH CHECK OPTION" 短语。

**[例] ① 如果定义了一个有关男学生的视图：**

```
CREATE VIEW S_MALE
AS SELECT S#,SNAME,AGE
     FROM S
     WHERE SEX='M';
```

这个视图是从单个关系只使用选择和投影导出的，并且包含键 S#，因此加上 WITH CHECK OPTION 语句后是可更新的。例如，执行插入操作：

```
INSERT INTO S_MALE
     VALUES('S28','WU',18);
```

系统自动会把它转变成下列语句：

```
INSERT INTO S
     VALUES('S28','WU',18,'M');
```

**[例] ② 设有一个视图定义**

```
CREATE VIEW SUDENT_SCORE
AS SELECT S.S#,SNAME,CNAME,SCORE
     FROM S,SC,C
     WHERE S.S#=SC.S# AND SC.C#=C.C#;
```

这个视图定义是基于三个基本表联接而成的，所以这个视图的更新是不允许的。

**③ 设有一个视图定义，包含每个学生选修课程（成绩为非空）的门数和平均成绩：**

```
CREATE VIEW S_SCORE(S#,C_NUM,AVG_SCORE)
AS SELECT S#,COUNT(C#),AVG(SCORE)
     FROM SC
     WHERE SCORE IS NOT NULL
     GROUP BY S#;
```

视图 S_SCORE 虽然是从单个基本表导出，但导出时使用了**分组和聚集操作**，因此也是不能更新的。

#### 视图的优点

视图是用户一级的数据观点，由于有了视图，使数据库系统具有下列优点：

1. **视图提供了逻辑数据独立性。**
2. **简化了用户观点。** 数据库的全部结构是复杂的，并有多种联系。
3. **数据的安全保护功能。**

### 小试牛刀

学生关系　`S(S#,SNAME,AGE,SEX)`　　选课关系　`SC(S#,C#,SCORE)`

课程关系　`C(C#,CNAME,T#)`　　　　　教师关系　`T(T#,TNAME,TITLE)`

其中属性 S#,C#,T#,SNAME,AGE,SEX,SCORE,CNAME,TNAME,TITLE 的含义分别为学号，课程号，教师工号，姓名，年龄，性别，成绩，课程名，教师名和职称。

1. 建立一个视图 Student_view，视图包括学生的学号、姓名和平均成绩。