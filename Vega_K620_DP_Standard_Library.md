# Vega_K620_DP_Standard_Library

## c++14

### 备忘录（DP 建模流程、题型速查、优化决策树与避坑指南）

#### 1. 动态规划三大前提与标准五步建模法
- **三大前提**：**最优子结构**（全局最优包含局部最优）、**无后效性**（一旦某阶段状态确定，后续演变与如何到达该状态的历史路径无关；若有后效性则增设状态维度或用高斯消元）、**重叠子问题**（去重记忆化才有意义）。
- **标准五步建模流程**：
  1. **明确状态含义**：最关键一步，常见「**前缀型** `dp[i]`（只考虑前 `i` 个元素的最优/方案数）」与「**结尾型** `dp[i]`（钦定选第 `i` 个元素且以 `i` 结尾的最优值，适合子段/子序列）」。若约束不足以消除后效性，把约束塞进状态维（如 `0/1` 选不选、余数、前驱状态、连通性）。
  2. **推导状态转移**：按「**最后一步怎么来的**」做集合不重不漏划分（求最值允许集合重叠，**求方案数严禁重叠**）。
  3. **确定边界与极值初始化**：合法起点赋初值（计数常设 `dp[0] = 1`，最值常设 `dp[0] = 0`）；**不可达状态**必须设为 `-\infty`（求最大）或 `+\infty`（求最小），严禁与 `0` 混淆。
  4. **确定拓扑计算顺序**：保证算 `dp[u]` 时其依赖的所有前驱状态已算完（线性看下标正倒序、区间按长度 `len` 从小到大、树按后序遍历、状压按 `mask` 从小到大、DAG 按拓扑序）。
  5. **提取最终答案**：区分答案在终点 `dp[n]` 还是全局极值 $\max_{1 \le i \le n} dp[i]$。

#### 2. 快速识别 DP 题型特征表

| 题面信号 / 数据规模 | 优先考虑模型 | 核心检查点 |
| :--- | :--- | :--- |
| 序列选子段 / 子序列 / 相邻约束，$n \le 10^6$ | **线性 DP / 状态机 DP** | 结尾型还是前缀型？有几个互斥状态？ |
| 给定容量/代价上限，选物品求最值/方案数 | **背包 DP** | 01(倒序) / 完全(正序) / 分组(外容内组)？容量大但价值小则**交换下标与值** |
| 相邻合并 / 两端消除 / 括号回文，$n \le 500$ | **区间 DP** | 枚举长度 `len`，环形题**破环成链复制两倍** |
| 树结构选点 / 连通块 / 路径统计 / 全根答案 | **树形 DP / 换根 / 树上背包** | 树上背包卡上下界到 $O(nm)$；全点作根用二次扫描换根；多询问少关键点用**虚树** |
| 某维规模极小（$n \le 20$ 或网格窄边 $m \le 12$） | **状压 DP / 轮廓线 / 插头 DP** | 集合用二进制，子集枚举 $O(3^n)$；网格连通回路用三/四进制插头 |
| 统计 $[L, R]$ 内满足数位性质的整数个数，$R \le 10^{18}$ | **数位 DP** | 前缀差分 `solve(R) - solve(L-1)`，DFS 四参 `(pos, state, lead, limit)` |
| 求随机过程概率 / 期望步数 / 期望总收益 | **概率与期望 DP** | **正推概率、逆推期望**；善用**期望线性性**拆贡献；有环图列方程高斯消元 |
| 树上点权动态修改 + 反复查询树形 DP | **动态 DP (DDP)** | 重链剖分分离轻儿子 `g[u]` + 线段树维护 `(max, +)` 广义矩阵积 |

#### 3. 复杂度优化决策树（当朴素转移 $O(n^2)$ 超时时）

```text
朴素转移 dp[i] = opt_{j < i} { dp[j] + w(j, i) } 超时？
├── w(j, i) 只与 i 有关且 j 范围是滑动窗口 [L(i), R(i)]（端点单调） ──► 单调队列优化 O(n)
├── w(j, i) 拆开后无交叉乘积项，但 j 受偏序/区间限制 (如 a[j] < a[i]) ──► 树状数组 / 线段树 / CDQ 分治 O(n log n)
├── w(j, i) 含交叉乘积项 A(i) * B(j)：
│     ├── B(j) 单调 且 A(i) 单调 ────────────────────────────────────► 单调队列维护凸壳 O(n)
│     ├── B(j) 单调 但 A(i) 不单调 ──────────────────────────────────► 单调栈凸壳上二分 O(n log n)
│     └── B(j) 不单调（或懒得推凸包方向） ───────────────────────────► 李超线段树 O(n log V) / CDQ 分治凸包
├── w(l, r) 满足四边形不等式 w(a,c)+w(b,d) <= w(a,d)+w(b,c)（交叉 <= 包含）：
│     ├── 二维区间合并 dp[l][r] ─────────────────────────────────────► 记录最优分割点 opt[l][r] 缩界 O(n^2)
│     ├── 分层转移 dp[k][i] = min(dp[k-1][j] + w(j+1, i)) ───────────► 分治优化 solve(l,r,optL,optR) O(kn log n)
│     └── 同层转移 dp[i] = min_{j<i}(dp[j] + w(j, i)) ───────────────► 二分队列（三元组单调队列） O(n log n)
└── 线性齐次常系数递推且 n 达 10^18 / 图上固定步数路径最值 ──────────► 矩阵快速幂 / 倍增优化 O(m^3 log n)
```

#### 4. 赛场五大调试技巧与六大高频陷阱
- **调试五步法**：① $n \le 8$ 写指数暴力对拍（尤其检出初始化与边界漏算）；② 打印小规模 `dp[i][j]` 二维表肉眼核对前 3 行；③ 遇到决策单调性不确定直接打表观察 `opt[i]` 是否单调不降；④ 极值检查：全负数样例、容量装不满样例、$n=1$ 退化样例；⑤ 空间检查：`sizeof(dp) >> 20` 输出 MB 数防 MLE。
- **六大高频陷阱**：
  1. **负无穷不够小或加减溢出**：`long long` 场景下 `0x3f3f3f3f` 仅 $10^9$ 必错！应设 `const ll INF = 4e18;`（既大于 $10^{18}$ 又保证 `INF + INF` 不爆 `long long`），转移前最好先判 `if (dp[prev] <= -INF / 2) continue;`。
  2. **滚动数组污染当前层**：0/1 背包与树上背包必须**倒序**（或开 `tmp` 备份数组后再拷回，树上背包强烈推荐 `tmp` 备份法，彻底杜绝 `k=0` 自加污染！）。
  3. **斜率优化乘法爆 `long long`**：交叉相乘判凸壳时 $(\Delta y_1)(\Delta x_2)$ 极易超 $9 \times 10^{18}$，务必强转 `(__int128)` 或 `long double`。
  4. **取模减法出负数**：容斥或前缀和差分时 `(a - b + MOD) % MOD`，连乘务必 `1LL * a * b % MOD`。
  5. **数位 DP 记忆化误复用**：只有当 `dp[pos][state]` 的含义**完全独立于当前询问上界 `x` 与题目输入参数**时，多组询问才能全局只 `memset(dp, -1)` 一次！
  6. **CDQ 分治优化 DP 的递归顺序**：必须严格按照 **「先递归左半 $\to$ 排序处理左对右转移 $\to$ 恢复原下标序 $\to$ 再递归右半」**（绝不能像纯计数偏序那样先递归左右再合并！）。

---

## Linear DP 线性 DP

> **概念与特征**：状态沿线性维度（下标 $i$）单向推进，仅依赖前缀历史（如 $i-1, i-2$ 或某段 $j < i$）。依赖无环、拓扑序天然就是 $i = 1 \dots n$，实现最稳、也是几乎所有高阶优化 DP 的母体。
> **核心做题技巧**：
> 1. **前缀型 vs 结尾型选择**：若题目限制「相邻元素关系 / 连续子段 / 子序列」，优先设 **结尾型** `dp[i]`（强制选 `a[i]`），转移条件清晰，最后答案取 $\max_i dp[i]$；若求前 $i$ 项整体划分/选法，设 **前缀型** `dp[i]`。
> 2. **状态机拆解复杂约束**：遇到「不能连续选超过 $k$ 个」「冷冻期」「买卖股票持仓」「奇偶位置交替」等局部历史约束，直接加一维小状态 `dp[i][s]`（$s \in [0, S)$），画出状态转移有向图照图写代码，绝不漏情况。
> 3. **滚动数组降维**：当 `dp[i][...]` 仅依赖 `dp[i-1][...]` 时，第一维改为 `[2]` 用 `i & 1` 与 `(i - 1) & 1` 交替，每次算 `cur = i & 1` 前**务必先清空 `dp[cur]`**！

### climbing_stairs 爬楼梯/斐波那契型线性计数
- **复杂度**：时间 $O(nk)$（一般 $O(n|S|)$，矩阵快速幂 $O(|S|^3 \log n)$），空间 $O(n)$（滚动可降为 $O(k)$）。
- **模型特征**：每次可走步长集合 $S$（如 $\{1, 2\}$），求到达第 $n$ 级的方案数（计顺序排列数，区别于完全背包求组合数：此处**外层枚举位置 $i$，内层枚举步长**）。
- **状态与转移**：`dp[i]` 表示到达位置 $i$ 的方案数，$dp[i] = \sum_{s \in S, i \ge s} dp[i - s]$，边界 `dp[0] = 1`。当仅依赖固定前几项时可 $O(1)$ 空间滚动；若 $n \le 10^{18}$ 套矩阵快速幂 $O(|S|^3 \log n)$。
- **代表母题**：CF474D (Flowers)、CF431C (k-Tree：加一维 0/1 记录是否出现过 $\ge d$ 的边)、CF189A、CF1105C (按模 3 余数线性递推)。

```cpp
// 以 CF431C (k-Tree) 为代表：边权 1..k，路径总和为 n 且至少含一条边权 >= d 的方案数
const int MOD = 1e9 + 7;
int solve_ktree(int n, int k, int d) {
    // dp[i][0]: 总和为 i 且所有边 < d；dp[i][1]: 总和为 i 且至少有一条边 >= d
    vector<array<int, 2>> dp(n + 1, {0, 0});
    dp[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int step = 1; step <= min(i, k); step++) {
            if (step < d) {
                dp[i][0] = (dp[i][0] + dp[i - step][0]) % MOD;
                dp[i][1] = (dp[i][1] + dp[i - step][1]) % MOD;
            } else {
                dp[i][1] = ((dp[i][1] + dp[i - step][0]) % MOD + dp[i - step][1]) % MOD;
            }
        }
    }
    return dp[n][1];
}
```

### house_robber_fsm 打家劫舍/相邻限制与有限状态机 DP
- **复杂度**：时间 $O(n)$（$S$ 状态机 $O(nS)$），空间 $O(1)$（通用 $O(S)$）。
- **模型特征**：元素选择存在互斥或状态切换规则（如相邻不能同选、选 $x$ 删 $x \pm 1$、多动作切换休息）。
- **技巧**：遇到值域冲突（如 CF455A 选 `x` 禁 `x-1, x+1`），先开桶统计 `cnt[x] * x` 转化为下标相邻禁选！
- **状态与转移**：
  - 一维精简版：$dp[i] = \max(dp[i - 1], dp[i - 2] + a_i)$，`dp[0] = 0, dp[1] = max(0LL, a[1])`（允许不选时注意负数取 0）。
  - 有限状态机通用版：`dp[i][0]` 第 $i$ 项不选，`dp[i][1]` 第 $i$ 项选，不可达初值赋 `-INF`。
- **代表母题**：CF455A (Boredom)、CF698A (Vacations 三状态机)、CF1418C (Mortal Kombat Tower 先后手轮流状态机)、CF607A。

```cpp
using ll = long long;
const ll INF = 4e18;

// 通用状态机写法（可扩展至任意 k 种动作状态）
ll house_robber_fsm(const vector<ll>& a) { // a 为 1-indexed, 大小 n+1
    int n = (int)a.size() - 1;
    ll f0 = 0, f1 = -INF; // f0: 上一个不选, f1: 上一个选
    for (int i = 1; i <= n; i++) {
        ll nf0 = max(f0, f1);
        ll nf1 = f0 + a[i];
        f0 = nf0; f1 = nf1;
    }
    return max(f0, f1);
}
```

### max_subarray_kadane 最大子段和（Kadane 算法与环形扩展）
- **复杂度**：时间 $O(n)$，空间 $O(1)$。
- **模型特征**：在序列中选**非空连续子数组**最大化权值和（$O(n)$ 时间，$O(1)$ 空间）。
- **状态与技巧**：
  - `cur` 维护以 $i$ 结尾的最大非空子段和：$cur = \max(a_i, cur + a_i)$，全局答案 $ans = \max(ans, cur)$。
  - **常见变形**：① **环形数组最大非空子段和** = $\max(\text{普通最大子段和},\ \text{总和 } S - \text{普通最小子段和})$（特判全负数时 $S - \min\_sub = 0$ 空集非法，直接返回普通最大子段和）；② **翻转/修改一次某区间最大化总和**（如 CF327A / CF1373D）：把翻转增量 $\Delta_i$ 算出来，答案即「原总和 + $\Delta$ 数组的最大子段和」！
- **代表母题**：CF327A (Flipping Game)、CF1373D (偶数位翻转增量配对求最大子段和)、CF1285B、CF1359D (枚举子段最大值卡界 + Kadane)、CF1899C。

```cpp
// 1. 标准非空最大子段和 O(n)
ll kadane_max_subarray(const vector<ll>& a) { // 1-indexed
    ll cur = 0, ans = -INF;
    for (size_t i = 1; i < a.size(); i++) {
        cur = max(a[i], cur + a[i]);
        ans = max(ans, cur);
    }
    return ans;
}

// 2. 环形非空最大子段和 O(n)
ll circular_max_subarray(const vector<ll>& a) { // 1-indexed
    ll sum = 0, cur_max = 0, ans_max = -INF, cur_min = 0, ans_min = INF;
    for (size_t i = 1; i < a.size(); i++) {
        sum += a[i];
        cur_max = max(a[i], cur_max + a[i]); ans_max = max(ans_max, cur_max);
        cur_min = min(a[i], cur_min + a[i]); ans_min = min(ans_min, cur_min);
    }
    return ans_max < 0 ? ans_max : max(ans_max, sum - ans_min); // 全负时防空集
}
```

### lis 最长上升子序列（朴素/二分优化/方案还原/Dilworth 定理）
- **复杂度**：时间 $O(n \log n)$（朴素 $O(n^2)$），空间 $O(n)$。
- **核心原理与技巧**：
  - 贪心 + 二分 $O(n \log n)$：维护单调数组 `d[1..len]`，其中 `d[k]` 表示**长度为 $k$ 的上升子序列的最小结尾元素**。
  - **严格 vs 非严格口诀**：
    - **严格上升 ($<$)**：用 `lower_bound`（找第一个 $\ge x$ 替换）；
    - **最长不下降 ($\le$)**：用 `upper_bound`（找第一个 $> x$ 替换）；
    - **严格下降 / 不上升**：将原数组取负号 `-a[i]` 直接复用上面两行，零出错率！
  - **Dilworth 定理（必考结论，洛谷 P1020 导弹拦截）**：将序列划分为最少个数的**不上升**子序列，所需最少个数**严格等于**该序列的**最长严格上升**子序列长度（反之亦然：最少严格上升划分数 = 最长不上升长度）。
  - **最少修改使严格递增（洛谷 P2501 数字序列）**：要求 $a_i > a_{i-1}$，令 $b_i = a_i - i$，问题等价于使 $b_i \ge b_{i-1}$（非严格不降）！保留元素最多即为 `b` 的最长不下降子序列长度。
- **代表母题**：洛谷 P1020 (导弹拦截)、P1091 (合唱队形：正反两遍 LIS)、P2782 (友好城市：一维排序后另一维求 LIS)、P2501、CF977F (值连续差 1 的 LIS 用 `map` $O(n \log n)$ 直接递推)。

```cpp
// O(n log n) 求严格 LIS 长度并还原一组具体下标序列 (1-indexed 输入)
vector<int> lis_with_path(const vector<int>& a) {
    int n = (int)a.size() - 1;
    vector<int> d(n + 1), pos(n + 1), pre(n + 1, 0);
    int len = 0;
    for (int i = 1; i <= n; i++) {
        // 严格上升用 lower_bound；若改为最长不下降(<=)，仅需把 lower_bound 换成 upper_bound
        int k = lower_bound(d.begin() + 1, d.begin() + len + 1, a[i]) - d.begin();
        d[k] = a[i];
        pos[k] = i;
        pre[i] = (k == 1 ? 0 : pos[k - 1]);
        if (k == len + 1) len++;
    }
    vector<int> seq;
    for (int u = pos[len]; u; u = pre[u]) seq.push_back(a[u]);
    reverse(seq.begin(), seq.end());
    return seq; // seq.size() 即为 LIS 长度
}
```

