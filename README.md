# makedata.h

一个面向竞赛出题的数据生成头文件，内含随机数、输入输出、图结构等常用工具。本文档按模块列出主要接口，帮助快速查找可用函数。

## 快速上手
- 直接包含 `#include "makedata.h"`（文件位于 `include/` 目录）。
- 工具函数分布在全局命名空间、`MD` 与 `IO` 命名空间中。
- 程序启动时会自动调用 `MD::Srand()`，种子来源于 `high_resolution_clock`；如需复现，请在 `main` 中手动设置种子。

## 全局辅助函数
| 接口 | 说明 |
| --- | --- |
| `template<class... T> auto Max(T... values)` | 返回参数中的最大值。 |
| `template<class... T> auto Min(T... values)` | 返回参数中的最小值。 |
| `template<class T> void Swap(T &a, T &b)` | 交换两个变量。 |
| `template<class T> T Abs(T x)` | 绝对值。 |
| `std::pair<int,int> UnorderedPair(int a, int b)` | 构造无序对 `(min,max)`。 |
| `std::pair<int,int> EdgePair(int u, int v, bool link=1)` | 根据 `link`（1 表无向）生成边端点顺序。 |
| `long long EdgeNumber(int n, bool link)` | 返回无向/有向图最大边数。 |
| `long long EdgeNumber(const Graph &g)` | 同上，接受图对象。 |

## 命名空间 `IO`
- 可见字符与浮点精度由全局变量控制：`IO::spacebar_can_see`（是否读入空格）、`IO::double_len`（`double` 输出位数）。

| 接口 | 说明 |
| --- | --- |
| `template<class... Args> void Read(Args&... args)` | 读取多个变量，支持整型、浮点、字符、字符串与 `IO::Number`。 |
| `template<class... Args> void Write(const Args&... args)` | 逐个输出参数，参数之间不自动添加空格。 |
| `template<class... Args> void Writeln(const Args&... args)` | 输出参数并在末尾换行。 |
| `void Writeln()` | 仅输出换行。 |
| `template<class... Args> [[noreturn]] void WriteExit(const Args&... args)` | 输出后立即结束程序。 |
| `template<class T> void WriteArray(const T *arr, int n, char sep=' ')` | 输出 `arr[1..n]`，元素以 `sep` 分隔，末尾换行。 |
| `template<class F> void WriteArrayByFunction(int n, F MakeValue, char sep=' ')` | 调用 `MakeValue()` 生成并输出 `n` 个元素。 |

## 命名空间 `MD`
### 随机数与辅助工具
| 接口 | 说明 |
| --- | --- |
| `void Srand(unsigned long long seed = ...)` | 设置随机种子。 |
| `unsigned long long Random()` | 返回 `uint64_t` 随机值。 |
| `template<class T> T Random(T l, T r)` | 均匀返回闭区间 `[l,r]` 内整数，`l<=r`。非法区间会触发报错。 |
| `template<class T> T Random(T n)` | 返回 `[0,n)` 内随机整数。 |
| `char RandomChar(const char s[], int len=-1)` | 从字符数组中随机取字符。 |
| `template<class It> void RandomShuffle(It first, It last)` | Fisher–Yates 洗牌。 |
| `template<class T> void MakeRange(T &l, T &r, T L, T R)` | 在 `[L,R]` 内生成随机区间，可能退化为点。 |
| `template<int L,int R> struct RandomC` / `template<long long L,long long R> struct RandomLLC` | 仿函数，调用即返回固定区间随机数。 |
| `template<class F> void GenerateArray(int *arr, int n, F MakeValue)` | 通过回调生成 `arr[1..n]`。 |

### 诊断信息
- `MD::detail::ReportFatal(func, message, diagnostics)`：输出上下文并退出程序，用于参数非法等严重错误。
- `MD::detail::LogError(func, message, diagnostics)`：输出警告但不中断。

### 数论工具（节选）
| 接口 | 说明 |
| --- | --- |
| `bool MD::MillerRabin::IsPrime(long long x)` | Miller–Rabin 素性测试。 |
| `long long MD::MillerRabin::Pow(long long a,long long b,long long mod)` | 模幂运算。 |
| `std::vector<int> MD::Prime::GetPrime(int n)` | 线性筛求不超过 `n` 的质数。 |
| `long long MD::Prime::GetPhi(long long n)` | 欧拉函数。 |
| `long long MD::Prime::GetMu(long long n)` | 莫比乌斯函数。 |

## `Graph` 类
```cpp
Graph::Graph();
Graph::Graph(int n, bool link);
```
- `link = 1` 表示无向图；`0` 表示有向图。
- 顶点编号从 `1` 开始。