### dual_sequence_dp 双序列线性 DP（LCS/子串匹配滚动优化）
- **复杂度**：时间 $O(nmK)$（标准 LCS 为 $O(nm)$），空间 $O(mK)$（LCS 滚动 $O(\min(n, m))$）。
- **模型特征**：两个字符串/序列 $A_{1..n}, B_{1..m}$ 上的匹配计数或最值（如 LCS、编辑距离、划分 $k$ 段子串匹配 P2679）。
- **做题技巧**：① 当两个序列之一是**排列**（元素互异）时，LCS 可将 $A$ 的值映射为下标位置，转化为 $B$ 的 **LIS** 在 $O(n \log n)$ 求解！② 多维双序列 DP（如 P2679 `dp[i][j][k][0/1]`：$A$ 前 $i$ 匹配 $B$ 前 $j$ 分成 $k$ 段且当前末尾是否接续上一段）第一维必用 `i & 1` 滚动防爆内存。
- **代表母题**：洛谷 P2679 (子串)、CF118D (Caesar's Legions)。

```cpp
// 洛谷 P2679 [NOIP2015] 子串：从 A(长 n) 中取 k 个不重叠非空子串拼出 B(长 m) 的方案数
int count_substring_partitions(const string& A, const string& B, int K) {
    const int MOD = 1e9 + 7;
    int n = A.size(), m = B.size();
    // f[j][t]: A 当前前缀匹配 B 前 j 个字符、用了 t 段(任意结尾)的总方案；g[j][t]: 钦定选 A[i] 结尾的方案
    vector<vector<int>> f(m + 1, vector<int>(K + 1, 0)), g(m + 1, vector<int>(K + 1, 0));
    f[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = min(i, m); j >= 1; j--) { // 倒序省去滚动数组拷贝！
            for (int t = min(j, K); t >= 1; t--) {
                if (A[i - 1] == B[j - 1])
                    g[j][t] = (f[j - 1][t - 1] + g[j - 1][t]) % MOD; // 新开一段 or 接上一段
                else
                    g[j][t] = 0;
                f[j][t] = (f[j][t] + g[j][t]) % MOD;
            }
        }
    }
    return f[m][K];
}
```

---

## Knapsack DP 背包 DP

> **概念与特征**：给定有限资源（容量 $C$），对若干带有代价 $w_i$ 与收益 $v_i$ 的物品做选择以求极值或方案数。
> **核心做题技巧（必背法则）**：
> 1. **初始化决定「至多装 $C$」还是「恰好装满 $C$」**：
>    - 求最大价值且要求**容量至多为 $C$**：`dp[0..C] = 0`，最终答案 `dp[C]`；
>    - 求最大价值且要求**恰好装满容量 $C$**：`dp[0] = 0`，其余 `dp[1..C] = -INF`（求最小代价则 `dp[0] = 0`，其余 `+INF`）；
>    - 求恰好装满方案数：`dp[0] = 1`，其余 `0`。
> 2. **循环顺序口诀**：
>    - **0/1 背包**：外物品、内容量**倒序**（防同一物品被选多次）；
>    - **完全背包**：外物品、内容量**正序**（允许复用当前物品）；
>    - **完全背包计数**：**外物品内容量**求的是**组合数**（不计顺序，如凑硬币面额）；**外容量内物品**求的是**排列数**（计顺序，即爬楼梯）！
>    - **分组背包**：**外组 $\to$ 中容量倒序 $\to$ 内枚举组内物品**（中内层绝不能颠倒，否则同组会选多个！）。
> 3. **超大背包交换维度**：若容量 $C \le 10^9$ 但总价值 $\sum v_i \le 10^5$，改设 `dp[val]` 表示**凑出价值 `val` 所需的最小重量**，最后倒序找最大满足 `dp[val] <= C` 的 `val`！
> 4. **负数重量偏移技巧**（如 CF366C Dima and Salad：$\sum a_i / \sum b_i = k \iff \sum (a_i - k b_i) = 0$）：可能出现负体积时，加上偏移量 `OFFSET` 平移下标，且**正体积倒序枚举、负体积正序枚举**！

### knapsack_01_complete 0/1 背包与完全背包（含恰好装满判定）
- **复杂度**：时间 $O(nC)$，空间 $O(C)$。
- **代表母题**：洛谷 P1048 (采药)、P1060、P5020 (货币系统：排序后完全背包筛除可被表出的冗余面额)、CF366C (移项转化 + 正负体积 0/1 背包)、CF577B (抽屉原理 $n > m$ 必有解 + 模 $m$ 0/1 背包)。

```cpp
// 1. 0/1 背包 (至多装 C；若要求恰好装满则初始化 assign(C + 1, -INF), dp[0] = 0)
ll knapsack_01(int C, const vector<int>& w, const vector<ll>& v) { // 0-indexed 物品
    vector<ll> dp(C + 1, 0);
    for (size_t i = 0; i < w.size(); i++)
        for (int j = C; j >= w[i]; j--)
            dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
    return dp[C];
}

// 2. 完全背包 (每个物品可选无限次，正序枚举容量)
ll knapsack_complete(int C, const vector<int>& w, const vector<ll>& v) {
    vector<ll> dp(C + 1, 0);
    for (size_t i = 0; i < w.size(); i++)
        for (int j = w[i]; j <= C; j++)
            dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
    return dp[C];
}
```

### knapsack_bounded_binary 多重背包（二进制拆分通用版）
- **核心原理**：物品 $i$ 最多选 $k_i$ 件。将 $k_i$ 拆成 $1, 2, 4, \dots, 2^p, rest$（共 $\lceil \log_2(k_i+1) \rceil$ 捆），这几捆的 0/1 组合恰能不遗漏地表出 $[0, k_i]$ 内任意件数！转化为 0/1 背包。
- **复杂度**：时间 $O(C \sum \log k_i)$，空间 $O(C)$（常数极小、写法极短；若卡到极致需 $O(nC)$ 见第七章 `bounded_knapsack_monoqueue`；若求**多重背包方案数**不能用二进制拆分，需用**前缀和优化同余类转移** $O(nC)$）。
- **代表母题**：洛谷 P1776 (宝物筛选)、CF106C (Buns)。

```cpp
ll knapsack_bounded_binary(int C, const vector<int>& w, const vector<ll>& v, const vector<int>& cnt) {
    vector<ll> dp(C + 1, 0);
    for (size_t i = 0; i < w.size(); i++) {
        int rem = cnt[i];
        if (1LL * rem * w[i] >= C) { // 数量足够装满背包，直接退化为完全背包加速
            for (int j = w[i]; j <= C; j++) dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
            continue;
        }
        for (int p = 1; rem > 0; p <<= 1) {
            int take = min(p, rem);
            rem -= take;
            int nw = take * w[i];
            ll nv = take * v[i];
            for (int j = C; j >= nw; j--)
                dp[j] = max(dp[j], dp[j - nw] + nv);
        }
    }
    return dp[C];
}
```

### knapsack_grouped 分组背包与主附件依赖背包
- **复杂度**：时间 $O(C \sum |G_g|)$，空间 $O(C)$。
- **模型特征**：物品分为 $G$ 组，每组**至多选 1 件**。
- **做题技巧**：洛谷 P1064（金明的预算方案：每个主件至多 2 个附件）无需上树形背包，直接把每个主件及其附件拆成「只买主 / 主+附1 / 主+附2 / 主+附1+附2」最多 4 种互斥方案构成一组，跑一遍分组背包秒杀！洛谷 P5322（排兵布阵）把每个城堡上各玩家兵力排序后视为一组内的 $m$ 档物品，同样转化为分组背包。
- **代表母题**：洛谷 P1757 (通天之分组背包)、P1064 (金明的预算方案)、P5322 (排兵布阵)。

```cpp
// groups[g] 存储第 g 组的所有 (weight, value) 候选决策
ll knapsack_grouped(int C, const vector<vector<pair<int, ll>>>& groups) {
    vector<ll> dp(C + 1, 0);
    for (const auto& grp : groups) {
        for (int j = C; j >= 0; j--) {          // 必须先倒序枚举容量！
            ll best = dp[j];
            for (const auto& item : grp) {      // 再枚举组内互斥决策
                if (j >= item.first)
                    best = max(best, dp[j - item.first] + item.second);
            }
            dp[j] = best;
        }
    }
    return dp[C];
}
```

### knapsack_2d_count_path 二维费用背包、方案数与字典序最优方案还原
- **复杂度**：二维费用时间 $O(nC_1C_2)$、空间 $O(C_1C_2)$；方案还原时间 $O(nC)$、空间 $O(nC)$。
- **二维费用**：同时受重量 $C_1$ 和体积 $C_2$ 限制，开 `dp[C1+1][C2+1]`，0/1 背包两维同时倒序（如洛谷 P1855 榨取 kkksc03、CF730J Bottles 最小化倒水次数 = 最大化留在原瓶水量）。
- **求字典序最小的具体最优方案技巧**：把物品**从 $n$ 到 $1$ 倒序做 DP**，用 `bool choose[i][j]` 记录决策；回溯时从 $i = 1 \dots n$ 正序检查：若能选第 $i$ 个且达到最优（`dp[i][j] == dp[i+1][j-w[i]] + v[i]`），贪心必选第 $i$ 个，所得下标序列必为字典序最小！
- **代表母题**：洛谷 P1855、CF730J、CF543A (Writing Code：完全背包二维费用计数)。

```cpp
// 0/1 背包求最大价值并输出字典序最小的所选物品编号 (1-indexed 输入)
pair<ll, vector<int>> knapsack_lex_smallest_path(int n, int C, const vector<int>& w, const vector<ll>& v) {
    vector<vector<ll>> dp(n + 2, vector<ll>(C + 1, 0));
    for (int i = n; i >= 1; i--) { // 倒序 DP，方便正序贪心取最小字典序
        for (int j = 0; j <= C; j++) {
            dp[i][j] = dp[i + 1][j];
            if (j >= w[i]) dp[i][j] = max(dp[i][j], dp[i + 1][j - w[i]] + v[i]);
        }
    }
    vector<int> chosen;
    int cur = C;
    for (int i = 1; i <= n; i++) {
        if (cur >= w[i] && dp[i][cur] == dp[i + 1][cur - w[i]] + v[i]) {
            chosen.push_back(i);
            cur -= w[i];
        }
    }
    return {dp[1][C], chosen};
}
```

---

## Interval DP 区间 DP

> **概念与特征**：状态定义在子区间 $[l, r]$ 上，**以区间长度 `len = r - l + 1` 作为阶段从小到大递推**，大区间由内部若干小区间合并或两端缩进转移而来。复杂度通常为 $O(n^3)$（无枚举分割点则为 $O(n^2)$），常见数据范围 $n \le 500$。
> **核心做题技巧**：
> 1. **破环成链套路**：环形合并题（石子合并 P1880、能量项链 P1063）直接将原数组复制一份接在后面 `a[i + n] = a[i]`，在长度 $2n$ 链上对所有 `len <= n` 做普通区间 DP，最后答案取 $\max/\min_{1 \le i \le n} dp[i][i + n - 1]$！注意**能量项链**一个珠子有头尾两个标记，合并 `[l, k]` 与 `[k+1, r]` 的代价是 `head[l] * tail[k] * tail[r]`。
> 2. **三类标准转移形态**：
>    - **分割合并型**：$dp[l][r] = \min_{l \le k < r} \{ dp[l][k] + dp[k+1][r] \} + \text{cost}(l, r)$（石子合并、多边形三角剖分 CF1140D）；
>    - **两端缩进/中心扩散型**：仅由 $dp[l+1][r], dp[l][r-1], dp[l+1][r-1]$ 转移（回文子序列、矩阵行内两端取数 P1005、关路灯/收集小球 P2466 用 `dp[l][r][0/1]` 记录人最终停在左端 `l` 还是右端 `r`，**用费用提前计算思想把未来未收集点的损耗累加到当前步**！）；
>    - **涂色/消除混合型**：两端字符相同时 $s[l] == s[r]$ 可继承少刷一次（P4170 涂色：`dp[l][r] = min(dp[l+1][r], dp[l][r-1])`），再枚举分割点 $k$ 合并。

### stone_merging 石子合并与破环成链通用框架
- **复杂度**：时间 $O(n^3)$，空间 $O(n^2)$（最小合并可用四边形不等式优化至 $O(n^2)$，但**最大合并代价不满足四边形不等式**，不过最大合并必取两端 `max(dp[l+1][r], dp[l][r-1]) + sum(l, r)` 反而直接 $O(n^2)$！）。
- **代表母题**：洛谷 P1880 ([NOI1995] 石子合并)、P1063 (能量项链)、P3146 (248 G：合并相邻相同数字，值直接就是 `dp[l][r]`，不可完全合并记为 0)、CF1312E (Array Shrinking：先区间 DP 算哪些区间能缩成一个数，再一维线性 DP 求最少段数)。

```cpp
// 环形石子合并：同时求最小总代价与最大总代价 O(n^3)
pair<ll, ll> circular_stone_merge(int n, const vector<ll>& a) { // a 为 1-indexed, 大小 n+1
    int m = 2 * n;
    vector<ll> s(m + 1, 0);
    for (int i = 1; i <= m; i++) s[i] = s[i - 1] + a[(i - 1) % n + 1];

    vector<vector<ll>> f_min(m + 1, vector<ll>(m + 1, INF));
    vector<vector<ll>> f_max(m + 1, vector<ll>(m + 1, 0));
    for (int i = 1; i <= m; i++) f_min[i][i] = f_max[i][i] = 0;

    for (int len = 2; len <= n; len++) {             // 1. 枚举区间长度 (最多到 n)
        for (int l = 1; l + len - 1 <= m; l++) {     // 2. 枚举左端点
            int r = l + len - 1;
            ll cost = s[r] - s[l - 1];
            for (int k = l; k < r; k++) {            // 3. 枚举分割点
                f_min[l][r] = min(f_min[l][r], f_min[l][k] + f_min[k + 1][r] + cost);
                f_max[l][r] = max(f_max[l][r], f_max[l][k] + f_max[k + 1][r] + cost);
            }
        }
    }
    ll ans_min = INF, ans_max = 0;
    for (int i = 1; i <= n; i++) {
        ans_min = min(ans_min, f_min[i][i + n - 1]);
        ans_max = max(ans_max, f_max[i][i + n - 1]);
    }
    return {ans_min, ans_max};
}
```

### bracket_painting_zuma 括号匹配、区间涂色与消除模型
- **复杂度**：时间 $O(n^3)$，空间 $O(n^2)$。
- **三大经典子模型对比**：
  1. **最长合法括号子序列**：`s[l]` 不选转移自 `dp[l+1][r]`；或枚举右配对位置 $k \in [l+1, r]$ 满足 `match(s[l], s[k])`，转移 $2 + dp[l+1][k-1] + dp[k+1][r]$。
  2. **区间覆盖涂色（洛谷 P4170 / CF1132F Clear the String）**：每次将一段连续区间染成同色（或删去一段连续同色字符），求最少操作次数。当 `s[l] == s[r]` 时，首尾可在同一次底色操作中顺带完成，故 `dp[l][r] = min(dp[l+1][r], dp[l][r-1])`；否则枚举 $k$ 拼接 `dp[l][k] + dp[k+1][r]`。
  3. **回文子串消除（CF607B Zuma）**：每次可消去一个回文子串，剩余自动并拢。当 `a[l] == a[r]` 时，内部最后一次回文消除可顺带把外层 `a[l], a[r]` 一起消掉！注意特判 `len == 2` 时是 `1` 而非 `0`（`dp[l][r] = max(1, dp[l+1][r-1])`）！
- **代表母题**：洛谷 P4170 (涂色)、CF1132F、CF607B (Zuma)、洛谷 P4302 (字符串折叠)、CF1025D (Recovering BST：区间能否构成合法 BST，设 `L[l][r]` 表示 $[l, r]$ 能否接在 `r+1` 左子树、`R[l][r]` 能否接在 `l-1` 右子树，将 $O(n^4)$ 降为 $O(n^3)$)。

```cpp
// 模型 A：区间涂色 / 同色消除最少次数 (洛谷 P4170 / CF1132F) O(n^3)
int min_interval_paint(const string& s) { // 0-indexed
    int n = s.size();
    if (!n) return 0;
    vector<vector<int>> dp(n, vector<int>(n, 1e9));
    for (int i = 0; i < n; i++) dp[i][i] = 1;
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            if (s[l] == s[r]) {
                dp[l][r] = min(dp[l + 1][r], dp[l][r - 1]); // 首尾同底色顺带刷掉
            } else {
                for (int k = l; k < r; k++)
                    dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r]);
            }
        }
    }
    return dp[0][n - 1];
}

// 模型 B：回文消除最少次数 (CF607B Zuma) O(n^3)
int zuma_clear(const vector<int>& c) { // 0-indexed
    int n = c.size();
    if (!n) return 0;
    vector<vector<int>> dp(n, vector<int>(n, 1e9));
    for (int i = 0; i < n; i++) dp[i][i] = 1;
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            if (c[l] == c[r])
                dp[l][r] = (len == 2 ? 1 : dp[l + 1][r - 1]); // 内层最后一步顺带消除两端
            for (int k = l; k < r; k++)
                dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r]);
        }
    }
    return dp[0][n - 1];
}
```

---

## Tree DP 树形 DP

> **概念与特征**：在树（或森林、基环树、虚树）上按 **DFS 后序遍历（自底向上）** 汇总子树状态，或再配合一次 **前序遍历（自顶向下）** 传递父亲外部状态（换根）。
> **核心做题技巧**：
> 1. **森林转单树**：多棵树（如选课 P2014 无先修课的课程）直接建立**超级虚拟根 `0`**（代价为 `0`），连向所有无父节点，统一跑一次 `dfs(0)`，容量上限相应 `+1`。
> 2. **树上背包严格 $O(nm)$ 铁律**：合并子树 $v$ 到 $u$ 时，外层枚举已合并容量 `i = 0 .. min(m, sz[u])`，内层枚举当前子树容量 `j = 0 .. min(m - i, sz[v])`，写入临时数组 `tmp[i + j]`，**合并完再令 `sz[u] += sz[v]`**！因为任意点对 $(x, y)$ 仅在其 $\text{LCA}$ 处贡献一次转移，总复杂度严格等于 $\sum_{u} \sum_{v \in son(u)} \min(m, sz_{pre}) \cdot \min(m, sz_v) = O(n \cdot \min(n, m))$！若外层偷懒从 `m` 扫到 `0` 不卡 `sz[u]`，复杂度会退化为假的 $O(nm^2)$ 直接 TLE！
> 3. **边权统计贡献法**（如洛谷 P3177 树上染色、CF1060E）：要求所有选出点对的距离和时，**不要枚举点对**，直接转化为每条边 $(u, v)$ 两侧被选点数 $k$ 与 $K - k$ 的乘积贡献 $w \cdot [k(K-k) + (sz_v-k)(n-K-(sz_v-k))]$，放入树上背包转移！
> 4. **树形博弈/贪心逆向统计**（如题单精选 CF1153D Serval and Rooted Tree）：节点分 `max`/`min` 两类，填 $1..K$ 到 $K$ 个叶子求根最大可能值——设 `dp[u]` 表示使根达到第 $x$ 大至少需在 $u$ 子树中浪费/集中的叶子排名个数：`max` 节点取 $\min_{v} dp[v]$，`min` 节点取 $\sum_{v} dp[v]$，最终答案即 $K - dp[root] + 1$。

### tree_independent_set 基础树形 DP（最大权独立集/点覆盖/支配集）
- **复杂度**：时间 $O(n)$，空间 $O(n)$。
- **三大经典状态设计对比**：
  - **最大权独立集（不相邻选点，P1352 没有上司的舞会）**：`dp[u][0]` 不选 $u$，`dp[u][1]` 选 $u$。
  - **最小权点覆盖（每条边至少选一端）**：`dp[u][0] = sum(dp[v][1])`，`dp[u][1] = val[u] + sum(min(dp[v][0], dp[v][1]))`。
  - **最小权支配集（每个点要么自己被选，要么相邻点被选，P2458 / P4516 类）**：设三态——`0`: $u$ 自己选；`1`: $u$ 不选但已被某个儿子覆盖（至少一个儿子为 `0`，用最小差值 `inc = min(max(0, dp[v][0] - dp[v][1]))` 补齐防全选 `1`）；`2`: $u$ 不选且暂未被儿子覆盖（指望父亲覆盖，故儿子不能为 `2`）。
- **代表母题**：洛谷 P1352 (没有上司的舞会)、P1122 (最大子树和：`dp[u] = val[u] + sum(max(0LL, dp[v]))`)、P2585 (三色二叉树)、CF1153D。

```cpp
// 1. 树上最大权独立集 O(n)
const int MAXN_TIS = 200005;
ll val_tis[MAXN_TIS], dp_tis[MAXN_TIS][2]; // dp[u][0]: 不选 u, dp[u][1]: 选 u
vector<int> g_tis[MAXN_TIS];

void add_edge_tis(int u, int v) { g_tis[u].push_back(v); g_tis[v].push_back(u); }

void dfs_tis(int u, int fa) {
    dp_tis[u][0] = 0;
    dp_tis[u][1] = val_tis[u]; // 若点权可能为负且必须精确选/不选按题意调整
    for (int v : g_tis[u]) if (v != fa) {
        dfs_tis(v, u);
        dp_tis[u][0] += max(dp_tis[v][0], dp_tis[v][1]);
        dp_tis[u][1] += dp_tis[v][0];
    }
}
ll solve_tis(int root = 1) { dfs_tis(root, 0); return max(dp_tis[root][0], dp_tis[root][1]); }

// 2. 树上最小权支配集（三态模型：0-自选, 1-靠子覆盖, 2-靠父覆盖）O(n)
void dfs_dominating_set(int u, int fa, const vector<vector<int>>& g,
                        const vector<ll>& w, vector<array<ll, 3>>& dp) {
    dp[u][0] = w[u];
    dp[u][1] = 0;
    dp[u][2] = 0;
    ll extra = INF; // 若所有儿子都是 dp[v][1] < dp[v][0]，强制挑一个亏损最小的儿子变成自选(0)
    bool has_son = false;
    for (int v : g[u]) if (v != fa) {
        has_son = true;
        dfs_dominating_set(v, u, g, w, dp);
        dp[u][0] += min({dp[v][0], dp[v][1], dp[v][2]});
        ll best01 = min(dp[v][0], dp[v][1]);
        dp[u][1] += best01;
        extra = min(extra, dp[v][0] - best01); // 若曾有 dp[v][0] <= dp[v][1]，则 extra == 0
        dp[u][2] += best01; // u 指望父亲，则儿子 v 不能指望 u，故不能取 dp[v][2]
    }
    if (!has_son) dp[u][1] = INF;
    else dp[u][1] += extra;
    // 最终根的答案为 min(dp[root][0], dp[root][1])（根没有父亲，不能取状态 2）
}
```

### tree_knapsack 树上背包（上下界剪枝严格 O(nm) 模板）
- **复杂度**：时间 $O(n \cdot \min(n, m))$，空间 $O(nm)$。
- **核心优势**：使用 `tmp` 缓冲数组隔离转移，彻底避免原地滚动时 `j = 0` 重复叠加或遗漏，**时间复杂度严格 $O(n \cdot \min(n, m))$**。
- **扩展提示**：若每个节点体积不是 `1` 而是任意正整数 $w_u$，不仅可用子树体积和 `sz_w[u]` 卡界，更绝杀的做法是**按后序/前序 DFS 序展开为序列 DP**：在 `dfn` 序上选点 $u$ 转移到 `dfn + 1`，不选点 $u$ 直接跳过整棵子树转移到 `dfn + sz[u]`，复杂度直接降为严格 $O(nC)$（彻底消除枚举分割 $k$ 的循环）！
- **代表母题**：洛谷 P2014 (选课)、P1273 (有线电视网)、P3177 (树上染色)、P4516 ([JSOI2018] 潜入行动：树上背包 + 支配集四状态合并)、CF815C (Karen and Supermarket：选优惠券必须选父亲，`dp[u][k][0/1]` 严格 $O(n^2)$ 树上背包)。

```cpp
// 树形依赖背包（选子节点必须先选父节点，每点占 1 单位容量，虚拟根 0 占 1 容量，总选 m+1 个点）
int tk_n, tk_m; // 原有 n 个点，最多选 m 个（连同虚拟根 0 共选 M = m + 1 个）
vector<ll> tk_val;
vector<vector<int>> tk_g; // 父向子单向边
vector<int> tk_sz;
vector<vector<ll>> tk_dp;

void init_tree_knapsack(int n, int m) {
    tk_n = n; tk_m = m + 1;
    tk_val.assign(n + 1, 0);
    tk_g.assign(n + 1, {});
    tk_sz.assign(n + 1, 0);
    tk_dp.assign(n + 1, vector<ll>(tk_m + 1, -INF));
}

void dfs_tree_knapsack(int u) {
    tk_sz[u] = 1;
    tk_dp[u][1] = tk_val[u]; // 必选 u 自身占 1 个名额；若允许不选 u 则令 dp[u][0] = 0
    for (int v : tk_g[u]) {
        dfs_tree_knapsack(v);
        int up_u = min(tk_m, tk_sz[u]);
        int up_v = min(tk_m, tk_sz[v]);
        vector<ll> tmp(min(tk_m, tk_sz[u] + tk_sz[v]) + 1, -INF);
        for (int i = 1; i <= up_u; i++) {
            if (tk_dp[u][i] <= -INF / 2) continue;
            tmp[i] = max(tmp[i], tk_dp[u][i]); // 不选 v 子树任何节点 (j = 0)
            for (int j = 1; j <= up_v && i + j <= tk_m; j++) {
                if (tk_dp[v][j] <= -INF / 2) continue;
                tmp[i + j] = max(tmp[i + j], tk_dp[u][i] + tk_dp[v][j]);
            }
        }
        tk_sz[u] += tk_sz[v]; // 必须在合并完成后再累加 sz[u]！
        for (size_t k = 1; k < tmp.size(); k++) tk_dp[u][k] = tmp[k];
    }
}

ll solve_tree_knapsack() { // 假设无依赖的顶层节点均已连在虚拟根 0 下：tk_g[0].push_back(x)
    dfs_tree_knapsack(0);
    ll ans = 0;
    for (int k = 1; k <= min(tk_m, tk_sz[0]); k++) ans = max(ans, tk_dp[0][k]);
    return ans;
}
```

### rerooting_dp 换根 DP（二次扫描法与前后缀积无逆元换根）
- **复杂度**：时间 $O(n)$，空间 $O(n)$。
- **核心流程**：
  1. `dfs1(1, 0)`：固定 `1` 为根，自底向上算子树信息（如 `sz[u]`, 子树深度和 `down[u]`）。
  2. `dfs2(1, 0)`：自顶向下把根从 `u` 换到儿子 `v`。当运算**可减**（如求和、异或）时，直接从 `ans[u]` 扣掉 `v` 的贡献再加上其余部分下移的增量（如 CF1187E Tree Painting：$ans[v] = ans[u] + n - 2 \cdot sz[v]$）；
  3. **不可减运算通解技巧**（如运算是 `max/min` 或模合数乘法无逆元）：在 `u` 处将所有儿子排成序列，预处理**前缀合并值 `pre[i]`** 与 **后缀合并值 `suf[i]`**，则剔除第 $i$ 个儿子后的兄弟总贡献即为 `merge(pre[i-1], suf[i+1])`，无需除法或次大值分类讨论，万能且防错！
- **代表母题**：CF1187E (Tree Painting)、CF1092F (Tree with Maximum Cost：带点权距离和换根)、CF1324F (Maximum White Subtree：`ans[v] = dp[v] + max(0, ans[u] - max(0, dp[v]))`)、CF708C (Centroids)、洛谷 P3047。

```cpp
// 模型 A：可减换根模板（以 CF1092F / CF1187E 带权距离/子树和换根为例）O(n)
int rr_n;
ll rr_tot_w;
vector<ll> rr_w, rr_sub_w, rr_ans;
vector<vector<int>> rr_g;

void init_reroot(int n, const vector<ll>& weight) {
    rr_n = n; rr_tot_w = 0;
    rr_w = weight;
    rr_sub_w.assign(n + 1, 0);
    rr_ans.assign(n + 1, 0);
    rr_g.assign(n + 1, {});
    for (int i = 1; i <= n; i++) rr_tot_w += rr_w[i];
}
void add_edge_reroot(int u, int v) { rr_g[u].push_back(v); rr_g[v].push_back(u); }

void dfs1_reroot(int u, int fa, int dep) {
    rr_sub_w[u] = rr_w[u];
    rr_ans[1] += rr_w[u] * dep; // CF1187E 则改为 rr_ans[1] += rr_sub_w[u] (在回溯末累加)
    for (int v : rr_g[u]) if (v != fa) {
        dfs1_reroot(v, u, dep + 1);
        rr_sub_w[u] += rr_sub_w[v];
    }
}
void dfs2_reroot(int u, int fa) {
    for (int v : rr_g[u]) if (v != fa) {
        // 根从 u 移向 v：v 子树内点距离 -1，其余点距离 +1
        rr_ans[v] = rr_ans[u] + (rr_tot_w - rr_sub_w[v]) - rr_sub_w[v];
        dfs2_reroot(v, u);
    }
}
ll solve_reroot() { dfs1_reroot(1, 0, 0); dfs2_reroot(1, 0); return *max_element(rr_ans.begin() + 1, rr_ans.end()); }

// 模型 B：不可减运算通用换根框架（前后缀合并法，以求每个点到最远点距离为例）O(n)
void reroot_non_invertible(int n, const vector<vector<pair<int, ll>>>& g, vector<ll>& farthest) {
    vector<ll> down(n + 1, 0), up(n + 1, 0); // down[u]: 子树内最长链, up[u]: 往父方向走的最长链
    function<void(int, int)> dfs1 = [&](int u, int fa) {
        for (auto& e : g[u]) if (e.first != fa) {
            dfs1(e.first, u);
            down[u] = max(down[u], down[e.first] + e.second);
        }
    };
    function<void(int, int)> dfs2 = [&](int u, int fa) {
        farthest[u] = max(down[u], up[u]);
        vector<pair<int, ll>> sons;
        for (auto& e : g[u]) if (e.first != fa) sons.push_back(e);
        int m = sons.size();
        vector<ll> pre(m + 1, 0), suf(m + 2, 0);
        for (int i = 1; i <= m; i++)
            pre[i] = max(pre[i - 1], down[sons[i - 1].first] + sons[i - 1].second);
        for (int i = m; i >= 1; i--)
            suf[i] = max(suf[i + 1], down[sons[i - 1].first] + sons[i - 1].second);
        for (int i = 1; i <= m; i++) {
            int v = sons[i - 1].first;
            ll w = sons[i - 1].second;
            ll best_other = max({up[u], pre[i - 1], suf[i + 1]}); // 完美避开自身贡献！
            up[v] = best_other + w;
            dfs2(v, u);
        }
    };
    dfs1(1, 0); dfs2(1, 0);
}
```

### pseudotree_dp 基环树 DP（找环断边两次树形 DP）
- **复杂度**：时间 $O(n)$，空间 $O(n)$。
- **概念与特征**：$n$ 点 $n$ 边的连通无向图（或每个连通块点数等于边数的基环树森林，注意**可能不连通，必须外层遍历所有未访问点**！）。
- **两类解法**：
  1. **断边转化法**（最简，适合最大独立集如洛谷 P2607 骑士）：找到每个连通块环上的任意一条返祖边 $(S, T)$，将该边标记禁用使图退化为树；由于 $S, T$ 不能同时选，分别以 $S$ 为根取 `dp[S][0]`（强制不选 $S$）和以 $T$ 为根取 `dp[T][0]`（强制不选 $T$），两次最大值即为该连通块最优解，最后各连通块求和！
  2. **拆环成链 + 单调队列法**（适合基环树直径 / 最长路径如 CF835F）：拓扑排序/DFS 剥离出环上所有点 $c_1 \dots c_k$，对每个环点求外挂子树深度，再将环复制两倍破环成链用单调队列或前后缀维护。
- **代表母题**：洛谷 P2607 ([ZJOI2008] 骑士，注意原题有重边，存边用 `edge_id ^ 1` 判反向边最稳！)、CF1454E、CF835F。

```cpp
// 基环树森林最大权独立集（支持不连通与重边，洛谷 P2607 标准模板）O(n)
int pt_n, pt_ecnt = 1; // 边编号从 2 开始，i ^ 1 即为反向边
vector<int> pt_head, pt_to, pt_nxt, pt_vis;
vector<ll> pt_val;
vector<array<ll, 2>> pt_dp;
int pt_S, pt_T, pt_ban_eid;

void init_pseudotree(int n) {
    pt_n = n; pt_ecnt = 1;
    pt_head.assign(n + 1, 0); pt_to.assign(2, 0); pt_nxt.assign(2, 0);
    pt_vis.assign(n + 1, 0); pt_val.assign(n + 1, 0); pt_dp.assign(n + 1, {0, 0});
}
void add_edge_pt(int u, int v) {
    pt_to.push_back(v); pt_nxt.push_back(pt_head[u]); pt_head[u] = ++pt_ecnt;
    pt_to.push_back(u); pt_nxt.push_back(pt_head[v]); pt_head[v] = ++pt_ecnt;
}

void find_cycle_pt(int u, int in_eid) {
    pt_vis[u] = 1;
    for (int e = pt_head[u]; e; e = pt_nxt[e]) {
        if ((e ^ 1) == in_eid) continue;
        int v = pt_to[e];
        if (pt_vis[v]) { pt_S = u; pt_T = v; pt_ban_eid = e; }
        else find_cycle_pt(v, e);
    }
}

void tree_dp_pt(int u, int in_eid) {
    pt_dp[u][0] = 0; pt_dp[u][1] = pt_val[u];
    for (int e = pt_head[u]; e; e = pt_nxt[e]) {
        if ((e ^ 1) == in_eid || e == pt_ban_eid || (e ^ 1) == pt_ban_eid) continue;
        int v = pt_to[e];
        tree_dp_pt(v, e);
        pt_dp[u][0] += max(pt_dp[v][0], pt_dp[v][1]);
        pt_dp[u][1] += pt_dp[v][0];
    }
}

ll solve_pseudotree() {
    ll total = 0;
    for (int i = 1; i <= pt_n; i++) if (!pt_vis[i]) {
        pt_ban_eid = 0;
        find_cycle_pt(i, 0);
        if (!pt_ban_eid) { // 退化为普通树
            tree_dp_pt(i, 0);
            total += max(pt_dp[i][0], pt_dp[i][1]);
        } else {
            tree_dp_pt(pt_S, 0); ll r1 = pt_dp[pt_S][0]; // 强制不选 S
            tree_dp_pt(pt_T, 0); ll r2 = pt_dp[pt_T][0]; // 强制不选 T
            total += max(r1, r2);
        }
    }
    return total;
}
```

### virtual_tree_dp 虚树优化 DP（单调栈 O(k log k) 建虚树）
- **复杂度**：预处理时间 $O(n \log n)$，单次询问建树时间 $O(k \log k)$，空间 $O(n \log n)$。
- **适用场景**：树很大（$n \le 2 \times 10^5$），有 $Q$ 次询问，每次询问给出 $k_i$ 个关键点，且保证 **$\sum k_i \le 5 \times 10^5$**。压缩掉非关键无分叉长链，仅保留**根节点、所有关键点以及按 `dfn` 排序相邻关键点的 `LCA`**，虚树节点数不超过 $2k_i$！
- **避坑铁律**：每次询问清空虚树邻接表 `vg[u]` 与关键点标记 `is_key[u]` 时，**严禁对全树 `memset` $O(n)$**！必须在建树或跑完虚树 DFS 回溯时顺手 `vg[u].clear()`，保证单次询问严格 $O(k \log k)$！
- **代表母题**：CF613D (Kingdom and its Cities：删最少非关键点隔开所有关键点)、CF1111E、CF592D、CF986E。

```cpp
// 单调栈 O(k log k) 构建虚树模板（预设已完成原树倍增/重剖 LCA 及 dfn[u] 预处理）
int vt_n, vt_timer = 0;
vector<int> vt_dfn, vt_dep, is_key;
vector<array<int, 20>> vt_up;
vector<vector<int>> vt_g, vg; // vt_g: 原树, vg: 虚树（单向根向叶）

void init_virtual_tree(int n) {
    vt_n = n; vt_timer = 0;
    vt_dfn.assign(n + 1, 0); vt_dep.assign(n + 1, 0); is_key.assign(n + 1, 0);
    vt_up.assign(n + 1, {}); vt_g.assign(n + 1, {}); vg.assign(n + 1, {});
}
void add_edge_vt(int u, int v) { vt_g[u].push_back(v); vt_g[v].push_back(u); }

void init_dfs_vt(int u, int fa) {
    vt_dfn[u] = ++vt_timer; vt_dep[u] = vt_dep[fa] + 1; vt_up[u][0] = fa;
    for (int k = 1; k < 20; k++) vt_up[u][k] = vt_up[vt_up[u][k - 1]][k - 1];
    for (int v : vt_g[u]) if (v != fa) init_dfs_vt(v, u);
}
int lca_vt(int u, int v) {
    if (vt_dep[u] < vt_dep[v]) swap(u, v);
    for (int d = vt_dep[u] - vt_dep[v], k = 0; d; d >>= 1, k++) if (d & 1) u = vt_up[u][k];
    if (u == v) return u;
    for (int k = 19; k >= 0; k--) if (vt_up[u][k] != vt_up[v][k]) u = vt_up[u][k], v = vt_up[v][k];
    return vt_up[u][0];
}

// 输入本次询问的关键点列表 keys，构建以 1 为总根的虚树 vg
void build_virtual_tree(vector<int> keys) {
    for (int x : keys) is_key[x] = 1;
    sort(keys.begin(), keys.end(), [&](int a, int b) { return vt_dfn[a] < vt_dfn[b]; });
    keys.erase(unique(keys.begin(), keys.end()), keys.end());

    vector<int> stk = {1}; // 固定把 1 放栈底作虚树总根，省去边界特判
    vg[1].clear();
    for (int u : keys) {
        if (u == 1) continue;
        int w = lca_vt(u, stk.back());
        if (w != stk.back()) {
            while (stk.size() >= 2 && vt_dfn[stk[stk.size() - 2]] >= vt_dfn[w]) {
                vg[stk[stk.size() - 2]].push_back(stk.back());
                stk.pop_back();
            }
            if (stk.back() != w) {
                vg[w].clear();
                vg[w].push_back(stk.back());
                stk.back() = w;
            }
        }
        vg[u].clear();
        stk.push_back(u);
    }
    for (size_t i = 0; i + 1 < stk.size(); i++) vg[stk[i]].push_back(stk[i + 1]);
    // 注意：在外部跑完虚树 DP 后记得把 keys 中元素的 is_key[x] 置回 0！
}
```

---

## Bitmask DP 状态压缩 DP

> **概念与特征**：当某集合元素个数 $n \le 20$（或网格窄边 $m \le 12$）时，将集合或一行的占用情况压缩为一个二进制整数 `mask` $\in [0, 2^n)$ 作为 DP 下标。
> **核心做题技巧与位运算速查**：
> - **位运算工具箱**：
>   - 测第 $i$ 位：`(mask >> i) & 1`；置 1：`mask | (1 << i)`；清 0：`mask & ~(1 << i)`；翻转：`mask ^ (1 << i)`；
>   - 取最低位 1：`mask & -mask`；消去最低位 1：`mask & (mask - 1)`；1 的个数：`__builtin_popcount(mask)`；
>   - 行内无相邻 1：`!(mask & (mask << 1))`；行内间距至少 2（炮兵阵地）：`!(mask & (mask << 1)) && !(mask & (mask << 2))`。
> - **子集枚举神技 $O(3^n)$**：枚举所有 `mask` 及其所有非空真子集 `sub`：
>   ```cpp
>   for (int mask = 1; mask < (1 << n); mask++)
>       for (int sub = mask; sub; sub = (sub - 1) & mask) { /* 补集为 mask ^ sub */ }
>   ```
>   因为每个元素仅有「在 `sub` 中 / 在 `mask ^ sub` 中 / 不在 `mask` 中」3 种归属，总操作次数严格 $\sum \binom{n}{k} 2^k = 3^n$（$n=15$ 时仅 $1.4 \times 10^7$）！
> - **根号分治质因数状压**（洛谷 P2150 [NOI2015] 寿司晚宴）：$n \le 500$ 的数互质选择——每个数**至多含 1 个 $> \sqrt{500} \approx 22$ 的大质因子**！小于 22 的前 8 个质数（`2,3,5,7,11,13,17,19`）状压成 $2^8 = 256$ 位，按大质因子分组相当于分组状压背包！

### tsp_hamilton 旅行商问题(TSP)与无向图简单环计数
- **复杂度**：时间 $O(n^2 2^n)$，空间 $O(n 2^n)$。
- **TSP 最短路**：`dp[mask][u]` 表示已访问点集 `mask` 且当前停在 `u` 的最短路，时间 $O(n^2 2^n)$。
- **无向图简单环计数防重技巧（CF11D A Simple Task）**：一个长度为 $L \ge 3$ 的环有 $L$ 个起点和顺逆时针 2 个方向，会重复计 $2L$ 次！**钦定环上编号最小的点为起点 `lowbit(mask)`**，只向编号大于起点的点扩展，这样起点唯一，仅剩顺逆时针重复 2 次，最后总和除以 `2` 即为精确简单环数！
- **代表母题**：CF580D (Kefa and Dishes)、CF11D (简单环计数)、CF16E (Fish 概率状压)、CF1316E (排序贪心 + $p \le 7$ 位置状压)、洛谷 P3092 (状压硬币 + 二分前缀和推进最远购买位置)。

```cpp
// 1. 标准 TSP 最短哈密顿回路 O(n^2 * 2^n) (0-indexed, 从 0 出发回到 0)
ll solve_tsp(int n, const vector<vector<ll>>& dist) {
    int full = (1 << n) - 1;
    vector<vector<ll>> dp(1 << n, vector<ll>(n, INF));
    dp[1][0] = 0;
    for (int mask = 1; mask <= full; mask++) {
        for (int u = 0; u < n; u++) if ((mask >> u) & 1) {
            if (dp[mask][u] >= INF) continue;
            for (int v = 0; v < n; v++) if (!((mask >> v) & 1) && dist[u][v] < INF) {
                int nxt = mask | (1 << v);
                dp[nxt][v] = min(dp[nxt][v], dp[mask][u] + dist[u][v]);
            }
        }
    }
    ll ans = INF;
    for (int u = 1; u < n; u++)
        if (dp[full][u] < INF && dist[u][0] < INF)
            ans = min(ans, dp[full][u] + dist[u][0]);
    return n == 1 ? 0 : ans;
}

// 2. CF11D 无向图简单环（长度 >= 3）精确计数 O(n^2 * 2^n)
ll count_simple_cycles(int n, const vector<vector<int>>& adj) { // adj[u][v] = 0/1
    vector<vector<ll>> dp(1 << n, vector<ll>(n, 0));
    for (int i = 0; i < n; i++) dp[1 << i][i] = 1;
    ll cycles = 0;
    for (int mask = 1; mask < (1 << n); mask++) {
        int start = __builtin_ctz(mask); // 钦定 mask 最低位作为环的唯一最小起点
        for (int u = start; u < n; u++) if (dp[mask][u]) {
            for (int v = start; v < n; v++) if (adj[u][v]) { // 只访问 >= start 的点！
                if (v == start) {
                    if (__builtin_popcount(mask) >= 3) cycles += dp[mask][u];
                } else if (!((mask >> v) & 1)) {
                    dp[mask | (1 << v)][v] += dp[mask][u];
                }
            }
        }
    }
    return cycles / 2; // 消除顺逆时针两遍重复
}
```

### grid_bitmask 网格行间状压 DP（预处理合法态与炮兵阵地双行状压）
- **复杂度**：时间 $O(2^m + nS^3)$（$m \le 10$ 时合法态 $S \le 60$），空间 $O(S^2)$。
- **常数断崖级剪枝技巧**：宽度 $m = 10$ 时 $2^{10} = 1024$，但满足「行内无相邻 1」的合法状态数其实是斐波那契数 $F_{12} = 144$；满足「间距 $\ge 2$」（洛谷 P2704 炮兵阵地）的合法状态仅 **60** 个！**务必预先筛出 `valid_masks` 数组存下标**，状态维和枚举直接从 $1024^3 \approx 10^9$ 暴降到 $60^3 \approx 2.1 \times 10^5$！
- **代表母题**：洛谷 P1879 (玉米田)、P1896 (互不侵犯：八连通冲突 `(a & b) || (a & (b<<1)) || (a & (b>>1))`)、P2704 (炮兵阵地：影响上两行，滚动存 `dp[cur][id_cur][id_prev]`)、CF111C。

```cpp
// 洛谷 P2704 [NOI2001] 炮兵阵地（十字攻击范围 2 格，双行状压 + 合法态压缩 + 滚动数组）
int artillery_grid_dp(int n, int m, const vector<int>& ban_row) {
    // ban_row[i] (1..n): 第 i 行山地不可放位置的掩码 (1 表示山地不可放)
    vector<int> st, cnt;
    for (int s = 0; s < (1 << m); s++) {
        if (!(s & (s << 1)) && !(s & (s << 2))) { // 行内任意两炮兵距离 > 2
            st.push_back(s);
            cnt.push_back(__builtin_popcount(s));
        }
    }
    int S = st.size(); // m=10 时 S 仅 60！
    vector<vector<int>> dp(S, vector<int>(S, -1e9)), ndp(S, vector<int>(S, -1e9));
    dp[0][0] = 0; // st[0] == 0 (空行)

    for (int row = 1; row <= n; row++) {
        for (int i = 0; i < S; i++) fill(ndp[i].begin(), ndp[i].end(), -1e9);
        for (int cur = 0; cur < S; cur++) {
            if (st[cur] & ban_row[row]) continue; // 当前行踩山地
            for (int p1 = 0; p1 < S; p1++) {
                if (st[cur] & st[p1]) continue;   // 与上一行冲突
                for (int p2 = 0; p2 < S; p2++) {
                    if ((st[cur] & st[p2]) || (st[p1] & st[p2])) continue; // 与上两行冲突
                    if (dp[p1][p2] < 0) continue;
                    ndp[cur][p1] = max(ndp[cur][p1], dp[p1][p2] + cnt[cur]);
                }
            }
        }
        dp.swap(ndp);
    }
    int ans = 0;
    for (int i = 0; i < S; i++)
        for (int j = 0; j < S; j++) ans = max(ans, dp[i][j]);
    return ans;
}
```

---

## Digit DP 数位 DP

> **概念与特征**：统计大区间 $[L, R]$（$R \le 10^{18}$ 甚至 $10^{1000}$ 高精度字符串）中满足特定数位规则的整数个数或数位特征总和。本质是在字典树上按高位到低位贴上界剪枝的记忆化 DFS。
> **核心做题技巧与避坑指南**：
> 1. **前缀差分转化**：区间 $[L, R]$ 拆为 `solve(R) - solve(L - 1)`。若 $L, R$ 为长度 $10^3$ 的大整数字符串不便写高精度减一，改算 `solve(R) - solve(L) + check(L)`（单独写 $O(|L|)$ 函数验证 $L$ 本身是否合法）！
> 2. **记忆化四参数含义**：
>    - `pos`：当前填第几位（习惯高位 `len` 往低位 `1` 填，`pos == 0` 递归终止）；
>    - `state`：题目核心状态（如前一位数字 `last`、数位和 `sum`、模 $M$ 余数 `rem`、已出现数字集合 `mask`）；
>    - `lead`：当前高位是否全为**前导零**（如 `007` 实际是 `7`，前导 `0` 不计入「相邻位差 $\ge 2$」或「`0` 的出现次数」！若题目跟位数/数字 `0` 无关，如单纯求数位和，可省略 `lead`）；
>    - `limit`：前面高位是否**全部贴紧 `x` 的上界**（若 `limit == true`，当前位最多填 `digits[pos]`；否则可随便填 `0..9`）。
> 3. **多组询问 $T \le 10^4$ 秒过秘诀（CF55D Beautiful Numbers 等必考）**：
>    - **仅当 `!limit && !lead` 时读写 `dp[pos][state]`**！因为不受上界和前导零限制时，`pos` 位随便填 `0..9` 的方案数与当前询问的 $R$ **毫无关系**！全局只需在 `main` 开头 `memset(dp, -1, sizeof(dp))` **唯一一次**，后续每次 `solve(x)` 直接复用已算好的满子树状态！
>    - **反例警告**：若 `state` 或终点判定依赖本次询问独有的参数（如每组询问给不同的模数 $K$），则必须每次重清 `dp`（或把 $K$ 也压进维度）。
> 4. **整除自己所有非零数位神技（CF55D）**：$x \equiv 0 \pmod{\text{lcm}(\text{digits})}$。$\text{lcm}(1..9) = 2520$，只需记录 $x \bmod 2520$ 以及当前已选数位的 `lcm`；而 $2520$ 的约数（即 $1..9$ 子集的可能 `lcm`）仅有 **48 个**！离散化 `lcm` 编号后状态数仅为 $19 \times 2520 \times 48 \approx 2.3 \times 10^6$，全局记忆化一次秒过！

### digit_dp_framework 数位 DP 标准记忆化搜索框架（含前导零与上界控制）
- **复杂度**：时间 $O(L \cdot |\text{state}| \cdot 10)$（$L = \lfloor \log_{10} R \rfloor + 1$），空间 $O(L \cdot |\text{state}|)$。
- **代表母题**：洛谷 P2657 ([SCOI2009] windy 数：相邻位差 $\ge 2$)、P4124 (手机号码：同时记录前两位、是否已三连号、是否含 4/8)、CF628D (Magic Numbers：奇偶位限制 + 模 $m$ 余数，字符串差分 `solve(R)-solve(L)+check(L)`)、CF55D (Beautiful Numbers)。

```cpp
// 以洛谷 P2657 (windy 数：不含前导零且相邻两位之差至少为 2 的正整数个数) 为标准示范
int digits[22];
ll digit_dp[22][12]; // dp[pos][last]: 不受 limit 和 lead 约束时的方案数，全局复用！

void init_digit_dp() { memset(digit_dp, -1, sizeof(digit_dp)); }

ll dfs_digit(int pos, int last, bool lead, bool limit) {
    if (pos == 0) return 1; // 若题目不允许数字 0 本身，返回 !lead
    if (!limit && !lead && digit_dp[pos][last] != -1) return digit_dp[pos][last];

    int up = limit ? digits[pos] : 9;
    ll res = 0;
    for (int d = 0; d <= up; d++) {
        if (lead && d == 0) {
            // 仍在填前导零，还没有真正的最高位
            res += dfs_digit(pos - 1, 11, true, limit && (d == up));
        } else {
            // 非前导零，检查与上一位 last 的约束 (lead 为真时任何非零 d 均可作为最高位)
            if (!lead && abs(d - last) < 2) continue;
            res += dfs_digit(pos - 1, d, false, limit && (d == up));
        }
    }
    if (!limit && !lead) digit_dp[pos][last] = res;
    return res;
}

ll solve_digit(ll x) { // 统计 [0, x] 内合法数个数 (若 0 不算合法在 dfs 终点返回 !lead)
    if (x < 0) return 0;
    int len = 0;
    while (x) { digits[++len] = x % 10; x /= 10; }
    return dfs_digit(len, 11, true, true);
}

ll query_digit(ll L, ll R) { return solve_digit(R) - solve_digit(L - 1); }
```

### digit_statistics 数位统计类 DP（0~9 数码出现次数与高精度串处理）
- **复杂度**：单数码时间 $O(10 L^2)$（统计 0~9 全部 $O(100 L^2)$），空间 $O(L^2)$。
- **两类统计写法**：
  1. **按数码单独统计出现次数**（洛谷 P2602 数字计数 / P4999 烦人的数学作业求数位总和）：枚举目标数码 $target \in [0, 9]$，状态 `dp[pos][cnt]` 记录当前已出现 `cnt` 次 $target$，到达 `pos == 0` 返回 `cnt`！复杂度 $10 \times 20 \times 20 \times 10$ 极快且完全不用推烦人的数学分类讨论！
  2. **同时维护「方案数 `cnt`」与「贡献和 `sum`」结构体返回法**：当求满足某条件的数的**平方和 / 数值总和**时，`dfs` 返回 `pair<ll, ll>{cnt, sum}`，当前位选 $d$（位权 $W = 10^{pos-1}$）时，子状态 `{c, s}` 对当前的贡献为：`new_cnt += c`, `new_sum += s + c * (d * W)`！
- **代表母题**：洛谷 P2602 ([ZJOI2010] 数字计数)、P4999 (烦人的数学作业)、P1836、P3286 (方伯伯的商场之旅：先假定集结点在最右端数位 DP，再逐位移动集结点做贡献变化量数位 DP)。

```cpp
// 洛谷 P2602 [ZJOI2010] 数字计数：求 [L, R] 中 0~9 每个数码各出现了多少次
int dc_digits[22], dc_target;
ll dc_dp[22][22]; // dp[pos][cnt]: 还剩 pos 位，前面已出现 cnt 次 target，后续总贡献次数

ll dfs_cnt_digit(int pos, int cnt, bool lead, bool limit) {
    if (pos == 0) return cnt;
    if (!limit && !lead && dc_dp[pos][cnt] != -1) return dc_dp[pos][cnt];
    int up = limit ? dc_digits[pos] : 9;
    ll res = 0;
    for (int d = 0; d <= up; d++) {
        if (lead && d == 0)
            res += dfs_cnt_digit(pos - 1, 0, true, limit && (d == up)); // 前导 0 绝不计入 0 的出现次数！
        else
            res += dfs_cnt_digit(pos - 1, cnt + (d == dc_target), false, limit && (d == up));
    }
    if (!limit && !lead) dc_dp[pos][cnt] = res;
    return res;
}

ll count_digit(ll x, int d) { // 统计 [1, x] 中数码 d 出现的总次数
    if (x <= 0) return 0;
    dc_target = d;
    memset(dc_dp, -1, sizeof(dc_dp));
    int len = 0;
    while (x) { dc_digits[++len] = x % 10; x /= 10; }
    return dfs_cnt_digit(len, 0, true, true);
}
```

---

## Monotonic Queue DP 单调队列优化 DP

> **概念与特征**：当转移式可分离变量写作 $dp[i] = \max/\min_{L(i) \le j \le R(i)} \{ f(j) \} + g(i)$，其中候选下标区间 $[L(i), R(i)]$ 的**左右端点均随 $i$ 单调不降**，且括号内 $f(j)$ **仅与 $j$ 有关**（不含 $i \cdot j$ 交叉乘积项！）时，可用双端队列（手写数组 `q[head..tail]` 常数仅为 `std::deque` 的 $1/5$）在均摊 $O(1)$ 内取队首最优决策，总复杂度 $O(n)$。
> **核心做题技巧**：
> 1. **分离变量法**：先把式子中所有含 $i$ 的项提出来作为外层常数 $g(i)$，把纯含 $j$ 的项打包成入队键值 `val(j)`。例如股票交易（洛谷 P2569）买入转移 $dp[i][j] = \max_{j - as \le k < j} \{ dp[i - w - 1][k] + k \cdot ap_i \} - j \cdot ap_i$，固定第 $i$ 天时 $ap_i$ 是定值，故 $f(k) = dp[i - w - 1][k] + k \cdot ap_i$！
> 2. **三步标准顺序（防漏算/越界铁律）**：枚举到 $i$ 时，新产生的可入队前驱下标是 $p = R(i)$（而非 $i$ 本身，例如要求距离 $\in [A, B]$ 时 $p = i - A$！）：
>    - ① 若新前驱 $p$ 合法，按单调性弹队尾 `while (head <= tail && val(q[tail]) <= val(p)) tail--; q[++tail] = p;`
>    - ② 弹出越过左界 $L(i)$ 的过期队首 `while (head <= tail && q[head] < L(i)) head++;`
>    - ③ 若 `head <= tail`，用队首 `q[head]` 更新 `dp[i]`。

### sliding_window_dp 滑动窗口最值与受限区间转移优化
- **复杂度**：时间 $O(n)$，空间 $O(n)$。
- **两大高频场景**：
  - **长度不超过 $K$ 的最大非空子段和**：前缀和 $S_i - S_j$（$i - K \le j \le i - 1$），单调递增队列维护最小 $S_j$。
  - **步长限制在 $[A, B]$ 内的跳跃最大权和**：计算 `dp[i]` 时新解锁的合法前驱是 $p = i - A$，过期左界是 $i - B$。
- **代表母题**：CF372C (Watching Fireworks is Fun：滚动数组 + 正反各扫一遍或窗口半径 $d \cdot \Delta t$ 单调队列)、洛谷 P1725 / P3572 (Little Bird：权值相等时二级关键字比高度防劣解)、P2569 (股票交易)、P3522、CF1304F2。

```cpp
// 1. 长度属于 [1, K] 的最大非空子段和 O(n)
ll max_subarray_len_limit(int n, int K, const vector<ll>& a) { // 1-indexed
    vector<ll> s(n + 1, 0);
    for (int i = 1; i <= n; i++) s[i] = s[i - 1] + a[i];
    vector<int> q(n + 2);
    int head = 1, tail = 0;
    ll ans = -INF;
    for (int i = 1; i <= n; i++) {
        int p = i - 1; // 新进入窗口的前驱下标
        while (head <= tail && s[q[tail]] >= s[p]) tail--;
        q[++tail] = p;
        while (head <= tail && q[head] < i - K) head++;
        ans = max(ans, s[i] - s[q[head]]);
    }
    return ans;
}

// 2. 通用跳跃模型：每次可跳 [A, B] 步，从 0 出发求各位置最大得分 O(n)
vector<ll> jump_range_dp(int n, int A, int B, const vector<ll>& w) { // w 为 1..n 点权
    vector<ll> dp(n + 1, -INF);
    dp[0] = 0;
    vector<int> q(n + 2);
    int head = 1, tail = 0;
    for (int i = A; i <= n; i++) {
        int p = i - A; // 刚刚进入合法射程 [i - B, i - A] 的前驱
        if (dp[p] > -INF / 2) {
            while (head <= tail && dp[q[tail]] <= dp[p]) tail--;
            q[++tail] = p;
        }
        while (head <= tail && q[head] < i - B) head++;
        if (head <= tail) dp[i] = dp[q[head]] + w[i];
    }
    return dp;
}
```

### bounded_knapsack_monoqueue 多重背包单调队列优化 O(nC)
- **复杂度**：时间 $O(nC)$，空间 $O(C)$。
- **核心推导**：物品重 $w$、价值 $v$、限购 $c$ 件。容量 $j$ 只可能从模 $w$ 同余的前驱转移！令 $j = k \cdot w + r$（余数 $r \in [0, w)$）：
  $$dp[k \cdot w + r] = \max_{k - c \le t \le k} \{ g[t \cdot w + r] - t \cdot v \} + k \cdot v$$
  对每个余数 $r$ 独立跑长度为 $c$ 的滑动窗口单调队列，每个容量仅入队出队一次，复杂度严格 **$O(nC)$**！
- **代表母题**：洛谷 P1776 (宝物筛选，当 $C$ 与 $n$ 乘积达 $10^7$ 且二进制拆分带 $\log$ 被卡常时的终极杀器)。

```cpp
ll knapsack_bounded_monoqueue(int C, const vector<int>& w, const vector<ll>& v, const vector<int>& cnt) {
    vector<ll> dp(C + 1, 0), g(C + 1, 0);
    vector<int> q(C + 2);
    for (size_t i = 0; i < w.size(); i++) {
        int wi = w[i];
        if (wi <= 0 || wi > C) continue;
        int ci = min(cnt[i], C / wi);
        ll vi = v[i];
        g = dp; // 备份上一层状态
        for (int r = 0; r < wi; r++) { // 枚举模 wi 的余数类
            int head = 1, tail = 0;
            for (int k = 0; k * wi + r <= C; k++) {
                int j = k * wi + r;
                ll cur_val = g[j] - 1LL * k * vi;
                while (head <= tail && g[q[tail] * wi + r] - 1LL * q[tail] * vi <= cur_val)
                    tail--;
                q[++tail] = k;
                while (head <= tail && q[head] < k - ci) head++;
                dp[j] = g[q[head] * wi + r] + 1LL * (k - q[head]) * vi;
            }
        }
    }
    return dp[C];
}
```

---

## Decision Monotonicity DP 决策单调性优化 DP

> **概念与特征**：求最小（或最大）值时，每个状态 $i$ 取得最优解的前驱决策点 `opt[i]` 随 $i$ 增大而**单调不减**（`opt[i] <= opt[i + 1]`）。
> **核心定理与赛场判定技巧**：
> 1. **四边形不等式（Quadrangle Inequality）**：对于二元代价函数 $w(l, r)$，若对任意 $a \le b \le c \le d$ 恒有：
>    $$w(a, c) + w(b, d) \le w(a, d) + w(b, c) \quad \text{（口诀：相交区间和} \le \text{包含区间和，求最大值则反向 }\ge\text{）}$$
>    等价局部充分必要条件：$w(i, j+1) - w(i, j) \ge w(i+1, j+1) - w(i+1, j)$（二阶混合差分非负，类似凸函数，例如 $(S_r - S_l)^p\ (p \ge 1)$、区间逆序对数、区间相同元素对数 CF868F、邮局一维中位数距离和 P4767 均满足！）。
> 2. **考场逃课大招——打表验证法**：考场上不要花 30 分钟硬证不等式！直接写 $O(n^2)$ 暴力打印 $n \le 200$ 时的最早最优决策点 `opt[i]`，若肉眼看到对几组随机数据 `opt[i]` 全部单调不减，**100% 满足决策单调性，直接套下面三大模板之一**！
> 3. **三大模板精准选型**：
>    - `dp[l][r] = min(dp[l][k] + dp[k+1][r]) + w(l, r)`（二维区间合并）$\to$ **记录 `opt[l][r]` 缩界 $O(n^2)$**；
>    - `dp[t][i] = min(dp[t-1][j] + w(j+1, i))`（分 $K$ 段，右层只依赖上一层 $t-1$）$\to$ **分治优化 $O(Kn \log n)$**（最好写，且配合莫队式双指针算 $w(l, r)$ 连无法 $O(1)$ 查询的代价也能做！）；
>    - `dp[i] = min_{j < i}(dp[j] + w(j, i))`（一维同层自己依赖自己）$\to$ **二分队列（三元组单调队列）$O(n \log n)$**。

### quadrangle_interval_2d 二维区间 DP 四边形不等式优化 O(n^2)
- **复杂度**：时间 $O(n^2)$，空间 $O(n^2)$。
- **核心性质**：若 $w(l, r)$ 满足四边形不等式且满足区间包含单调性（$a \le b \le c \le d \implies w(b, c) \le w(a, d)$），则最优分割点满足：
  $$opt[l][r - 1] \le opt[l][r] \le opt[l + 1][r]$$
  按长度 `len` 递增枚举时，分割点 $k$ 仅在 `[opt[l][r-1], opt[l+1][r]]` 内搜索，每条对角线摊还总枚举量为 $O(n)$，总时间从 $O(n^3)$ 降至严格 **$O(n^2)$**！
- **注意**：仅适用于求**最小代价**（石子合并最大值不满足包含单调性，不可套此缩界！）。若是划分问题 $dp[k][i]$ 用二维记录也有 $opt[k-1][i] \le opt[k][i] \le opt[k][i+1]$（倒序枚举 $i$ 同样 $O(n^2)$，如洛谷 P4767 邮局加强版）。
- **代表母题**：洛谷 P1880 (加强至 $n \le 5000$)、P4767 ([IOI2000] 邮局加强版)。

```cpp
// 环形/链式区间合并最小代价 四边形不等式 O(n^2) 模板 (以链式 [1..n] 为例，环形开 2n 同理)
ll interval_dp_quadrangle(int n, const vector<ll>& a) { // 1-indexed
    vector<ll> s(n + 1, 0);
    for (int i = 1; i <= n; i++) s[i] = s[i - 1] + a[i];
    vector<vector<ll>> dp(n + 2, vector<ll>(n + 2, INF));
    vector<vector<int>> opt(n + 2, vector<int>(n + 2, 0));
    for (int i = 1; i <= n; i++) { dp[i][i] = 0; opt[i][i] = i; }

    for (int len = 2; len <= n; len++) {
        for (int l = 1; l + len - 1 <= n; l++) {
            int r = l + len - 1;
            ll cost = s[r] - s[l - 1];
            int kl = opt[l][r - 1], kr = min(r - 1, opt[l + 1][r]);
            for (int k = kl; k <= kr; k++) {
                ll val = dp[l][k] + dp[k + 1][r] + cost;
                if (val < dp[l][r]) { dp[l][r] = val; opt[l][r] = k; }
            }
        }
    }
    return dp[1][n];
}
```

### divide_and_conquer_dp 分治优化分层决策单调性 DP O(kn log n)
- **复杂度**：时间 $O(Kn \log n)$，空间 $O(n)$。
- **适用形式**：将 $1..n$ 划分为 $K$ 段，$dp_{cur}[i] = \min_{0 \le j < i} \{ dp_{pre}[j] + \text{cost}(j + 1, i) \}$。
- **莫队指针神技（CF868F Yet Another Minimization Problem）**：当 `cost(l, r)` 不能直接用前缀和 $O(1)$ 算出（如区间内相同数字对数 $\sum \binom{cnt_x}{2}$）时，在分治树上维护全局左右指针 `[curL, curR]` 暴力伸缩移动！由于分治树每层 `l, r` 与 `optL, optR` 总跨度均为 $O(n)$，指针移动总次数严格 **$O(Kn \log n)$**，无需任何高级数据结构！
- **代表母题**：CF868F (分治 + 莫队指针模板题)、CF321E (Ciel and Gondolas：二维前缀和 $O(1)$ 算代价 + 分治)、CF833B (The Bakery：区间不同数个数，可用分治+莫队指针或线段树优化 DP)。

```cpp
// 分治优化分层 DP + 莫队指针动态维护区间代价（CF868F 完整模板：分 K 段最小化同色数对和）
int dcdp_n, dcdp_K, curL = 1, curR = 0;
ll cur_cost = 0;
vector<int> dcdp_a, dcdp_cnt;
vector<ll> pre_dp, cur_dp;

void dcdp_add(int x) { cur_cost += dcdp_cnt[x]++; }
void dcdp_del(int x) { cur_cost -= --dcdp_cnt[x]; }
ll dcdp_get_cost(int l, int r) { // 莫队式移动指针至 [l, r]，均摊总时间 O(n log n)！
    while (curL > l) dcdp_add(dcdp_a[--curL]);
    while (curR < r) dcdp_add(dcdp_a[++curR]);
    while (curL < l) dcdp_del(dcdp_a[curL++]);
    while (curR > r) dcdp_del(dcdp_a[curR--]);
    return cur_cost;
}

// 计算 cur_dp[l..r]，已知最优前驱 j 的范围在 [optL, optR]
void dcdp_solve(int l, int r, int optL, int optR) {
    if (l > r) return;
    int mid = (l + r) >> 1, best_j = optL;
    ll best_val = INF;
    int up = min(mid - 1, optR);
    for (int j = optL; j <= up; j++) {
        if (pre_dp[j] >= INF / 2) continue;
        ll val = pre_dp[j] + dcdp_get_cost(j + 1, mid);
        if (val < best_val) { best_val = val; best_j = j; }
    }
    cur_dp[mid] = best_val;
    dcdp_solve(l, mid - 1, optL, best_j);
    dcdp_solve(mid + 1, r, best_j, optR);
}

ll run_divide_conquer_dp(int n, int K, const vector<int>& arr) {
    dcdp_n = n; dcdp_K = K; dcdp_a = arr;
    curL = 1; curR = 0; cur_cost = 0;
    dcdp_cnt.assign(n + 1, 0);
    pre_dp.assign(n + 1, INF);
    cur_dp.assign(n + 1, INF);
    pre_dp[0] = 0;
    for (int step = 1; step <= K; step++) {
        fill(cur_dp.begin(), cur_dp.end(), INF);
        dcdp_solve(1, n, 0, n - 1);
        pre_dp.swap(cur_dp);
    }
    return pre_dp[n];
}
```

### binary_queue_1d_dp 二分队列/单调栈优化一维同层决策单调 DP O(n log n)
- **复杂度**：时间 $O(n \log n)$，空间 $O(n)$。
- **适用形式**：同层递推 $dp[i] = \min_{0 \le j < i} \{ dp[j] + w(j, i) \}$（因为 `dp[mid]` 依赖左半尚未算出的 `dp[j]`，不能直接像上面那样单纯分治——注：也可以套一层 CDQ 分治 $O(n \log^2 n)$，但**二分队列仅 $O(n \log n)$ 且代码仅 30 行**！）。
- **核心原理**：因为决策点单调，未来位置 $1..n$ 被各候选决策点瓜分为若干连续管辖区间！用双端队列维护三元组 `(j, l, r)`，表示决策点 `j` 当前是区间 `[l, r]` 的最优统治者：
  1. 求 `dp[i]` 时：弹出 `r < i` 的过时队首，令队首左端缩至 `i`，队首 `j` 即为 `i` 的最优决策！
  2. 插入新决策 `i` 时：从队尾倒查——若在队尾区间左端 `back.l` 处 `i` 都优于 `back.j`，说明 `back.j` 被全面碾压，整段弹出；否则在 `[back.l, back.r]` 内**二分**找到 `i` 首次击败 `back.j` 的临界点 `pos`，截断队尾并压入 `(i, pos, n)`！
- **代表母题**：洛谷 P1912 ([NOI2009] 诗人小G：$|S_i - S_j + i - j - 1 - L|^P$，注意用 `long double` 防爆 `long long`！)、P3515 ([POI2011] Lightning Conductor：$a_j + \sqrt{i - j}$ 求最大值，正反各做一遍)。

```cpp
// 一维同层决策单调性 二分队列通用模板 O(n log n)
struct BQNode { int j, l, r; }; // 决策点 j 管辖下标区间 [l, r]

// 用户自定义代价函数 cost_fn(j, i) = w(j, i)（需 O(1) 计算，求最小值）
ll solve_binary_queue_1d(int n, function<long double(int, int)> cost_fn) {
    vector<ll> dp(n + 1, 0);
    // 包装总转移值 f(j, i) = dp[j] + cost_fn(j, i)
    auto calc = [&](int j, int i) -> long double { return (long double)dp[j] + cost_fn(j, i); };

    vector<BQNode> q(n + 2);
    int head = 1, tail = 0;
    q[++tail] = {0, 1, n}; // 初始 0 号决策点统治 [1, n]

    for (int i = 1; i <= n; i++) {
        while (head <= tail && q[head].r < i) head++;
        q[head].l = i;
        dp[i] = (ll)llround(calc(q[head].j, i)); // 若纯整数精确计算可直接改回 ll

        if (i == n) break;
        q[head].l = i + 1;
        if (q[head].l > q[head].r) head++;

        int pos = n + 1;
        // 从队尾往前淘汰被新决策 i 击败的旧决策
        while (head <= tail && calc(i, q[tail].l) <= calc(q[tail].j, q[tail].l)) {
            pos = q[tail].l;
            tail--;
        }
        // 在队尾残存区间内二分找 i 开始击败 q[tail].j 的最早位置
        if (head <= tail && calc(i, q[tail].r) <= calc(q[tail].j, q[tail].r)) {
            int lo = q[tail].l, hi = q[tail].r;
            while (lo <= hi) {
                int mid = (lo + hi) >> 1;
                if (calc(i, mid) <= calc(q[tail].j, mid)) { pos = mid; hi = mid - 1; }
                else lo = mid + 1;
            }
            q[tail].r = pos - 1;
        }
        if (pos <= n) q[++tail] = {i, pos, n};
    }
    return dp[n];
}
```

---

## Convex Hull Trick 斜率优化 DP

> **概念与特征**：当转移式展开后含有**不可分离的交叉乘积项 $A(i) \cdot B(j)$**，即：
> $$dp[i] = \min_{j < i} \{ dp[j] + D(j) - A(i) B(j) \} + C(i)$$
> 有两种等价几何视角（推荐**视角二：直线函数视角**，直接无缝衔接李超线段树！）：
> - **视角一（点积/截距凸包）**：把每个前驱 $j$ 看作平面点 $P_j = (X_j, Y_j) = (B(j),\ dp[j] + D(j))$，用斜率为 $K_i = A(i)$ 的直线去切点集：求 `dp[i]` **最小值** $\iff$ 最小化截距 $Y_j - K_i X_j$ $\iff$ 维护**下凸壳**（斜率单调递增）；求 **最大值** $\iff$ 维护**上凸壳**（斜率单调递减）。
> - **视角二（一次函数求极值）**：每个前驱 $j$ 提供一条直线 $L_j(x) = k_j \cdot x + b_j$（其中 $k_j = -B(j),\ b_j = dp[j] + D(j)$），求 `dp[i]` 即查询自变量 $x = A(i)$ 处所有直线的最小/最大函数值！
> **四大情况终极选型表**：
> 1. 插入斜率 $k_j$ 单调 **且** 查询横坐标 $x_i$ 单调 $\to$ **单调队列凸包 $O(n)$**（如玩具装箱 P3195、特别行动队 P3628）；
> 2. 插入斜率 $k_j$ 单调 **但** 查询横坐标 $x_i$ **不单调**（含正负跳跃，如 CF311B / 股票变种 / 树上购票 P2305）$\to$ **不弹队首，在凸包队列上二分最优切点 $O(n \log n)$**；
> 3. 插入斜率 $k_j$ **也不单调**（如货币兑换 P4027 / 任意乱序权重）$\to$ **直接上动态开点李超线段树 $O(n \log V)$**！代码仅 35 行，完全不用管上下凸壳方向、不用防除零、不怕任何乱序，**考场性价比之王**！
> 4. **防爆 `long long` 铁律**：凸包交叉乘法判斜率时，务必强转 `(__int128)`！

### convex_hull_trick 单调队列凸包优化（含单调扫描 O(n) 与凸包二分 O(n log n)）
- **复杂度**：时间 $O(n)$（单调扫描）或 $O(n \log n)$（凸包二分），空间 $O(n)$。
- **使用说明**：下方封装维护直线族 $y = k x + b$ 的**最小值**（要求按斜率 $k$ **单调递减**顺序调用 `add(k, b)`；若插入斜率单调递增，或需查询**最大值**，只需将权值取反 `-k, -b` 或翻转符号后取负返回，一套板子通杀四种方向！）。
- **代表母题**：洛谷 P3195 ([HNOI2008] 玩具装箱)、P3628 (特别行动队)、P2900 (土地征用：先排序剔除被包含矩形后单调队列凸包)、CF311B (Cats Transport)、CF631E (Product Sum)、CF660F (Bear and Bowling 4：前缀和与带权前缀和拆出交叉项 $l \cdot S_r$，凸包二分)。

```cpp
// 维护直线 y = k * x + b，要求插入的斜率 k 严格/非严格【单调递减】，查询任意 x 处的【最小值】
// 技巧：若要求【最大值】 y = k*x + b（且 k 单调递增），直接调用 add(-k, -b)，查询结果取 -query(x) 即可！
struct CHTLine {
    ll k, b;
    ll eval(ll x) const { return k * x + b; }
};
vector<CHTLine> cht_h;
int cht_head = 0;

void cht_init() { cht_h.clear(); cht_head = 0; }

// 判 l2 是否被 l1, l3 架空而冗余（l1.k >= l2.k >= l3.k，下包络交点 x(l1,l2) >= x(l2,l3) 则 l2 无用）
bool cht_bad(const CHTLine& l1, const CHTLine& l2, const CHTLine& l3) {
    if (l2.k == l3.k) return l2.b >= l3.b; // 平行线保留截距更小者
    return (__int128)(l2.b - l1.b) * (l2.k - l3.k) >= (__int128)(l3.b - l2.b) * (l1.k - l2.k);
}

void cht_add(ll k, ll b) { // 必须保证新加入的 k <= 上一次加入的 k
    CHTLine cur{k, b};
    while ((int)cht_h.size() - cht_head >= 2 && cht_bad(cht_h[cht_h.size() - 2], cht_h.back(), cur))
        cht_h.pop_back();
    if ((int)cht_h.size() - cht_head >= 1 && cht_h.back().k == k) {
        if (b >= cht_h.back().b) return;
        cht_h.pop_back();
    }
    cht_h.push_back(cur);
}

// 方式 1：当查询自变量 x 【单调递增】时，均摊 O(1)
ll cht_query_monotonic_inc(ll x) {
    while ((int)cht_h.size() - cht_head >= 2 && cht_h[cht_head].eval(x) >= cht_h[cht_head + 1].eval(x))
        cht_head++;
    return cht_h[cht_head].eval(x);
}

// 方式 2：当查询自变量 x 【任意无序】时，不弹队首，凸包二分 O(log n)
ll cht_query_any(ll x) {
    int l = cht_head, r = (int)cht_h.size() - 1;
    while (l < r) {
        int mid = (l + r) >> 1;
        if (cht_h[mid].eval(x) <= cht_h[mid + 1].eval(x)) r = mid;
        else l = mid + 1;
    }
    return cht_h[l].eval(x);
}
```

### lichao_segtree_dp 李超线段树优化斜率 DP（无序斜率/坐标通用模板）
- **复杂度**：单次插入/查询时间 $O(\log V)$（总 $O(n \log V)$），空间 $O(n)$。
- **核心优势**：当插入直线斜率 $k$ 无序、查询横坐标 $x$ 无序（甚至带负坐标 $[-V, V]$）时，动态开点李超线段树支持**在线插入任意全局直线 $O(\log V)$、单点查询极值 $O(\log V)$**！完全免去手推凸包单调性与 CDQ 分治的痛苦。
- **空间开销**：插入 $n$ 条全局直线最多新建 $2n$ 个节点（因为每次递归最多走左或右单一分支！），空间仅 $O(n)$！
- **代表母题**：CF660F、CF631E、CF1179D (树上选两条路径/链合并时按子树插入李超树)、洛谷 P4027 ([NOI2007] 货币兑换：坐标离散化后李超树)、CF932F (Treeumphal 李超线段树合并 $O(n \log V)$ 秒杀树上斜率优化)。

```cpp
// 动态开点李超线段树：支持在横坐标区间 [X_MIN, X_MAX]（可含负数，如 [-1e9, 1e9]）插入直线求【最小值】
// 若求【最大值】，插入 (-k, -b) 并对 query(x) 取负号即可！
const int MAXN_LC = 400005;
struct LCLine {
    ll k = 0, b = INF;
    ll eval(ll x) const { return k * x + b; }
};
struct LCNode {
    int ls = 0, rs = 0;
    LCLine ln;
} lc_tr[MAXN_LC];
ll LC_X_MIN, LC_X_MAX;
int lc_root = 0, lc_tot = 0;

void lc_init(ll xmin, ll xmax) {
    LC_X_MIN = xmin; LC_X_MAX = xmax;
    lc_root = 0; lc_tot = 0;
    lc_tr[0] = LCNode(); // 0 号空节点
}

void lc_insert(int& p, ll l, ll r, LCLine nw) {
    if (!p) { p = ++lc_tot; lc_tr[p] = {0, 0, nw}; return; }
    ll mid = l + (r - l) / 2;
    if (nw.eval(mid) < lc_tr[p].ln.eval(mid)) swap(nw, lc_tr[p].ln); // 让 p 保留中点更优的直线
    if (l == r) return;
    if (nw.eval(l) < lc_tr[p].ln.eval(l)) lc_insert(lc_tr[p].ls, l, mid, nw);
    else if (nw.eval(r) < lc_tr[p].ln.eval(r)) lc_insert(lc_tr[p].rs, mid + 1, r, nw);
}

ll lc_query(int p, ll l, ll r, ll x) {
    if (!p) return INF;
    ll res = lc_tr[p].ln.eval(x);
    if (l == r) return res;
    ll mid = l + (r - l) / 2;
    if (x <= mid) return min(res, lc_query(lc_tr[p].ls, l, mid, x));
    else return min(res, lc_query(lc_tr[p].rs, mid + 1, r, x));
}

void lc_add_line(ll k, ll b) { lc_insert(lc_root, LC_X_MIN, LC_X_MAX, {k, b}); }
ll lc_get_min(ll x) { return lc_query(lc_root, LC_X_MIN, LC_X_MAX, x); }
```

---

## Other Optimizations & Plug DP 其他 DP 优化与轮廓线/插头 DP

### binary_lifting_dp 倍增优化 DP（树上/图上 2^k 步状态合并）
- **复杂度**：跑路模型时间 $O(n^3 \log K)$、空间 $O(n^2 \log K)$（通用树/函数图倍增时间 $O((n + Q) \log M)$、空间 $O(n \log M)$）。
- **概念与特征**：当转移规则固定、步数极大（$M \le 10^{18}$）或需在序列/树上快速跳跃模拟贪心/DP 过程时，预处理从每个状态走 $2^k$ 步到达的终点与累计收益 `f[u][k], sum[u][k]`，查询时二进制拆位 $O(\log M)$ 拼凑答案。
- **做题技巧**：
  - **图上 2 的幂次步合并（洛谷 P1613 跑路）**：`can[u][v][k]` 表示 $u \to v$ 是否存在长恰好为 $2^k$ 的路径（由 `can[u][mid][k-1] && can[mid][v][k-1]` 传递闭包转移），能 1 秒跑完则新图连边权 `1` 跑最短路！
  - **树上倍增维护动态 DP 边界（洛谷 P5024 [NOIP2018] 保卫王国）**：静态树上询问强制两点选/不选的最小点覆盖——除标准 DDP 外，设 `f[u][k][0/1][0/1]` 表示 $u$ 选/不选、其 $2^k$ 级祖先选/不选时，「$2^k$ 祖先子树扣掉 $u$ 子树」中间壳层的最优值，沿 LCA 倍增合并 $O(\log n)$！
- **代表母题**：洛谷 P1613 (跑路)、P1081 ([NOIP2012] 开车旅行：链表/平衡树预处理单步去向 + 倍增统计双人轮流路程)、P5024 (保卫王国)。

```cpp
// 洛谷 P1613 跑路核心模型：2^k 步布尔可达倍增 DP + Floyd 最短路 O(n^3 log MAXK)
int power_of_two_path_dp(int n, const vector<pair<int, int>>& edges) {
    const int LOG = 60;
    vector<vector<array<bool, 61>>> reach(n + 1, vector<array<bool, 61>>(n + 1));
    vector<vector<int>> dist(n + 1, vector<int>(n + 1, 1e9));
    for (int i = 1; i <= n; i++) dist[i][i] = 0;
    for (auto& e : edges) {
        reach[e.first][e.second][0] = true;
        dist[e.first][e.second] = min(dist[e.first][e.second], 1);
    }
    for (int p = 1; p <= LOG; p++)
        for (int k = 1; k <= n; k++)
            for (int i = 1; i <= n; i++) if (reach[i][k][p - 1])
                for (int j = 1; j <= n; j++) if (reach[k][j][p - 1]) {
                    reach[i][j][p] = true;
                    dist[i][j] = min(dist[i][j], 1); // 2^p 长度路径 1 秒即可一步跑完
                }
    for (int k = 1; k <= n; k++)
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= n; j++)
                dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
    return dist[1][n];
}
```

### data_structure_dp 数据结构优化 DP（树状数组/线段树维护转移区间）
- **复杂度**：时间 $O(n \log n)$，空间 $O(n)$。
- **核心场景**：
  1. **值域偏序转移**（如带权 LIS $dp[i] = \max_{j < i, a_j < a_i} dp[j] + w_i$、二维偏序洛谷 P3287 方伯伯的玉米田用**二维树状数组**维护前缀最大值）：离散化值域后，树状数组单点取 `max`、前缀查询 `max`，时间 $O(n \log n)$。
  2. **区间代价随右端点动态变化**（如 CF833B The Bakery / 洛谷 P2605 [ZJOI2010] 基站选址）：当右端点从 $i-1$ 推进到 $i$ 时，某些前驱一段连续区间 $[0, last_i - 1]$ 的转移代价同时加上 $c_i$！用**支持区间加、全局/区间求最值的懒标记线段树**整体维护 `dp[j] + cost(j+1, i)`，右移一步仅需几次线段树区间修改！
- **代表母题**：洛谷 P2605 (基站选址)、P3287 (方伯伯的玉米田)、CF833B、CF487B (Strip：ST表/双单调队列找合法左界 + 线段树/单调队列维护 `dp`)。

```cpp
// 离散化 + 树状数组维护前缀最大值优化偏序 DP（以带正权严格上升子序列最大权和为例）O(n log n)
int bit_n;
vector<ll> bit_max; // 权值非负初值 0；若可为负初值设 -INF（下方 query 的 res 也同步改 -INF）

void bit_init(int n) { bit_n = n; bit_max.assign(n + 1, 0); }
void bit_update(int idx, ll val) {
    for (; idx <= bit_n; idx += idx & -idx) bit_max[idx] = max(bit_max[idx], val);
}
ll bit_query(int idx) {
    ll res = 0;
    for (; idx > 0; idx -= idx & -idx) res = max(res, bit_max[idx]);
    return res;
}

ll weighted_lis(vector<int> a, const vector<ll>& w) { // 0-indexed
    vector<int> vals = a;
    sort(vals.begin(), vals.end());
    vals.erase(unique(vals.begin(), vals.end()), vals.end());
    bit_init(vals.size());
    ll ans = 0;
    for (size_t i = 0; i < a.size(); i++) {
        int rk = lower_bound(vals.begin(), vals.end(), a[i]) - vals.begin() + 1;
        ll cur = bit_query(rk - 1) + w[i];
        bit_update(rk, cur);
        ans = max(ans, cur);
    }
    return ans;
}
```

### broken_profile_dp 轮廓线 DP（逐格扫描网格骨牌铺砖 O(nm 2^m)）
- **复杂度**：时间 $O(nm 2^m)$，空间 $O(2^m)$。
- **为什么轮廓线比行间状压快得多**：行间状压枚举上下两行状态是 $O(n \cdot 4^m)$（或 $3^m$），而**轮廓线 DP 逐格 `(i, j)` 推进**，轮廓线上始终只有 $m$ 个格子的凸出状态，每次只改当前第 $j$ 位，转移仅 $O(1)$ 种分支，时间严格 **$O(nm 2^m)$**！当 $n \times m \le 250$ 时不妨把**较短的一边旋转为列宽 $m$**（此时 $m \le \sqrt{250} \approx 15$），直接起飞！
- **代表母题**：$1 \times 2$ 多米诺骨牌铺满含障碍 $n \times m$ 棋盘方案数、洛谷 P2289。

```cpp
// 轮廓线 DP：用 1x2 和 2x1 骨牌不重叠铺满含障碍 n*m 网格的方案数 O(n * m * 2^m)
// grid[i][j] == '.' 表示空格需覆盖，'#' 表示障碍格不可放 (0-indexed)
ll domino_tiling_profile(int n, int m, const vector<string>& grid) {
    const int MOD = 1e9 + 7;
    // mask 第 j 位为 1 表示当前轮廓线位置已填满（上一行伸下来覆盖了，或刚横放覆盖了），为 0 表示空缺待下面竖插
    vector<int> dp(1 << m, 0), ndp(1 << m, 0);
    dp[(1 << m) - 1] = 1; // 第 0 行上方视作全部填满

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            fill(ndp.begin(), ndp.end(), 0);
            for (int mask = 0; mask < (1 << m); mask++) if (dp[mask]) {
                bool up_filled = (mask >> j) & 1;
                if (grid[i][j] == '#') {
                    // 障碍格：上方绝不能留空缺等它竖补，故 up_filled 必须为 1，且当前格标记为已填满 1
                    if (up_filled) {
                        int nxt = mask | (1 << j);
                        ndp[nxt] = (ndp[nxt] + dp[mask]) % MOD;
                    }
                } else {
                    if (!up_filled) {
                        // 上方留了空缺，当前格【必须】放竖牌下半截补齐它，填完后第 j 位变为 1
                        int nxt = mask | (1 << j);
                        ndp[nxt] = (ndp[nxt] + dp[mask]) % MOD;
                    } else {
                        // 上方已满：(1) 当前格留空等下一行竖补 -> 第 j 位置 0
                        int leave_empty = mask & ~(1 << j);
                        ndp[leave_empty] = (ndp[leave_empty] + dp[mask]) % MOD;
                        // (2) 横放骨牌连左格 (j-1)：要求 j > 0 且左格刚才留空（第 j-1 位为 0）
                        if (j > 0 && !((mask >> (j - 1)) & 1)) {
                            int horiz = mask | (1 << (j - 1)) | (1 << j);
                            ndp[horiz] = (ndp[horiz] + dp[mask]) % MOD;
                        }
                    }
                }
            }
            dp.swap(ndp);
        }
    }
    return dp[(1 << m) - 1]; // 最后一行下方不允许悬空，必须全 1
}
```

### plug_dp 插头 DP（括号表示法 + 手写哈希表求网格哈密顿回路）
- **复杂度**：时间 $O(nm \cdot S)$（$S$ 为轮廓线合法括号状态数，$m \le 12$ 时 $S \le 4.2 \times 10^4$），空间 $O(S + \text{HASH\_MOD})$。
- **核心原理（陈丹琦插头 DP 标准四进制括号表示法）**：
  - 轮廓线共有 $m + 1$ 段边界（$m$ 个下插头 + $1$ 个当前右插头）。由于网格内回路不相交，轮廓线上的连通插头配对关系**严格同构于合法括号序列**！
  - 每个插头用 2 个二进制位（四进制）编码：`0` 无插头，`1` 左括号 `(`，`2` 右括号 `)`。位运算提取第 $j$ 个插头（0-indexed）只需 `(state >> (2 * j)) & 3`（比三进制乘除法快数倍！）。
  - **有效状态极其稀疏**（$m = 12$ 时 $4^{13} = 6.7 \times 10^7$，但合法括号状态不超 $2 \times 10^4$ 个！），用**手写拉链哈希表**滚动维护非零状态。
  - **六大转移分情况口诀**（设当前格左插头为 `p`，上插头为 `q`）：
    1. **障碍格**：仅当 `p == 0 && q == 0` 时直接照搬状态；
    2. `p == 0 && q == 0`：必须新建一对连通分量，下插头置 `1`(`(`)、右插头置 `2`(`)`)；
    3. `p == 0, q != 0` 或 `p != 0, q == 0`：单插头延续，可直走或拐弯（两种去向）；
    4. `p == 1 && q == 1`：合并两个左括号，需向右扫描把 `q` 匹配的右括号 `)` 改为左括号 `(`，当前置 `(0, 0)`；
    5. `p == 2 && q == 2`：合并两个右括号，需向左扫描把 `p` 匹配的左括号 `(` 改为右括号 `)`，当前置 `(0, 0)`；
    6. `p == 2 && q == 1`：右括号接左括号自然粘合连通，直接置 `(0, 0)`；
    7. **`p == 1 && q == 2`（闭合回路！）**：左括号与它自己的右括号封口成环！**仅当到达整张网格最后一个非障碍格 `(end_x, end_y)` 时才允许封口**（防形成多个分离小环；若题目允许多个环如 P5074 则随时可封口！）。
- **代表母题**：洛谷 P5056 ([模板] 插头 DP)、P2289、P2337、P5347。

```cpp
// 洛谷 P5056 [模板] 插头 DP：含障碍 n*m (n,m <= 12) 网格单一闭合哈密顿回路计数
const int PLUG_HASH_MOD = 100003, PLUG_MAX_STATES = 100005;
int ht_head[2][PLUG_HASH_MOD], ht_nxt[2][PLUG_MAX_STATES], ht_st[2][PLUG_MAX_STATES], ht_sz[2];
ll ht_val[2][PLUG_MAX_STATES];

void ht_clear(int c) { memset(ht_head[c], 0, sizeof(ht_head[c])); ht_sz[c] = 0; }
void ht_insert(int c, int state, ll v) {
    int h = state % PLUG_HASH_MOD;
    for (int e = ht_head[c][h]; e; e = ht_nxt[c][e])
        if (ht_st[c][e] == state) { ht_val[c][e] += v; return; }
    int sz = ++ht_sz[c];
    ht_st[c][sz] = state; ht_val[c][sz] = v; ht_nxt[c][sz] = ht_head[c][h]; ht_head[c][h] = sz;
}

inline int get_plug(int s, int j) { return (s >> (j << 1)) & 3; }
inline int set_plug(int s, int j, int v) { return (s & ~(3 << (j << 1))) | (v << (j << 1)); }

ll solve_plug_dp(int n, int m, const vector<string>& grid) { // grid 为 0-indexed [0..n-1][0..m-1], '.'空 '*'障
    int ex = 0, ey = 0;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            if (grid[i - 1][j - 1] == '.') ex = i, ey = j; // 记录最后一个非障碍格
    if (!ex) return 0;

    int cur = 0;
    ht_clear(cur);
    ht_insert(cur, 0, 1);
    ll ans = 0;

    for (int i = 1; i <= n; i++) {
        // 换行移位：最右端右插头必为 0，整体左移 2 位腾出新一行最左插头 0
        for (int k = 1; k <= ht_sz[cur]; k++) ht_st[cur][k] <<= 2;
        for (int j = 1; j <= m; j++) {
            int nxt = cur ^ 1;
            ht_clear(nxt);
            for (int k = 1; k <= ht_sz[cur]; k++) {
                int s = ht_st[cur][k];
                ll v = ht_val[cur][k];
                int p = get_plug(s, j - 1), q = get_plug(s, j); // 左插头 p, 上插头 q
                int ns = set_plug(set_plug(s, j - 1, 0), j, 0); // 先清空这两位置

                if (grid[i - 1][j - 1] != '.') { // 障碍格
                    if (!p && !q) ht_insert(nxt, ns, v);
                    continue;
                }
                if (!p && !q) { // 新建左括号(1)和右括号(2)
                    if (j < m && i < n && grid[i - 1][j] == '.' && grid[i][j - 1] == '.')
                        ht_insert(nxt, set_plug(set_plug(ns, j - 1, 1), j, 2), v);
                } else if (!p || !q) { // 单插头直走或转弯
                    int plug = p | q;
                    if (i < n && grid[i][j - 1] == '.') ht_insert(nxt, set_plug(ns, j - 1, plug), v);
                    if (j < m && grid[i - 1][j] == '.') ht_insert(nxt, set_plug(ns, j, plug), v);
                } else if (p == 1 && q == 1) { // 两左括号合并：向右找匹配的 ')' 改为 '('
                    int bal = 1;
                    for (int t = j + 1; t <= m; t++) {
                        int c = get_plug(ns, t);
                        if (c == 1) bal++;
                        else if (c == 2 && --bal == 0) {
                            ht_insert(nxt, set_plug(ns, t, 1), v);
                            break;
                        }
                    }
                } else if (p == 2 && q == 2) { // 两右括号合并：向左找匹配的 '(' 改为 ')'
                    int bal = 1;
                    for (int t = j - 2; t >= 0; t--) {
                        int c = get_plug(ns, t);
                        if (c == 2) bal++;
                        else if (c == 1 && --bal == 0) {
                            ht_insert(nxt, set_plug(ns, t, 2), v);
                            break;
                        }
                    }
                } else if (p == 2 && q == 1) { // ')(' 直接接通消去
                    ht_insert(nxt, ns, v);
                } else if (p == 1 && q == 2) { // '()' 闭合回路：仅限最后一个空格且其余无插头！
                    if (i == ex && j == ey && ns == 0) ans += v;
                }
            }
            cur = nxt;
        }
    }
    return ans;
}
```

---

## Probability & Expectation DP 概率与期望 DP

> **概念与特征**：在随机状态转移图上计算某事件发生的概率或到达终止态的期望代价/步数。
> **核心做题技巧（三大黄金法则）**：
> 1. **正推概率、逆推期望**：
>    - **求概率（顺推）**：起点概率已知（`dp[start] = 1.0`），按转移概率往后刷表 `dp[v] += dp[u] * p(u -> v)`；
>    - **求期望（逆推）**：终点还需代价已知（**`dp[target] = 0`**！），设 `dp[u]` 表示**从状态 $u$ 出发走到终点还需要的期望代价**，由全期望公式直接写出精确等式：
>      $$dp[u] = \sum_{v} p(u \to v) \cdot (dp[v] + w(u \to v))$$
>      （切忌正推算期望！若正推设 `dp[u]` 为从起点到 $u$ 的期望代价，必须额外维护到达 $u$ 的概率 $P[u]$ 做条件期望加权除法，极易出错！）
> 2. **自环移项消去法**：若状态 $u$ 有概率 $p_0$ 留在原地（如抽到已集齐的卡片），直接列方程：
>    $$dp[u] = p_0 (dp[u] + c_0) + \sum_{v \ne u} p_v (dp[v] + c_v) \implies dp[u] = \frac{p_0 c_0 + \sum_{v \ne u} p_v (dp[v] + c_v)}{1 - p_0}$$
> 3. **期望线性性拆解大招**：**无论随机变量 $X_1, \dots, X_n$ 是否独立，恒有 $E(\sum X_i) = \sum E(X_i)$**！遇到求复杂总分期望（如洛谷 P3239 亚瑟王每张卡牌发动贡献、P4284 概率充电器通电元件个数），千万别把所有物品捆绑进状态，而是单独求每个元素 $i$ 产生贡献的概率 $P_i$，答案即为 $\sum w_i P_i$！
> 4. **有环随机游走**：若状态转移图存在长度 $\ge 2$ 的有向环（不满足 DAG 无后效性），将每个非终态节点的逆推等式看作**线性方程**，当状态数 $N \le 500$ 时直接用**列主元高斯消元 $O(N^3)$** 求解！（树上随机游走虽然双向有环，但可将 `dp[u]` 表示为一次函数 $k_u \cdot dp[fa] + b_u$ 自底向上树形消元 $O(n)$ 线性求解！）

### prob_expectation_basic 正推概率、逆推期望与自环移项消去
- **复杂度**：奖励关时间 $O(R \cdot K \cdot 2^K)$，空间 $O(R \cdot 2^K)$（滚动可降为 $O(2^K)$）。
- **经典母题模型**：
  - **赠券收集问题（Coupon Collector）**：$n$ 种等概率物品，已拥有 $i$ 种时抽中新品概率为 $\frac{n - i}{n}$，自环概率为 $\frac{i}{n}$。设 `dp[i]` 为已有 $i$ 种到集齐 $n$ 种的期望抽取次数：$dp[n] = 0$，$dp[i] = 1 + \frac{i}{n} dp[i] + \frac{n - i}{n} dp[i + 1] \implies dp[i] = dp[i + 1] + \frac{n}{n - i}$。
  - **状压逆推期望（洛谷 P2473 [SCOI2008] 奖励关）**：第 $i$ 轮等概率掉宝物 $k$，掉出后我们**可贪心决策吃或不吃**，故逆推时取 `max`：$dp[i][mask] = \frac{1}{K} \sum_{k=1}^K \max(dp[i+1][mask],\ dp[i+1][mask \cup \{k\}] + score_k)$！只有逆推才能自然写出最优策略的 `max`！
- **代表母题**：洛谷 P1850 ([NOIP2016] 换教室：Floyd 最短路 + 线性期望 DP)、P2473 (奖励关)、P4284 (概率充电器：换根概率 DP，对立事件算不充电概率)、P3239 (亚瑟王)、P3750 ([六省联考2017] 分手是祝愿)。

```cpp
// 1. 洛谷 P2473 [SCOI2008] 奖励关：随机事件 + 玩家最优决策 逆推期望 DP O(R * K * 2^K)
double reward_stage_expectation(int R, int K, const vector<ll>& score, const vector<int>& pre_req) {
    // R 轮，K 种宝物(0..K-1)，pre_req[c] 为吃宝物 c 必须先拥有的前置宝物掩码
    vector<vector<double>> dp(R + 2, vector<double>(1 << K, 0.0));
    for (int i = R; i >= 1; i--) { // 严格从最后一轮倒推回第 1 轮！
        for (int mask = 0; mask < (1 << K); mask++) {
            double sum = 0;
            for (int c = 0; c < K; c++) {
                double not_take = dp[i + 1][mask];
                if ((mask & pre_req[c]) == pre_req[c])
                    sum += max(not_take, dp[i + 1][mask | (1 << c)] + score[c]);
                else
                    sum += not_take;
            }
            dp[i][mask] = sum / K;
        }
    }
    return dp[1][0];
}

// 2. 模意义下期望计算（当题目要求输出期望对质数 MOD 取模时，概率 a/b 写作 a * qpow(b, MOD-2) % MOD）
ll qpow_mod(ll a, ll b, ll mod) {
    ll r = 1 % mod; a = (a % mod + mod) % mod;
    for (; b; b >>= 1, a = a * a % mod) if (b & 1) r = r * a % mod;
    return r;
}
```

### markov_gauss_dp 吸收态马尔可夫链与有环图高斯消元求期望
- **复杂度**：时间 $O(n^3)$，空间 $O(n^2)$。
- **建模规范**：有向图/无向图随机游走，终点 `dest` 为吸收态（到达即停止，故方程为 $1 \cdot E[dest] = 0$，**切勿对终点继续向外连转移边**！）。对任意非终点 $u$，方程为：
  $$E[u] - \sum_{(u, v)} p(u \to v) E[v] = \text{step\_cost}(u)$$
- **代表母题**：洛谷 P3232 ([HNOI2013] 游走：高斯消元求每个点的期望经过次数 $\to$ 算出每条边的期望经过次数，贪心给经过次数大的边赋小编号！)、P2973、CF16E。

```cpp
// 列主元高斯消元求解 N 元线性方程组 A[0..n-1][0..n] (最后一列 A[i][n] 为常数项)，返回解向量 x
vector<double> gauss_elimination(int n, vector<vector<double>> a) {
    const double EPS = 1e-10;
    for (int col = 0; col < n; col++) {
        int pivot = col;
        for (int i = col + 1; i < n; i++)
            if (fabs(a[i][col]) > fabs(a[pivot][col])) pivot = i;
        swap(a[col], a[pivot]);
        if (fabs(a[col][col]) < EPS) continue;
        for (int j = n; j >= col; j--) a[col][j] /= a[col][col]; // 归一化主元行
        for (int i = 0; i < n; i++) if (i != col && fabs(a[i][col]) > EPS) {
            double factor = a[i][col];
            for (int j = col; j <= n; j++) a[i][j] -= factor * a[col][j];
        }
    }
    vector<double> x(n);
    for (int i = 0; i < n; i++) x[i] = a[i][n];
    return x;
}

// 无向图等概率随机游走：求从每个点出发首次到达终点 dest 的期望步数 (0-indexed, O(n^3))
vector<double> random_walk_expected_steps(int n, int dest, const vector<vector<int>>& g) {
    vector<vector<double>> mat(n, vector<double>(n + 1, 0.0));
    for (int u = 0; u < n; u++) {
        mat[u][u] = 1.0;
        if (u == dest) { mat[u][n] = 0.0; continue; } // 吸收态终点 E[dest] = 0
        if (g[u].empty()) continue;
        mat[u][n] = 1.0;
        double inv_deg = 1.0 / g[u].size();
        for (int v : g[u]) mat[u][v] -= inv_deg;
    }
    return gauss_elimination(n, mat);
}
```

---

## Counting & Combinatorial DP 计数 DP 与组合数学

> **概念与特征**：统计合法结构/排列/划分的方案总数（通常取模）。与最值 DP 最大的本质区别在于：**转移划分必须严格不重不漏（互斥完备）**！
> **四大核心计数技巧**：
> 1. **钦定基准元防重法**：统计连通块、环、树或划分时，**强制讨论编号最小（或最左端）的那个元素 $1$ 所在的部分大小 $k$**，从剩余 $n-1$ 个元素中挑 $k-1$ 个与它同组 $\binom{n-1}{k-1}$，彻底消灭组间交换导致的重复计数！
> 2. **排列插入 DP（连续段 DP / 摩天楼模型）**：求满足相邻大小关系的排列数时，按数值 $1 \to n$ 从小到大依次插入，状态维护「当前形成了 $j$ 个合法连续段」，新数作为最小/最大值可「新建一段 / 贴在某段两侧 / 合并相邻两段」（如洛谷 P4448 球球的排列、CEOI 袋鼠）。
> 3. **正难则反与主元容斥**（洛谷 P5664 [CSP-S2019] Emiya 家今天的饭）：要求每列所选不超过总数 $\lfloor k/2 \rfloor$——直接记录 $m$ 列各自选了几个必炸！利用**违规列至多只有 1 列**的性质：总方案数 $-$ 枚举唯一超标列 $c$ 跑「列 $c$ 个数 $-$ 其余列个数 $> 0$」的差值背包（把两维压成差值一维，$O(n^2 m)$ 秒杀）！
> 4. **「钦定至少 $k$ 个」与二项式反演**：当「恰好 $k$ 个满足条件」难算而「钦定 $j$ 个满足、其余任选」极好通过树形/背包 DP 算出 $g(j)$ 时，套二项式反演：
>    $$f(k) = \sum_{j = k}^{n} (-1)^{j - k} \binom{j}{k} g(j) \quad \text{（特例 } k = 0 \text{ 即标准容斥：} f(0) = \sum_{j=0}^n (-1)^j g(j)\text{）}$$

### catalan_stirling 卡特兰数与第一、二类斯特林数递推
- **复杂度**：时间 $O(n^2)$，空间 $O(n^2)$。
- **卡特兰数 $C_n$**：前几项 `1, 1, 2, 5, 14, 42`。对应 $n$ 对合法括号、$n$ 个节点二叉树形态、出栈序列、凸 $n+2$ 边形三角剖分、网格不越过对角线路径。递推 $C_n = \sum_{i=0}^{n-1} C_i C_{n-1-i} = \frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n-1}$。
- **第一类无符号斯特林数 $\begin{bmatrix} n \\ k \end{bmatrix}$**：将 $n$ 个不同元素排成 $k$ 个非空**圆排列（轮换）**的方案数。新元素自成一环或插在任一旧元素后：$\begin{bmatrix} n \\ k \end{bmatrix} = \begin{bmatrix} n-1 \\ k-1 \end{bmatrix} + (n - 1)\begin{bmatrix} n-1 \\ k \end{bmatrix}$。
- **第二类斯特林数 $\begin{Bmatrix} n \\ k \end{Bmatrix}$**：将 $n$ 个不同元素划分为 $k$ 个非空**无序集合**的方案数。新元素自成一集或放入 $k$ 个旧集合之一：$\begin{Bmatrix} n \\ k \end{Bmatrix} = \begin{Bmatrix} n-1 \\ k-1 \end{Bmatrix} + k\begin{Bmatrix} n-1 \\ k \end{Bmatrix}$。重要幂转化公式：**$x^n = \sum_{k=0}^{\min(n, x)} \begin{Bmatrix} n \\ k \end{Bmatrix} k! \binom{x}{k}$**（解决树上距离 $k$ 次方和 CF1097G 等神题）！
- **代表母题**：洛谷 P5395 / P5396 / P5408 / P5409（注：$O(n \log n)$ 整行/整列求法需配合多项式 NTT 卷积）、P2606 ([ZJOI2010] 排列计数：小根堆等价于完全二叉树拓扑序计数 $dp[u] = \binom{sz[u]-1}{sz[ls]} dp[ls] dp[rs]$，注意模数可能较小需用 Lucas 定理)。

```cpp
vector<ll> cat_dp;
vector<vector<ll>> stirling_s1, stirling_s2; // 第一类(无符号)、第二类斯特林数 O(n^2) 预处理

void init_combinatorial_dp(int n, int mod = 1e9 + 7) {
    cat_dp.assign(n + 1, 0);
    stirling_s1.assign(n + 1, vector<ll>(n + 1, 0));
    stirling_s2.assign(n + 1, vector<ll>(n + 1, 0));
    cat_dp[0] = 1 % mod;
    for (int i = 1; i <= n; i++)
        for (int j = 0; j < i; j++)
            cat_dp[i] = (cat_dp[i] + cat_dp[j] * cat_dp[i - 1 - j]) % mod;

    stirling_s1[0][0] = stirling_s2[0][0] = 1 % mod;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            stirling_s1[i][j] = (stirling_s1[i - 1][j - 1] + 1LL * (i - 1) * stirling_s1[i - 1][j]) % mod;
            stirling_s2[i][j] = (stirling_s2[i - 1][j - 1] + 1LL * j * stirling_s2[i - 1][j]) % mod;
        }
    }
}
```

### inclusion_exclusion_dp 容斥 DP（硬币购物模型与正难则反主元容斥）
- **复杂度**：时间 $O(K \cdot \text{MAXS} + Q \cdot 2^K)$，空间 $O(\text{MAXS})$。
- **经典母题 1——洛谷 P1450 [HAOI2008] 硬币购物**：4 种面额 $c_{0..3}$，多组询问（$Q \le 10^5$）每次给出限购数量 $d_{0..3}$ 与总价 $S \le 10^5$，求凑出 $S$ 的方案数。若每次做多重背包 $O(QS)$ 必超时！
  - **神级转化**：先不考虑限购，跑**唯一一次完全背包**预处理无限制方案数 `dp[0..MAXS]`！每次询问用 $2^4 = 16$ 子集容斥：钦定子集 `mask` 内的硬币**违规超标**（每种先强制拿 $d_i + 1$ 枚扣掉面额，剩余随便拿即查 `dp[rem]`），奇数个违规减、偶数个加，单次询问仅 **$O(2^4) = O(1)$**！