| 成员函数 | 说明 |
| --- | --- |
| `int Size() const` | 返回点数。 |
| `int Edge() const` | 返回边数（无向图按 1 条计）。 |
| `bool IsSameEdge() const` | 检测是否存在重边。 |
| `void AddEdge(int u, int v)` | 添加一条边；无向图自动补反向边。 |
| `void Clean()` | 清空所有点和边。 |
| `void ReShuffer(int keep_root = 0)` | 随机重排点编号，`keep_root` 保留指定编号。 |
| `void Write()` | 随机顺序输出每条边。 |
| `template<class F> void Write(F MakeValue)` | 输出边并附加 `MakeValue()` 生成的权值。 |
| `void Merge(const Graph &other, int add_edge=0, int l=-1, int r=-1)` | 合并图并可额外连 `add_edge` 条跨图边，目标范围 `[l,r]`（默认整个子图）。 |
| `void ErrorWrite()` | 将图结构打印到标准错误，便于调试。 |

## 图与树生成器
| 接口 | 说明 |
| --- | --- |
| `Graph MakeSimpleTree(int n, int kind, bool link=1)` | 构造 `n` 节点的特定形态树。`kind` 详见下表。 |
| `Graph MixTree(int n, bool link=1, int div=3)` | 通过多种模板合成大规模树。`div` 控制主干分块大小。 |
| `Graph GraphAddEdge(const Graph &g, int add_edge)` | 基于 `g` 返回新增 `add_edge` 条不重复边后的新图。 |
| `Graph MakeSimpleGraph(int n, int m, int kind, bool link=1)` | 在保持连通的前提下构造 `m` 条边。`kind` 详见下表。 |
| `Graph MixGraphConnect(int n, int m, bool link=1, int div=4)` | 生成连通图。 |
| `Graph MixGraph(int n, int m, bool link=1, int connect_num=-1)` | 生成包含若干连通块的图。 |
| `Graph MakeDAG(int n, int m)` | 构造具有随机拓扑层次的有向无环图。 |

### `MakeSimpleTree` 的 `kind` 类型

常量 `TREE_KIND = 6`，意味着合法取值为 `0` 到 `6`。不同取值对应的树骨架如下表所示：

| `kind` | 结构说明 |
| --- | --- |
| `0` | **随机父节点树**：对每个 `i (2..n)` 随机选取小于 `i` 的父节点。 |
| `1` | **单链**：边始终连接 `i-1 → i`，形成一条长链。 |
| `2` | **星型**：所有节点直接连接到根 `1`。 |
| `3` | **近似完全二叉树**：父节点取 `i >> 1`。 |
| `4` | **小核心扩展**：先随机确定 2~10 个节点连成星型，再让其余节点随机挂到该核心的任意节点。 |
| `5` | **大核心扩展**：核心规模约为 `n/3`~`2n/3`，其余节点随机挂接到核心，生成更“扁平”的树。 |
| `6` | **折返链**：节点默认连向前一个节点，但奇数编号会回连到 `i-2`，制造锯齿状长链。 |

### `MakeSimpleGraph` 的 `kind` 类型

常量 `GRAPH_KIND = 3`，合法取值为 `0` 到 `3`：

| `kind` | 骨架 | 额外处理 |
| --- | --- | --- |
| `0` | 调用 `MixTree` 生成随机树。 | 再使用 `GraphAddEdge` 补齐 `m-(n-1)` 条随机边。 |
| `1` | 构造 Hamilton 环：`1-2-...-n-1`。 | 环内已有 `n` 条边，剩余 `m-n` 条用 `GraphAddEdge` 补足。若 `m<n` 会输出警告并返回空图。 |
| `2` | 以 `kind=1` 的 `MakeSimpleTree` 单链为生成树。 | 对链调用 `GraphAddEdge` 补齐边，适合线性主干的连通图。 |
| `3` | 以 `kind=2` 的 `MakeSimpleTree` 星型为生成树。 | 同样通过 `GraphAddEdge` 加边，模拟高度中心化的图。 |

### 其他生成器参数提示

- `MixTree(n, link, div)`：`div` 决定初始主干拆分份数，数值越大越倾向生成多分支的矮树。
- `MixGraphConnect(n, m, link, div)`：当 `n≥15` 且 `m` 较大时，会把节点划分成三块主簇，并分别生成链、星型、随机图骨架；`div` 控制各簇规模。
- `MixGraph(n, m, link, connect_num)`：`connect_num` 设为 `-1` 时将随机决定连通块数量，并自动分配节点与边预算。

## 默认生成器 `generator.cpp`
- 提供 `Make(int testid, int dataid)` 入口，自行填充生成逻辑。
- 宏 `WRITET` 控制是否多组数据；`T` 为测组数量，若 `WRITET == 0` 则应设为 `1`。

## Bat 脚本
| 文件 | 作用 |
| --- | --- |
| `compile.bat` | 编译 `std.cpp` 与 `generator.cpp`。 |
| `make.bat` | 输入区间 `[left,right]`，批量调用 `generator.exe` 与 `std.exe` 生成 `i.in/.out`，结果存于 `data/` 目录，并备份使用的 `generator.cpp`。

以上列表涵盖库内常用接口；更多宏定义与实现细节请查阅 `include/makedata.h`。