- **经典母题 2——洛谷 P5664 Emiya 家今天的饭**：正难则反 + 差值偏移背包容斥。
- **代表母题**：洛谷 P1450 (硬币购物)、P5664 (Emiya 家今天的饭)、P3214 (卡农)、P4491 (染色：二项式反演 + NTT)、P5339 (唱、跳、rap和篮球)。

```cpp
// 洛谷 P1450 [HAOI2008] 硬币购物：完全背包预处理 + 子集容斥 O(K * MAXS + Q * 2^K)
int coin_K; // 硬币种类数 (P1450 中 K = 4)
vector<int> coin_c;
vector<ll> coin_dp; // 无数量限制的完全背包方案数

void init_coin_ie(const vector<int>& coins, int max_s) {
    coin_K = coins.size(); coin_c = coins;
    coin_dp.assign(max_s + 1, 0);
    coin_dp[0] = 1;
    for (int w : coin_c)
        for (int j = w; j <= max_s; j++)
            coin_dp[j] += coin_dp[j - w];
}

// 单次 O(2^K) 查询：每种硬币最多用 d[i] 枚，恰好凑出 S 的方案数
ll query_coin_ie(const vector<int>& d, int S) {
    ll ans = 0;
    for (int mask = 0; mask < (1 << coin_K); mask++) {
        ll rem = S;
        int bits = 0;
        for (int i = 0; i < coin_K; i++) if ((mask >> i) & 1) {
            bits++;
            rem -= 1LL * (d[i] + 1) * coin_c[i]; // 强制第 i 种至少用 d[i] + 1 枚（超标）
        }
        if (rem >= 0) ans += (bits & 1) ? -coin_dp[rem] : coin_dp[rem];
    }
    return ans;
}
```

---

## Game Theory DP 博弈论 DP

> **概念与特征**：双人公平组合游戏（ICG：双方信息公开、轮流行动、操作规则与玩家身份无关、无法行动者判负）。
> **核心定理与做题技巧**：
> 1. **必胜态 (N-position) 与必败态 (P-position) 递推定义**：
>    - 没有后继的终止态是**必败态 `P`**；
>    - **至少存在一个**后继为 `P` 的状态是**必胜态 `N`**（把必败态甩给对手）；
>    - **所有**后继全为 `N` 的状态是**必败态 `P`**（无论怎么走都送对手赢）。
> 2. **SG 函数与 Sprague-Grundy 定理**：
>    - 定义 $\text{SG}(x) = \text{mex}\{ \text{SG}(y) \mid x \to y \}$（$\text{mex}$ 为集合中未出现的最小非负整数）；$\text{SG}(x) = 0 \iff$ 必败态。
>    - **子游戏和定理**：若一次操作是在 $m$ 个互相独立的子游戏中任选一个走一步，若一个状态分裂为多个独立子游戏 $y_1, y_2$（如翻硬币/切竹子 Lasker's Nim），则该后继状态的 SG 值为 $\text{SG}(y_1) \oplus \text{SG}(y_2)$；全局总游戏的 SG 值等于各独立子游戏的异或和 $\bigoplus_{i=1}^m \text{SG}(G_i)$！异或和非 `0` 先手必胜，等于 `0` 先手必败。
> 3. **打表找规律大招**：当石子数 $N \le 10^9$ 无法直接开数组跑 SG 时，先用下方 `get_sg` 模板打出前 `1..200` 的 SG 值，90% 的博弈题 SG 值具有**周期性或二进制规律**！
> 4. **经典模型秒杀结论速查**：
>    - **标准 Nim（P2197）**：$a_1 \oplus \dots \oplus a_n \ne 0$ 先手胜；求**先手第一步必胜走法**：枚举第 $i$ 堆，设总异或和为 $X$，若 $(a_i \oplus X) < a_i$，从第 $i$ 堆拿走 $a_i - (a_i \oplus X)$ 个即可将局面变为异或和 `0`！（洛谷 P1247 取火柴游戏）
>    - **阶梯 Nim**：从第 $i$ 阶移若干石子到 $i-1$ 阶（0 阶为地面）$\iff$ **仅对所有奇数阶梯石子数做普通 Nim 异或**！
>    - **Bash 博弈**：1 堆 $n$ 个，每次取 $1..m$ 个 $\iff n \bmod (m + 1) \ne 0$ 先手胜。
>    - **威佐夫博弈（Wythoff，洛谷 P2252）**：两堆 $(a, b)\ (a \le b)$，每次从一堆取任意正数或两堆同取相同正数 $\iff$ 必败奇异局势满足 $a = \lfloor (b - a) \cdot \frac{\sqrt{5} + 1}{2} \rfloor$（注意用 `long double` 防精度丢失！）。

### sg_nim_game SG 函数记忆化求 mex 与经典公平组合博弈结论
- **复杂度**：SG 递推/记忆化时间 $O(N \cdot |M|)$、空间 $O(N + |M|)$；威佐夫博弈时间 $O(1)$、空间 $O(1)$。
- **代表母题**：洛谷 P2197 ([模板] Nim 游戏)、P1247 (取火柴游戏：输出先手第一步具体方案)、P2252 ([SHOI2002] 威佐夫博弈)、P1288 (取数游戏 II：环上找两侧最近的 `0` 距离奇偶性)、P1290 (欧几里德的游戏：辗转相除 $b \ge 2a$ 时必胜，因为先手可自由控制留给谁奇偶转换权！)。

```cpp
// 1. 通用递推/记忆化求 SG 函数模板
vector<int> sg_val;

void build_sg(int max_n, const vector<int>& moves) {
    sg_val.assign(max_n + 1, 0);
    int lim = (int)moves.size() + 2;
    vector<int> vis(lim, -1); // mex 值绝不会超过后继状态总数！用时间戳避免反复清空与爆栈
    for (int x = 0; x <= max_n; x++) {
        for (int d : moves) if (x >= d) {
            int nxt = sg_val[x - d];
            if (nxt < lim) vis[nxt] = x;
        }
        int m = 0;
        while (vis[m] == x) m++;
        sg_val[x] = m;
    }
}

// 2. 威佐夫博弈 (洛谷 P2252) 必胜判定 (1e9 范围高精度防误差，用 __int128 精确整数开方避免浮点丢失)
bool wythoff_first_win(ll a, ll b) {
    if (a > b) swap(a, b);
    __int128 d = b - a;
    __int128 target = 5 * d * d;
    ll s = (ll)sqrtl((long double)target);
    while ((__int128)(s + 1) * (s + 1) <= target) s++;
    while ((__int128)s * s > target) s--;
    ll cold_a = (ll)((d + s) / 2);
    return a != cold_a; // 不等于奇异局势则先手必胜
}
```

---

## Dynamic DP 动态 DP (DDP)

> **概念与特征**：在树形 DP 基础上引入**在线单点修改点权（或边权）并反复查询全树（或某子树）DP 最优值**（$n, Q \le 10^5 \sim 10^6$）。
> **核心推导与重链剖分架构**：
> 1. **广义矩阵乘法 `(max, +)`**：定义运算 $(A \otimes B)_{i, j} = \max_k (A_{i, k} + B_{k, j})$。因为 `max` 对加法 `+` 满足分配律 $a + \max(b, c) = \max(a + b, a + c)$，该广义矩阵乘法**严格满足结合律**，从而可以用线段树（或全局平衡二叉树 $O(n \log n)$）维护区间矩阵连乘积！
> 2. **重链剖分分离轻重儿子（以最大权独立集洛谷 P4719 为例）**：
>    - 设 $son[u]$ 为 $u$ 的唯一重儿子，定义**轻儿子汇总数组 $g[u][0/1]$**：
>      $$g[u][0] = \sum_{v \in \text{light}(u)} \max(f[v][0], f[v][1]), \qquad g[u][1] = val[u] + \sum_{v \in \text{light}(u)} f[v][0]$$
>    - 则 $u$ 与其重儿子 $v = son[u]$ 的转移刚好写成矩阵乘法（注意重链按 `dfn` 从链顶 `top` 排到链底叶子 `bot`，链顶在左、链底在右）：
>      $$\begin{bmatrix} f[u][0] \\ f[u][1] \end{bmatrix} = \begin{bmatrix} g[u][0] & g[u][0] \\ g[u][1] & -\infty \end{bmatrix} \otimes \begin{bmatrix} f[v][0] \\ f[v][1] \end{bmatrix}$$
>    - 妙处：对于重链底部的叶子（无重儿子），其矩阵 $\begin{bmatrix} 0 & 0 \\ val[bot] & -\infty \end{bmatrix}$ 的第 0 行最大值恰为 $f[bot][0]$，第 1 行最大值恰为 $f[bot][1]$！因此整条重链矩阵连乘积 $P = M_{top} \otimes \dots \otimes M_{bot}$ 满足 **$f[top][0] = \max(P_{0,0}, P_{0,1}),\ f[top][1] = \max(P_{1,0}, P_{1,1})$**！
> 3. **单点修改 $O(\log^2 n)$ 跳链更新**：修改 $u$ 的权值时，只有 $u$ 到根路径上各重链链顶 `top[u]` 对其父节点 `fa[top[u]]` 的轻儿子贡献发生变化！每次查出重链旧矩阵算旧 $f$、单点更新线段树后查新矩阵算新 $f$，把差值补偿到 `fa[top[u]]` 的转移矩阵中，继续往上跳，至多跳 $O(\log n)$ 条重链！

### dynamic_dp_hld 动态树上最大权独立集（重链剖分 + 广义矩阵线段树）
- **复杂度**：预处理时间 $O(n)$，单次修改点权并返回全树最大权独立集时间 $O(\log^2 n)$，空间 $O(n)$（若改用全局平衡二叉树 LCT 形态静态建树可去一个 $\log$ 过洛谷 P4751 百万级加强版）。
- **代表母题**：洛谷 P4719 ([模板] 动态 DP)、P4751 (动态 DP 加强版)、P5024 ([NOIP2018] 保卫王国：最小点覆盖 = 总点权 $-$ 最大独立集；强制必选点将权值改为 $+\infty$，强制不选改为 $-\infty$ 直接调下方 `modify` 秒杀！)。

```cpp
// 洛谷 P4719 [模板] 动态 DP：支持在线单点修改点权，实时返回全树最大权独立集
const ll DDP_NINF = -4e17; // 防加法下溢
struct DDPMat {
    ll a[2][2];
    DDPMat() { a[0][0] = a[0][1] = a[1][0] = a[1][1] = DDP_NINF; }
    DDPMat operator*(const DDPMat& o) const {
        DDPMat r;
        r.a[0][0] = max(a[0][0] + o.a[0][0], a[0][1] + o.a[1][0]);
        r.a[0][1] = max(a[0][0] + o.a[0][1], a[0][1] + o.a[1][1]);
        r.a[1][0] = max(a[1][0] + o.a[0][0], a[1][1] + o.a[1][0]);
        r.a[1][1] = max(a[1][0] + o.a[0][1], a[1][1] + o.a[1][1]);
        return r;
    }
};

int ddp_n, ddp_root = 1, ddp_timer = 0;
vector<ll> ddp_val;
vector<vector<int>> ddp_adj;
vector<int> ddp_fa, ddp_sz, ddp_son, ddp_top, ddp_dfn, ddp_rnk, ddp_bot; // bot[top_u]: 该重链最底端节点的 dfn
vector<array<ll, 2>> ddp_f;
vector<DDPMat> ddp_base_mat, ddp_seg;

void ddp_init(int n, const vector<ll>& init_val) {
    ddp_n = n; ddp_timer = 0; ddp_val = init_val;
    ddp_adj.assign(n + 1, {});
    ddp_fa.assign(n + 1, 0); ddp_sz.assign(n + 1, 0); ddp_son.assign(n + 1, 0);
    ddp_top.assign(n + 1, 0); ddp_dfn.assign(n + 1, 0); ddp_rnk.assign(n + 1, 0); ddp_bot.assign(n + 1, 0);
    ddp_f.assign(n + 1, {0, 0});
    ddp_base_mat.assign(n + 1, DDPMat());
    ddp_seg.assign(4 * n + 5, DDPMat());
}

void ddp_add_edge(int u, int v) { ddp_adj[u].push_back(v); ddp_adj[v].push_back(u); }

void ddp_dfs1(int u, int p) {
    ddp_fa[u] = p; ddp_sz[u] = 1;
    for (int v : ddp_adj[u]) if (v != p) {
        ddp_dfs1(v, u);
        ddp_sz[u] += ddp_sz[v];
        if (ddp_sz[v] > ddp_sz[ddp_son[u]]) ddp_son[u] = v;
    }
}

void ddp_dfs2(int u, int tp) {
    ddp_top[u] = tp; ddp_dfn[u] = ++ddp_timer; ddp_rnk[ddp_timer] = u;
    ddp_bot[tp] = max(ddp_bot[tp], ddp_timer);
    ddp_f[u][0] = 0; ddp_f[u][1] = ddp_val[u];
    ll g0 = 0, g1 = ddp_val[u];

    if (ddp_son[u]) {
        ddp_dfs2(ddp_son[u], tp);
        ddp_f[u][0] += max(ddp_f[ddp_son[u]][0], ddp_f[ddp_son[u]][1]);
        ddp_f[u][1] += ddp_f[ddp_son[u]][0];
    }
    for (int v : ddp_adj[u]) if (v != ddp_fa[u] && v != ddp_son[u]) {
        ddp_dfs2(v, v);
        ll fv = max(ddp_f[v][0], ddp_f[v][1]);
        ddp_f[u][0] += fv; ddp_f[u][1] += ddp_f[v][0];
        g0 += fv;          g1 += ddp_f[v][0];
    }
    ddp_base_mat[ddp_dfn[u]].a[0][0] = ddp_base_mat[ddp_dfn[u]].a[0][1] = g0;
    ddp_base_mat[ddp_dfn[u]].a[1][0] = g1;
    ddp_base_mat[ddp_dfn[u]].a[1][1] = DDP_NINF;
}

void ddp_seg_build(int p, int l, int r) {
    if (l == r) { ddp_seg[p] = ddp_base_mat[l]; return; }
    int mid = (l + r) >> 1;
    ddp_seg_build(p << 1, l, mid);
    ddp_seg_build(p << 1 | 1, mid + 1, r);
    ddp_seg[p] = ddp_seg[p << 1] * ddp_seg[p << 1 | 1];
}

void ddp_seg_modify(int p, int l, int r, int pos) {
    if (l == r) { ddp_seg[p] = ddp_base_mat[pos]; return; }
    int mid = (l + r) >> 1;
    if (pos <= mid) ddp_seg_modify(p << 1, l, mid, pos);
    else ddp_seg_modify(p << 1 | 1, mid + 1, r, pos);
    ddp_seg[p] = ddp_seg[p << 1] * ddp_seg[p << 1 | 1];
}

DDPMat ddp_seg_query(int p, int l, int r, int ql, int qr) {
    if (ql <= l && r <= qr) return ddp_seg[p];
    int mid = (l + r) >> 1;
    if (qr <= mid) return ddp_seg_query(p << 1, l, mid, ql, qr);
    if (ql > mid) return ddp_seg_query(p << 1 | 1, mid + 1, r, ql, qr);
    return ddp_seg_query(p << 1, l, mid, ql, qr) * ddp_seg_query(p << 1 | 1, mid + 1, r, ql, qr);
}

void ddp_build(int root = 1) {
    ddp_root = root;
    ddp_dfs1(root, 0);
    ddp_dfs2(root, root);
    ddp_seg_build(1, 1, ddp_n);
}

// 将节点 u 的权值修改为 new_w，并返回修改后全树(根 ddp_root)的最大权独立集
ll ddp_modify(int u, ll new_w) {
    ddp_base_mat[ddp_dfn[u]].a[1][0] += new_w - ddp_val[u];
    ddp_val[u] = new_w;
    while (u) {
        int tp = ddp_top[u];
        DDPMat old_m = ddp_seg_query(1, 1, ddp_n, ddp_dfn[tp], ddp_bot[tp]);
        ll old_f0 = max(old_m.a[0][0], old_m.a[0][1]);
        ll old_f1 = max(old_m.a[1][0], old_m.a[1][1]);

        ddp_seg_modify(1, 1, ddp_n, ddp_dfn[u]);

        DDPMat new_m = ddp_seg_query(1, 1, ddp_n, ddp_dfn[tp], ddp_bot[tp]);
        ll new_f0 = max(new_m.a[0][0], new_m.a[0][1]);
        ll new_f1 = max(new_m.a[1][0], new_m.a[1][1]);

        u = ddp_fa[tp];
        if (u) {
            ll dg0 = max(new_f0, new_f1) - max(old_f0, old_f1);
            ddp_base_mat[ddp_dfn[u]].a[0][0] += dg0;
            ddp_base_mat[ddp_dfn[u]].a[0][1] += dg0;
            ddp_base_mat[ddp_dfn[u]].a[1][0] += new_f0 - old_f0;
        }
    }
    DDPMat root_m = ddp_seg_query(1, 1, ddp_n, ddp_dfn[ddp_root], ddp_bot[ddp_root]);
    return max({root_m.a[0][0], root_m.a[0][1], root_m.a[1][0], root_m.a[1][1]});
}
```

---

## Hybrid DP DP 与其他算法结合

### cdq_divide_dp CDQ 分治优化高维偏序 DP O(n log^2 n)
- **复杂度**：时间 $O(n \log^2 n)$，空间 $O(n + C)$（$C$ 为第三维离散化值域）。
- **适用形式**：三维偏序最长链 / 最大权转移：
  $$dp[i] = \max_{j < i,\ b_j \le b_i,\ c_j \le c_i} \{ dp[j] \} + w_i$$
  （甚至一维无序斜率优化 DP 也可套 CDQ 分治：左半按斜率建凸包，右半按查询横坐标单调扫描切凸包！）
- **致命易错点（与普通三维偏序计数的核心差异）**：
  普通洛谷 P3810 三维偏序计数可以「先递归左半、再递归右半、最后归并排序合并」；**但 CDQ 优化 DP 绝对不行**！因为右半区间 `[mid+1, r]` 内部元素转移前，必须已经拿完左半区间 `[l, mid]` 对它们的全部最优贡献！
  因此递归顺序**铁打不动必须是**：
  1. `cdq(l, mid)`（算完左半所有正确的 `dp` 值）；
  2. 将左半 `[l, mid]` 与右半 `[mid+1, r]` 拷贝或按第二维 $b$ 排序，双指针 + 树状数组维护第三维 $c$，用左半更新右半的 `dp`（**随后清空树状数组痕迹**）；
  3. **将右半恢复按第一维（原下标）有序**，再调用 `cdq(mid + 1, r)`！
- **代表母题**：洛谷 P3810 (三维偏序改编求最长偏序链)、P3769 ([CH弱省胡策R2] TATT 四维偏序 DP)、P2487 ([SDOI2011] 拦截导弹：三维 LIS 最长长度及每个点在最长链上的概率)。

```cpp
// CDQ 分治优化三维偏序 DP：求满足 (i_prev < i && b_prev <= b_i && c_prev <= c_i) 的最大权上升链 O(n log^2 n)
// 输入 items 需预先按第一维 a 排好序（若存在三元组完全相同需先去重合并权值或微调比较器，且要求 c >= 1）
struct CDQItem { int id, b, c; ll w; }; // id 为按第一维排好后的 1..n 顺序编号
int cdq_n, cdq_max_c;
vector<CDQItem> cdq_p, cdq_tmp;
vector<ll> cdq_dp, cdq_bit;

void cdq_bit_upd(int x, ll v) { for (; x <= cdq_max_c; x += x & -x) cdq_bit[x] = max(cdq_bit[x], v); }
ll cdq_bit_qry(int x) { ll r = 0; for (; x > 0; x -= x & -x) r = max(r, cdq_bit[x]); return r; }
void cdq_bit_clr(int x) { for (; x <= cdq_max_c; x += x & -x) cdq_bit[x] = 0; } // O(log C) 精准还原，严禁 memset！

void cdq_solve(int l, int r) {
    if (l == r) return;
    int mid = (l + r) >> 1;
    cdq_solve(l, mid); // 1. 必须先递归算出左半区间的最终 dp 值！

    // 2. 拷贝 [l..r] 到 tmp，左右两半分别按第二维 b 升序排列
    for (int i = l; i <= r; i++) cdq_tmp[i] = cdq_p[i];
    auto cmp_b = [](const CDQItem& x, const CDQItem& y) { return x.b < y.b; };
    sort(cdq_tmp.begin() + l, cdq_tmp.begin() + mid + 1, cmp_b);
    sort(cdq_tmp.begin() + mid + 1, cdq_tmp.begin() + r + 1, cmp_b);

    int i = l;
    for (int j = mid + 1; j <= r; j++) {
        while (i <= mid && cdq_tmp[i].b <= cdq_tmp[j].b) {
            cdq_bit_upd(cdq_tmp[i].c, cdq_dp[cdq_tmp[i].id]);
            i++;
        }
        cdq_dp[cdq_tmp[j].id] = max(cdq_dp[cdq_tmp[j].id], cdq_bit_qry(cdq_tmp[j].c) + cdq_tmp[j].w);
    }
    for (int k = l; k < i; k++) cdq_bit_clr(cdq_tmp[k].c); // 撤销树状数组修改

    // 3. p[mid+1..r] 原本从未被打乱（仍按 id 有序），直接安全递归右半！
    cdq_solve(mid + 1, r);
}

ll solve_cdq_3d_dp(const vector<CDQItem>& items, int max_c_val) {
    cdq_n = items.size(); cdq_max_c = max_c_val;
    if (!cdq_n) return 0;
    cdq_p.resize(cdq_n + 1); cdq_tmp.resize(cdq_n + 1);
    cdq_dp.assign(cdq_n + 1, 0); cdq_bit.assign(cdq_max_c + 1, 0);
    for (int i = 1; i <= cdq_n; i++) {
        cdq_p[i] = items[i - 1];
        cdq_p[i].id = i;
        cdq_dp[i] = cdq_p[i].w; // 至少可自成长度为 1 的起点
    }
    cdq_solve(1, cdq_n);
    return *max_element(cdq_dp.begin() + 1, cdq_dp.end());
}
```

### cdq_fft_and_memo 分治 FFT 半在线卷积、最小割建模与通用哈希记忆化搜索
- **复杂度**：分治 FFT 时间 $O(n \log^2 n)$、空间 $O(n)$；阶梯轮廓线记忆化时间 $O(\binom{n+m}{n} \cdot n)$、空间 $O(\binom{n+m}{n})$。
- **1. 分治 FFT / NTT（半在线卷积优化 DP）**：
  - **形式**：$f[i] = \sum_{j = 1}^{i} f[i - j] \cdot g[j]$（即 $f[i] = \sum_{k = 0}^{i - 1} f[k] \cdot g[i - k]$），已知序列 $g[1..n]$ 与初值 $f[0]$，求 $f[1..n]$（常见于连通图计数、生成函数 $\exp / \ln$ 递推）。
  - **做法**：同上面 CDQ 思想——先递归 `cdq_ntt(l, mid)` 算出 `f[l..mid]`，然后将长度 $mid - l + 1$ 的多项式 $A(x) = f[l..mid]$ 与长度 $r - l + 1$ 的多项式 $B(x) = g[0..r-l]$ 做一次 FFT/NTT 卷积（长度仅与区间长 $r - l$ 成正比！），将卷出的系数累加到右半 `f[mid+1..r]`，最后再递归 `cdq_ntt(mid+1, r)`。总时间 $T(n) = 2T(n/2) + O(n \log n) = O(n \log^2 n)$（配合你的多项式板子 `FTT / FTTMOD` 直接调用卷积接口即可）。
- **2. DP 与网络流最小割转换速查**：
  - **最大权闭合子图 / 二元冲突选择**（选 $u$ 获利 $v_u$，若选 $u$ 必须选 $v$，或同时选/不选产生协同收益/惩罚）：当图存在一般环路无法做树形/状压 DP 时，令**总正收益减去最小割**！源点 $S$ 连正收益，负代价连汇点 $T$，强制依赖关系连容量 `INF` 的有向边，跑 `dinic` 求最小割。
  - **最长上升子序列分层图最小割**（如给定删除代价删最少权点破坏所有 LIS）：先跑 DP 算出每个点的 `dp[i]`，若 $j < i,\ a_j < a_i$ 且 `dp[j] + 1 == dp[i]` 则连有向边，拆点赋点权跑 `1 -> L` 分层最小割！
- **3. 复杂状态哈希记忆化搜索（博弈棋盘 / 智慧珠 / 一双木棋洛谷 P4363 轮廓折线压缩）**：
  - 当网格/博弈合法状态呈阶梯轮廓（如九省联考 P4363 一双木棋：$n \times m \le 10 \times 10$ 左上角阶梯轮廓线共走 $n$ 步下、$m$ 步右，总状态数仅为 $\binom{n+m}{n} = \binom{20}{10} = 184756$！），用 `0/1` 序列压成一个 $20$ 位整数作为键，直接记忆化搜索（兼具 Minimax Alpha-Beta 博弈最值）比手写拓扑递推简单十倍！

```cpp
// 1. 分治 FFT/NTT 半在线卷积框架：已知 g[1..n] 和 f[0]，求 f[i] = sum_{k=0}^{i-1} f[k] * g[i-k] (mod P)
// 需传入外部多项式乘法函数 poly_mul(A, B) -> C (例如直接对接标准库 Polynomials 模块)
void semi_online_convolution_dp(int n, vector<ll>& f, const vector<ll>& g, ll mod,
                                function<vector<ll>(const vector<ll>&, const vector<ll>&)> poly_mul) {
    function<void(int, int)> cdq = [&](int l, int r) {
        if (l == r) return;
        int mid = (l + r) >> 1;
        cdq(l, mid);
        vector<ll> A(f.begin() + l, f.begin() + mid + 1);
        vector<ll> B(g.begin(), g.begin() + (r - l + 1));
        B[0] = 0; // B[0] 置 0
        vector<ll> C = poly_mul(A, B);
        for (int i = mid + 1; i <= r && i - l < (int)C.size(); i++)
            f[i] = (f[i] + C[i - l]) % mod;
        cdq(mid + 1, r);
    };
    cdq(0, n);
}

// 2. 阶梯轮廓线编码 + 记忆化搜索框架（以洛谷 P4363 [九省联考2018] 一双木棋博弈 DP 为模板）
// n 行 m 列阶梯数组 h[0..n-1] (满足 m >= h[0] >= h[1] >= ... >= h[n-1] >= 0)，完美双射为 n+m 位二进制数！
int yd_n, yd_m;
vector<vector<ll>> yd_A, yd_B; // 先手得分矩阵 A，后手得分矩阵 B (求先手得分 - 后手得分的最大值)
unordered_map<int, ll> yd_memo;

int yd_encode(const vector<int>& h) {
    // 从左下角 (n, 0) 走到右上角 (0, m)：向右走记 0，向上走记 1，恰有 m 个 0 和 n 个 1
    int mask = 0, bit = 0, cur_w = 0;
    for (int i = yd_n - 1; i >= 0; i--) {
        while (cur_w < h[i]) { cur_w++; bit++; } // 向右走填 0
        mask |= (1 << bit); bit++;               // 向上走填 1
    }
    return mask;
}

ll yd_dfs(vector<int>& h, int step) {
    if (step == yd_n * yd_m) return 0;
    int key = yd_encode(h);
    auto it = yd_memo.find(key);
    if (it != yd_memo.end()) return it->second;

    bool first_turn = (step % 2 == 0); // 偶步先手最大化差值，奇步后手最小化差值
    ll best = first_turn ? -INF : INF;
    for (int i = 0; i < yd_n; i++) {
        // 第 i 行可继续向右放棋子的充要条件：h[i] < m 且 (i == 0 或 h[i] < h[i-1])
        if (h[i] < yd_m && (i == 0 || h[i] < h[i - 1])) {
            int j = h[i];
            h[i]++;
            ll nxt = yd_dfs(h, step + 1);
            if (first_turn) best = max(best, nxt + yd_A[i][j]);
            else            best = min(best, nxt - yd_B[i][j]);
            h[i]--;
        }
    }
    return yd_memo[key] = best;
}

ll solve_young_diagram(int n, int m, const vector<vector<ll>>& a, const vector<vector<ll>>& b) {
    yd_n = n; yd_m = m; yd_A = a; yd_B = b;
    yd_memo.clear(); yd_memo.reserve(200000);
    vector<int> h(n, 0);
    return yd_dfs(h, 0);
}
```
