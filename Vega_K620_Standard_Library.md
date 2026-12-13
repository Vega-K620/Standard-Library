# Vega_K620_Standard_Library
## c++14
### 备忘录
```
1. 动态数组 & 字符串 (Sequence Containers)
vector vector<int> v;
v.push_back(x) : 尾部插入
v.pop_back() : 尾部弹出
v.size() : 返回当前元素个数
v.clear() : 清空容器
v.resize(n) : 强制调整大小
v.begin(), v.end() : 迭代器开头/末尾
string string s;
s.substr(pos, len) : 从 pos 开始截取长度为 len 的子串
s.find(str) : 查找子串，找不到返回 string::npos
s.push_back(char) : 末尾添加字符
s.append(str) : 末尾拼接字符串

2. 集合与映射 (Associative Containers)
set set<int> s;
特点：有序、去重（底层红黑树）
s.insert(x), s.erase(x) : 插入/删除
s.find(x) : 返回迭代器，找不到返回 s.end()
s.count(x) : 返回 x 出现的次数（在 set 中只有 0 或 1）
s.lower_bound(x) : 返回第一个 >= x 的迭代器
unordered_set unordered_set<int> us;
特点：无序、去重（底层哈希表，平均 O(1) 查找）
multiset multiset<int> ms;
特点：有序、不去重（允许重复元素）
注意：ms.erase(val) 会删掉所有等于 val 的元素；只删一个请用 ms.erase(ms.find(val))
map / unordered_map map<string, int> mp;
特点：键值对映射，mp["key"] = value 直接赋值或修改

3. 容器适配器 (Container Adapters)
priority_queue priority_queue<int> pq;默认为大根堆
自定义比较逻辑需要写仿函数
struct cmp{
    bool operator()(const T &a,const T &b)
    {
        比较逻辑（）
    }
};
pq.push(x), pq.pop(), pq.top() : 入队/出队/看堆顶
priority_queue<int, vector<int>, greater<int>> pq; : 小顶堆
deque deque<int> dq;
dq.push_front(), dq.pop_front() : 头部增删
dq.push_back(), dq.pop_back() : 尾部增删

4. 常用算法 (Algorithm)
排序与反转
sort(v.begin(), v.end()) : 升序排序
sort(v.begin(), v.end(), greater<int>()) : 降序排序
is_sorted(v.begin(),v.end()) : 是否已升排
is_sorted(v.begin(),v.end(),greater<int>()) : 是否已降排
reverse(v.begin(), v.end()) : 翻转
二分查找（必须在有序序列上使用）
lower_bound(v.begin(), v.end(), x) : 返回第一个 >= x 的迭代器
upper_bound(v.begin(), v.end(), x) : 返回第一个 > x 的迭代器
binary_search(v.begin(),v.end(),x) : 返回是否存在(实际少用，因为可以用lower_bound()结合下标查询达到，且功能更多)

其他
__gcd(a, b) : 最大公约数 (GCC 内置)
next_permutation(v.begin(), v.end()) : 生成下一个全排列(需要升序排好序使用)
prev_permutation(v.begin(),v.end()) : 生成上一个全排列(需要降序排好序使用)
max_element(v.begin(), v.end()) : 返回指向最大值的迭代器
class与struct:
使用:
1.实例化:class或struct名+定义名
2.调用:定义名.函数名
注意:如果对象是动态创建的.要改为->访问
内部同名函数是构造函数定义时自动运行，可以用于初始化
class与struct只是默认权限不同
class默认为Private(私有)
struct默认为Public(公有)
公有外部访问可以直接用.(实体)或->(指针)
```
### Complex Library 复数库
#### complex 复数运算基础（通常用于手写FFT的底层实现）
```cpp
// 使用运算符重载实现的复数库
// 时间复杂度: 单次运算 O(1)
// 空间复杂度: O(1)
#include <bits/stdc++.h>
using namespace std;
const double PI = acos(-1.0);
// 比 C++ 内置复数库快得多，因为它只包含了竞赛必需的函数
template<typename T> struct cmplx {
    T x, y; // x 是实部，y 是虚部

    // 构造函数：初始化复数 (a + bi)
    cmplx () : x(0.0), y(0.0) {}
    cmplx (T a) : x(a), y(0.0) {}
    cmplx (T a, T b) : x(a), y(b) {}

    // 重载输出流 <<：方便直接 cout << a;
    friend ostream &operator << (ostream &output, const cmplx& a) {
        if (a.y >= 0) output << a.x << "+" << a.y << "i\n";
        else output << a.x << a.y << "i\n"; // 处理虚部为负数的情况
        return output;
    }

    // 重载输入流 >>：方便直接 cin >> a; (需输入两个数，中间空格)
    friend istream &operator >> (istream &input, cmplx& a) {
        input >> a.x >> a.y;
        return input;
    }

    T get_real() const { return this->x; } // 获取实部
    T get_img() const { return this->y; }  // 获取虚部
    T norm() const { return this->x * this->x + this->y * this->y; } // 范数（模的平方）
    T abs() const { return sqrt(this->x * this->x + this->y * this->y); } // 模（长度）
    T arg() const { return atan2(this->y, this->x) * 180.0 / PI; } // 辐角（返回角度值）
    cmplx conj () const { return cmplx(this->x, -(this->y)); } // 共轭复数

    // --- 运算符重载：实现复数间的 + - * / ---

    cmplx& operator = (const cmplx& a) {
        this->x = a.x;
        this->y = a.y;
        return *this;
    }

    cmplx operator + (const cmplx& b) const {
        return cmplx(this->x + b.x, this->y + b.y);
    }

    cmplx operator - (const cmplx& b) const {
        return cmplx(this->x - b.x, this->y - b.y);
    }

    // 复数乘以标量（实数）
    cmplx operator * (const T& num) const {
        return cmplx(this->x * num, this->y * num);
    }

    // 复数乘以复数：(a+bi)(c+di) = (ac-bd) + (bc+ad)i
    cmplx operator * (const cmplx& b) const {
        return cmplx(this->x * b.x - this->y * b.y, this->y * b.x + this->x * b.y);
    }

    // 复数除以标量（实数）
    cmplx operator / (const T& num) const {
        return cmplx(this->x / num, this->y / num);
    }

    // 复数除以复数：利用共轭复数进行分母实数化
    cmplx operator / (const cmplx& b) const {
        cmplx temp(b.x, -b.y); // 取分母的共轭
        cmplx n = (*this) * temp;
        T d = b.x * b.x + b.y * b.y;
        cmplx res = n / d;
        return res;
    }

    // --- 自增/自减/复合赋值运算 ---

    cmplx& operator += (const cmplx& a) {
        this->x += a.x;
        this->y += a.y;
        return *this;
    }

    cmplx& operator -= (const cmplx& a) {
        this->x -= a.x;
        this->y -= a.y;
        return *this;
    }

    cmplx& operator *= (const T& a) {
        cmplx temp = (*this) * a;
        this->x = temp.x; this->y = temp.y;
        return *this;
    }

    cmplx& operator *= (const cmplx& a) {
        cmplx temp = (*this) * a;
        this->x = temp.x; this->y = temp.y;
        return *this;
    }

    cmplx& operator /= (const T& a) {
        cmplx temp = (*this) / a;
        this->x = temp.x; this->y = temp.y;
        return *this;
    }

    cmplx& operator /= (const cmplx& a) {
        cmplx temp = (*this) / a;
        this->x = temp.x; this->y = temp.y;
        return *this;
    }
};

//使用上述（复数）库的示例程序
int main()
{
	#ifndef ONLINE_JUDGE
		freopen("inp.txt", "r", stdin);
	#endif
    //实例化的时候再尖括号内填入类型就可以转变计算的数据类型
	cmplx<double> a, b, c;

	cin >> a >> b;
	cout << a.get_real() << " " << a.get_img() << "\n";
	cout << a;
	cout << b;

	cout << a+b;
	cout << a-b;
	cout << a*b;
	cout << a/b;

	cout << b.abs() << "\n";
	cout << b.norm() << "\n";
	cout << b.arg() << "\n";
	cout << a.conj();

	c = a;
	cout << c;
	c += b;
	cout << c;
	c -= b;
	cout << c;
	c *= b;
	cout << c;
	c /= b;
	cout << c;
	c *= 2.0;
	cout << c;
	c /= 2.5;
	cout << c;
	return 0;
}
```
### Data Structs 数据结构
#### Fenwick Tree 树状数组(也常称为BIT)
##### 2d_bit 二维树状数组
```cpp
// (v & -v)为v的lowbit
// 二维树状数组实现
// 以下实现适用于：单点更新 (Point updates) 和 区间查询 (Range queries)
// 空间复杂度: O(N * M)

const long long MAX = 1005; // 最大矩阵大小，根据题目要求修改
long long bit[MAX][MAX];    // 树状数组存储空间

// 时间复杂度: O(log N * log M) 
// 功能：在坐标 (x, y) 处增加 val 如果需要覆盖需要先读原数 (old) 然后增加 (target-old)
void update(long long x, long long y, long long val)
{
    while (x < MAX)
    {
        long long v = y;
        while (v < MAX)
        {
            bit[x][v] += val;
            v += (v & -v); // 树状数组的核心操作：低位特性
        }
        x += (x & -x);
    }
}

// 时间复杂度: O(log N * log M)
// 功能：查询从左下角 (1, 1) 到右上角 (x, y) 的矩形区域总和
long long query(long long x, long long y)
{
    long long sum = 0;
    while (x > 0)
    {
        long long v = y;
        while (v > 0)
        {
            sum += bit[x][v];
            v -= (v & -v); // 向上回溯查询
        }
        x -= (x & -x);
    }
    return sum;
}

// 功能：查询以 (x1, y1) 为左下角，(x2, y2) 为右上角的矩形区域内的值之和（包含边界）
// 限制条件：(x2, y2) 必须在 (x1, y1) 的上方或右侧，否则结果为 0
// 时间复杂度：4 * O(log N * log M) —— 即 4 次 query 调用
long long sum(long long x1, long long y1, long long x2, long long y2)
{
    if (x1 > x2 || y1 > y2) return 0;
    // 利用二维前缀和原理：大矩形 - 两个侧边矩形 + 重叠减去的小矩形
    return query(x2, y2) + query(x1-1, y1-1) - query(x2, y1-1) - query(x1-1, y2);
}
```
##### general_bit 通用树状数组（支持多种维护操作）
```cpp
// 树状数组 (Fenwick Tree)
// 适用场景：单点更新 (Point updates) 和 区间查询 (Range queries)
// 参考资料：Topcoder 经典教程
// 空间复杂度: O(n)

const long long MAX = 1e5 + 5;
long long bit[MAX];       // 注意：树状数组下标必须从 1 开始

// 时间复杂度: O(log n)
// 功能：在 idx 位置增加 val
void update(long long idx, long long val)
{
    while (idx < MAX)
    {
        bit[idx] += val;
        idx += (idx & -idx);
    }
}

// 时间复杂度: O(log n)
// 功能：查询前缀和 (从 1 到 idx 的总和)
long long query(long long idx)
{
    long long sum = 0;
    while(idx > 0)
    {
        sum += bit[idx];
        idx -= (idx & -idx);
    }
    return sum;
}

// 单点查询的优化版
// 功能：查询位置 idx 的确切值（而不是前缀和）
// 复杂度：如果 idx 是奇数则为 O(1)，最坏情况 O(log n)
long long readSingle(long long idx)
{
    long long sum = bit[idx];
    if (idx > 0)
    {
        long long z = idx - (idx & -idx);
        idx--;
        while (idx != z)
        {
            sum -= bit[idx];
            idx -= (idx & -idx);
        }
    }
    return sum;
}

// 整体缩放
// 功能：将整个数组的值除以 c
// 时间复杂度: O(n)
void scale(long long c)
{
    for (long long idx = 1; idx < MAX; ++idx) bit[idx] = bit[idx] / c;
}

// 辅助函数：获取不大于 MAX 的最大的 2 的幂次 (用于二分查找)
long long get(long long a)
{
    if (a == 0) return 0;
    // __builtin_clz 是内置函数，用于计算前导零的个数，从而快速求 log2
    long long x = 63 - __builtin_clzll(a); 
    return (1ll << x);
}

// 查找函数 版本-1 (类似二分查找)
// 时间复杂度: O(log n)
// 功能：在树状数组中寻找前缀和恰好等于 cum_freq 的下标
// 如果存在多个相同前缀和，会返回第一个遇到的匹配项
long long find(long long cum_freq)
{
    long long idx = 0;
    long long bit_mask = get(MAX-1); // 初始掩码为小于 MAX 的最大 2 的幂
    while ((idx < MAX) && (bit_mask != 0))
    {
        long long tIdx = idx + bit_mask;
        if (tIdx < MAX && cum_freq == bit[tIdx])
        return tIdx;
        else if (tIdx < MAX && cum_freq > bit[tIdx])
        {
            idx = tIdx;
            cum_freq -= bit[tIdx];
        }
        bit_mask >>= 1;
    }
    if (cum_freq != 0) return -1; // 没找到
    else return idx;
}

// 查找函数 版本-2
// 时间复杂度: O(log n)
// 功能：如果存在多个相同前缀和，该程序会返回其中【最大】的一个下标
//这在处理离散化后的权值树状数组求第 K 大/小元素时非常有用。
long long findG(long long cum_freq)
{
    long long idx = 0;
    long long bit_mask = get(MAX-1);
    while ((idx < MAX) && (bit_mask != 0))
    {
        long long tIdx = idx + bit_mask;
        if (tIdx < MAX && cum_freq >= bit[tIdx])
        {
            idx = tIdx;
            cum_freq -= bit[tIdx];
        }
        bit_mask >>= 1;
    }
    if (cum_freq != 0)
    return -1;
    else return idx;
}
```
##### range_update_point_query 区间修改，单点查询
```cpp
// 树状数组 (Fenwick Tree) 
// 适用场景：区间更新 (Range updates) 和 单点查询 (Point queries)
// 原理：利用差分数组。对差分数组求前缀和，即可得到单点的值。
// 空间复杂度: O(n)

const long long MAX = 1e5 + 10;
long long bit[MAX];       // 树状数组空间，下标从 1 开始

// 内部更新函数（标准树状数组单点更新）
// 时间复杂度: O(log n)
void update_internal(long long idx ,long long val)
{
    while (idx < MAX)
    {
        bit[idx] += val;
        idx += (idx & -idx);
    }
}

// 功能：将闭区间 [a, b] 内的所有元素都加上 val
// 原理：在差分数组中，给 a 位置加 val，在 b+1 位置减 val
// 时间复杂度: 2 * O(log n)
void update(long long a, long long b, long long val)
{
    update_internal(a, val);
    update_internal(b + 1, -val);
}

// 功能：查询位置 idx 处的当前值
// 原理：差分数组的前缀和即为当前点的原始值
// 时间复杂度: O(log n)
long long query(long long idx)
{
    long long sum = 0;
    while (idx > 0)
    {
        sum += bit[idx];
        idx -= (idx & -idx);
    }
    return sum;
}
```
##### range_update_range_query 区间修改，区间查询
```cpp
// 树状数组 (Fenwick Tree) 
// 适用场景：区间更新 (Range updates) 和 区间查询 (Range queries)
// 原理：通过维护两个树状数组 bit1 和 bit2，推导出区间和公式：
// Σ A[i] = n * Σ D[i] - Σ (i-1) * D[i] (D为差分数组)
// 空间复杂度: O(n)

const long long MAX = 1e5 + 10;
long long bit1[MAX], bit2[MAX]; // 必须开两个数组

// 内部更新函数 1：维护差分数组 D[i]
void U1(long long idx, long long x)
{
    while (idx < MAX)
    {
        bit1[idx] += x;
        idx += (idx & -idx);
    }
}

// 内部更新函数 2：维护辅助数组 (i-1) * D[i]
void U2(long long idx, long long x)
{
    while (idx < MAX)
    {
        bit2[idx] += x;
        idx += (idx & -idx);
    }
}

// 功能：将闭区间 [u, v] 内的所有元素都加上 w
// 时间复杂度：4 * O(log n)
void update(long long u, long long v, long long w)
{
    U1(u, w);
    U1(v + 1, -w);
    U2(u, w * (u - 1));
    U2(v + 1, -w * v);
}

// 内部查询函数 1：求 bit1 的前缀和
long long Q1(long long idx)
{
    long long sum = 0;
    while (idx > 0)
    {
        sum += bit1[idx];
        idx -= (idx & -idx);
    }
    return sum;
}

// 内部查询函数 2：求 bit2 的前缀和
long long Q2(long long idx)
{
    long long sum = 0;
    while (idx > 0)
    {
        sum += bit2[idx];
        idx -= (idx & -idx);
    }
    return sum;
}

// 功能：计算从 1 到 u 的前缀和
// 原理：PrefixSum(u) = Q1(u) * u - Q2(u)
long long Q3(long long u)
{
    return Q1(u) * u - Q2(u);
}

// 功能：查询闭区间 [u, v] 的区间和
// 时间复杂度：4 * O(log n)
long long query(long long u, long long v)
{
    return Q3(v) - Q3(u - 1);
}
```
#### Map 映射/哈希表
##### map 映射/哈希表
```cpp
// 混合映射表实现：针对小数值进行 O(1) 访问优化
// 原理：小范围数值直接查表 (数组)，大范围数值使用标准 map (红黑树)
// 缺点：会消耗更多内存，因为数组中有很多位置可能未被初始化
// 时间复杂度: 键值 in [0, LIM) 为 O(1)，其余为 O(log n)
// 空间复杂度: O(LIM + n)

const int MAP_LIM = 128;      // 阈值：小于 128 的键值将享受 O(1) 速度
const long long MAP_NIL = -1; // 空值标记

long long small_map[MAP_LIM];  // 用于快速访问的数组
map<long long, long long> mp;  // 用于处理大数值的备用 map

// 初始化
void map_init()
{
    mp.clear();
    for(int i = 0; i < MAP_LIM; ++i)
    {
        small_map[i] = MAP_NIL;
    }
}

// 功能：判断是否存在键值 a
bool has(long long a)
{
    if (a >= 0 && a < MAP_LIM)
    {
        return (small_map[a] != MAP_NIL);
    }
    return mp.find(a) != mp.end();
}

// 功能：获取键 a 对应的值
long long value(long long a)
{
    if (a >= 0 && a < MAP_LIM)
    {
        return small_map[a];
    }
    auto it = mp.find(a);
    if (it != mp.end()) return it->second;
    return MAP_NIL;
}

// 功能：赋值操作，将键 a 对应的值设为 b
void assign(long long a, long long b)
{
    if (a >= 0 && a < MAP_LIM)
    {
        small_map[a] = b;
    }
    else
    {
        mp[a] = b;
    }
}
```
#### RMQ (Range Minimum/Maximum Query,区间最值问题)
##### 1D 一维
###### sparse_table 稀疏表(ST表)
```cpp
// ST 表 (Sparse Table) 实现
// 适用场景：静态区间最值查询 (RMQ)，不支持修改。
// 假设说明：下标从 0 开始 (0-based indexing)
// 空间复杂度: O(N log N)

const int MAX = 1e5 + 5;
const int LIM = 18;     // 修正：ceil(log2(1e5)) 约为 17，开 18 更稳

vector<int> inp;        // 原始数组
int lg[MAX];            // 预处理 log 值，用于加速查询
int p2[LIM];            // 存储 2 的幂次 (1, 2, 4, 8...)
int rmq[LIM][MAX];      // ST 表主阵：rmq[i][j] 表示从 j 开始长度为 2^i 的区间最值

// 时间复杂度: O(N log N)
void build_rmq()
{
    int n = inp.size();
    // 1. 初始化：长度为 2^0 (即长度为 1) 的区间最值就是原数组值
    for(int i = 0; i < n; ++i) rmq[0][i] = inp[i];
    // 2. 动态规划填表
    for(int i = 1; i <= lg[n]; ++i)
    {
        int x = n - p2[i]; // 当前层循环的上界
        int y = p2[i-1];   // 上一层的步长 (2^(i-1))
        for(int j = 0; j <= x; ++j)
        {
            // 区间 [j, j + 2^i - 1] 由两个长度为 2^(i-1) 的子区间合并而来
            rmq[i][j] = max(rmq[i-1][j], rmq[i-1][j + y]);
            //如果需要改维护内容，只需要改此处与查询处的函数
            //可以维护有等幂性的处理：gcd,min,max,x&x,x|x,lcm
        }
    }
}

// 时间复杂度：O(log N)
// 功能：在st表末尾插入新元素
void st_push_back(int val)
{
    inp.push_back(val);
    int n=inp.size();
    int idx=n-1;
    
    rmq[0][idx]=val;
    
    int max_h=lg[n];
    for(int i=1;i<=max_h;i++)
    {
        int j=idx-p2[i]+1;
        if(j<0) break;
        
        int y=p2[i-1];
        rmq[i][j]=max(rmq[i-1][j],rmq[i-1][j+y]);
    }
}

// 时间复杂度: O(1)
// 功能：查询区间 [i, j] 的最大值
int query(int i, int j)
{
    if (i > j) // 容错处理
    return -1;
    
    int x = lg[j - i + 1]; // 计算覆盖该区间所需的最大的 2 的幂次
    // 核心原理：两个重叠的 2^x 区间可以完全覆盖 [i, j]
    return max(rmq[x][i], rmq[x][j - p2[x] + 1]);
}

// 预处理lg数组和p2数组
void init_rmq()
{
    lg[1]=0;
    for(int i=2;i<MAX;i++)
    {
        lg[i]=lg[i/2]+1;
    }
    p2[0]=1;
    for(int i=1;i<LIM;i++)
    {
        p2[i]=(1<<i);
    }
}
```
##### 2D 二维
###### sparse_table 稀疏表(ST表)
```cpp
// 二维 ST 表实现
// 适用场景：静态矩阵区域最值查询 (Static RMQ in 2D)
// 假设说明：下标从 0 开始 (0-based indexing)
// 空间复杂度: O(N*M * log N * log M) —— 极其吃内存！

const int MAX = 1005; // 矩阵最大 1000x1000
const int LIM = 11;   // ceil(log2(1000)) 约为 10，开 11 更稳

int inp[MAX][MAX];
int lg[MAX];
int p2[LIM];

// 【警告】：rmq[11][11][1000][1000] 如果定义在局部或全局，
// 可能会占用约 121 * 1,000,000 * 4 字节 ≈ 484MB。
// 如果 OJ 限制为 256MB，这段代码会直接 MLE！
int rmq[LIM][LIM][MAX][MAX]; 

// 时间复杂度: O(N*M * log N * log M)
void build_rmq(int n, int m)
{
    // 1. 预处理 log 数组
    for(int i = 2; i <= max(n, m); ++i) lg[i] = lg[i/2] + 1;
    for(int i = 0; i < LIM; ++i) p2[i] = 1 << i;

    // 2. 初始化：2^0 x 2^0 的小块就是原数组
    for(int i = 0; i < n; ++i)
    {
        for(int j = 0; j < m; ++j)
        {
            rmq[0][0][i][j] = inp[i][j];
        }
    }

    // 3. 动态规划填表
    // 先处理一维（行方向）
    for(int k = 0; k < n; ++k)
    {
        for(int j = 1; j <= lg[m]; ++j)
        {
            int x2 = m - p2[j], y2 = p2[j-1];
            for(int l = 0; l <= x2; ++l)
            {
                rmq[0][j][k][l] = max(rmq[0][j-1][k][l], rmq[0][j-1][k][l+y2]);
            }
        }
    }
    // 再处理一维（列方向）
    for(int i = 1; i <= lg[n]; ++i)
    {
        int x1 = n - p2[i], y1 = p2[i-1];
        for(int k = 0; k <= x1; ++k)
        {
            for(int l = 0; l < m; ++l)
            {
                rmq[i][0][k][l] = max(rmq[i-1][0][k][l], rmq[i-1][0][k+y1][l]);
            }
        }
    }
    // 最后合并处理二维
    for(int i = 1; i <= lg[n]; ++i)
    {
        int x1 = n - p2[i], y1 = p2[i-1];
        for(int k = 0; k <= x1; ++k)
        {
            for(int j = 1; j <= lg[m]; ++j)
            {
                int x2 = m - p2[j], y2 = p2[j-1];
                for(int l = 0; l <= x2; ++l)
                {
                    // 当前 2^i * 2^j 的块由 4 个 2^(i-1) * 2^(j-1) 的块合并而成
                    rmq[i][j][k][l] = max(max(rmq[i-1][j-1][k][l], rmq[i-1][j-1][k][l+y2]), 
                                          max(rmq[i-1][j-1][k+y1][l], rmq[i-1][j-1][k+y1][l+y2]));
                }
            }
        }
    }
}

// 时间复杂度 : O(1)
// (L1, R1) 是子矩阵的左上角，(L2, R2) 是子矩阵的右下角
int query(int L1, int R1, int L2, int R2)
{
    int a = L2 - L1 + 1, b = R2 - R1 + 1;
    int A = lg[a], B = lg[b];
    int P2A = p2[A], P2B = p2[B]; // 修正：原代码写成了 p2[lg[a]]-1，这是错误的
    
    // 利用 4 个 2^A * 2^B 的重叠矩形覆盖目标子矩形
    int u = max(rmq[A][B][L1][R1], rmq[A][B][L2 - P2A + 1][R1]);
    int v = max(rmq[A][B][L1][R2 - P2B + 1], rmq[A][B][L2 - P2A + 1][R2 - P2B + 1]);
    return max(u, v);
}
```
```cpp
//min，max，gcd，lcm维护方法，着重注意lcm维护方法
// 时间复杂度: 预处理 O(N log N) (含 gcd/lcm 为 O(N log N log V))，单次查询 min/max O(1)，gcd/lcm O(log V)
// 空间复杂度: O(N log N)
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int MAX=2e5+5;
const int LIM=25;

vector<int> inp;
int lg[MAX];
int p2[LIM];
int rmq_min[LIM][MAX],rmq_max[LIM][MAX],rmq_gcd[LIM][MAX],rmq_lcm[LIM][MAX];

int safe_lcm(int a,int b)
{
    if(a==0||b==0) return 0;
    int g=__gcd(a,b);
    __int128 res=(__int128)(a/g)*b;
    return res>1000000000LL?1000000000LL:(int)res;
}

void build_rmq()
{
    int n=inp.size();
    for(int i=0;i<n;i++)
    {
        rmq_min[0][i]=inp[i];
        rmq_max[0][i]=inp[i];
        rmq_gcd[0][i]=inp[i];
        rmq_lcm[0][i]=min(1000000000LL,inp[i]);
    }
    for(int i=1;i<=lg[n];i++)
    {
        int x=n-p2[i];
        int y=p2[i-1];
        for(int j=0;j<=x;j++)
        {
            rmq_min[i][j]=min(rmq_min[i-1][j],rmq_min[i-1][j+y]);
            rmq_max[i][j]=max(rmq_max[i-1][j],rmq_max[i-1][j+y]);
            rmq_gcd[i][j]=__gcd(rmq_gcd[i-1][j],rmq_gcd[i-1][j+y]);
            rmq_lcm[i][j]=safe_lcm(rmq_lcm[i-1][j],rmq_lcm[i-1][j+y]);
        }
    }
}

int query_min(int i,int j)
{
    if(i>j)return -1;
    int x=lg[j-i+1];
    return min(rmq_min[x][i],rmq_min[x][j-p2[x]+1]);
}

int query_max(int i,int j)
{
    if(i>j)return -1;
    int x=lg[j-i+1];
    return max(rmq_max[x][i],rmq_max[x][j-p2[x]+1]);
}

int query_gcd(int i,int j)
{
    if(i>j)return -1;
    int x=lg[j-i+1];
    return __gcd(rmq_gcd[x][i],rmq_gcd[x][j-p2[x]+1]);
}

int query_lcm(int i,int j)
{
    if(i>j)return -1;
    int x=lg[j-i+1];
    int a=rmq_lcm[x][i];
    int b=rmq_lcm[x][j-p2[x]+1];
    return safe_lcm(a,b);
}

void solve()
{
    int n,q;
    cin>>n>>q;
    inp.clear();
    for(int i=0;i<n;i++)
    {
        int temp;
        cin>>temp;
        inp.push_back(temp);
    }
    build_rmq();
    while(q--)
    {
        int l,r;
        cin>>l>>r;
        cout<<query_max(l-1,r-1)<<" "<<query_min(l-1,r-1)<<" "<<query_gcd(l-1,r-1)<<" "<<query_lcm(l-1,r-1)<<"\n";
    }
}

signed main()
{
    cin.tie(NULL)->sync_with_stdio(false);
    lg[1]=0;
    for(int i=2;i<MAX;i++)
    {
        lg[i]=lg[i/2]+1;
    }
    p2[0]=1;
    for(int i=1;i<LIM;i++)
    {
        p2[i]=1LL<<i;
    }
    int t=1;
    cin>>t;
    while(t--)
    {
        solve();
    }
}
```
###### seg_tree 标准线段树（单点修改，区间查询）
```cpp
// 基础线段树实现 - 区间最大/最小值查询
// 假设说明：下标从 1 开始 (1-based indexing)
// 空间复杂度: O(n) —— 实际上通常需要开 4 倍空间
// 如果要改维护内容需要同步修改建，改，查的逻辑

const int MAX = 1e5 + 5;
const int LIM = 4e5 + 5;    // 线段树数组通常建议开 MAX 的 4 倍
const int INF = 1e9;    // 用来代替 INT_MIN，防止极端数据下爆 int

int inp[MAX]; // 原始数组
int seg[LIM]; // 线段树数组

// 时间复杂度: O(n)
// 功能：递归构建线段树
void build(int t, int i, int j)//t为线段树根节点，i为数组的左边界1，j为数组的右边界n
{
    if (i == j)
    {
        seg[t] = inp[i]; // 叶子节点存放原始值
        return;
    }
    int mid = (i + j) / 2;
    build(t * 2, i, mid);     // 构建左子树
    build(t * 2 + 1, mid + 1, j); // 构建右子树
    // 如果需要更改维护内容就修改这里，可以改为gcd，min等幂等性的
    // 如果维护区间和改为seg[t]=seg[t*2]+seg[t*2+1]) 
    // 如果要维护区间积要注意是否需要取模
    seg[t] = max(seg[t * 2], seg[t * 2 + 1]); // 合并节点：取最大值
}

// 功能：查询区间 [l, r] 的最大值（均包含边界）
// 时间复杂度: O(log n)
// t固定为1，i固定为1，j固定为n，l为查询左边界，r为查询右边界
int query(int t, int i, int j, int l, int r)
{
    // 如果需要修改功能返回值需要更改，min返回INF，gcd返回0，sum返回0，积返回1
    if (i > r || j < l) return -INF; // 如果当前区间完全不在查询范围内，返回极小值
    if (l <= i && j <= r) return seg[t]; // 如果当前区间完全被包含在查询范围内，直接返回节点值
    
    int mid = (i + j) / 2;
    int u = query(t * 2, i, mid, l, r);
    int v = query(t * 2 + 1, mid + 1, j, l, r);
    // 如果改成区间和，这里必须换成 return u + v;
    return max(u, v); // 返回左右子树查询结果中的较大值
}

// 功能：将位置 p 的值修改为 v
// 时间复杂度: O(log n)
void update(int t, int i, int j, int p, int v)
{
    if (i == j)
    {
        seg[t] = v; // 修改叶子节点
        return;
    }
    int mid = (i + j) >> 1;
    if (p <= mid)
    update(t * 2, i, mid, p, v);
    else
    update(t * 2 + 1, mid + 1, j, p, v);
    // 如果需要更改维护内容就修改这里，可以改为gcd，min等幂等性的
    // 如果维护区间和改为seg[t]=seg[t*2]+seg[t*2+1]) 
    // 如果要维护区间积要注意是否需要取模
    seg[t] = max(seg[t * 2], seg[t * 2 + 1]); // 向上更新父节点 (Push Up)
}
```
##### segtree_lazy 带懒惰标记(Lazy Tag)的线段树
```cpp
// 线段树实现：区间更新 (Range Update) 和 区间查询 (Range Query)
// 使用 懒惰标记 (Lazy Propagation) 优化
// 时间复杂度: 建树 O(n)，单次区间修改/查询 O(log n)
// 空间复杂度: O(n)（开 4 倍空间）

const int MAX=1e5+5;        // 原数组最大长度
const int LIM=4e5+20;       // 线段树节点最大数量 (4 * MAX)
const long long INF=1e18;   // 【改动点 1】求最小值/最大值时需要定义无穷大/极小值

long long num[MAX];         // 原数组 (1-based)
long long seg[LIM];         // 线段树节点数组
long long lazy[LIM];        // 懒惰标记数组

/* 
 * 【改动点 2】合并左右儿子信息 (pushup)
 * - 区间和: seg[u] = seg[u << 1] + seg[u << 1 | 1];
 * - 区间最大值: seg[u] = max(seg[u << 1], seg[u << 1 | 1]);
 * - 区间最小值: seg[u] = min(seg[u << 1], seg[u << 1 | 1]);
 */
void pushup(int u)
{
    seg[u]=seg[u<<1]+seg[u<<1|1]; 
}

/* 
 * 【改动点 3】标记下传与应用 (pushdown)
 * 注意：1. 标记对当前节点值的更新方式  2. 标记与旧标记的叠加逻辑
 */
void pushdown(int u,int l,int r)
{
    if(lazy[u]!=0)
    { 
        int mid=(l+r)>>1;
        long long tag=lazy[u];

        // --- 应用给左儿子 ---
        // 区间加+求和:   seg[u << 1] += tag * (mid - l + 1);  lazy[u << 1] += tag;
        // 区间加+最值:   seg[u << 1] += tag;                 lazy[u << 1] += tag; (最值与区间长度无关)
        // 区间覆盖+求和: seg[u << 1] = tag * (mid - l + 1);   lazy[u << 1] = tag;
        // 区间覆盖+最值: seg[u << 1] = tag;                  lazy[u << 1] = tag;
        seg[u<<1]+=tag*(mid-l+1);
        lazy[u<<1]+=tag;

        // --- 应用给右儿子 ---
        seg[u<<1|1]+=tag*(r-mid);
        lazy[u<<1|1]+=tag;

        // --- 清空当前节点标记 ---
        // 加法清为 0，乘法清为 1，覆盖/赋值清为无效值 (如 -1)
        lazy[u]=0; 
    }
}

void build(int u,int l,int r)
{
    // 【改动点 4】标记初始化（加法为 0，乘法为 1，覆盖为 -1 等）
    lazy[u]=0; 
    
    if(l==r)
    {
        seg[u]=num[l];
        return;
    }
    int mid=(l+r)>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    pushup(u);
}

void update(int u,int l,int r,int ql,int qr,long long val) {
    if(ql>qr||ql>r||qr<l) return;
    if(ql<=l&&r<=qr)
    {
        /* 
         * 【改动点 5】区间完全包含时的直接更新逻辑
         * - 区间加+求和:   seg[u] += val * (r - l + 1);  lazy[u] += val;
         * - 区间加+最值:   seg[u] += val;                lazy[u] += val;
         * - 区间覆盖+求和: seg[u] = val * (r - l + 1);   lazy[u] = val;
         * - 区间覆盖+最值: seg[u] = val;                 lazy[u] = val;
         */
        seg[u]+=val*(r-l+1);
        lazy[u]+=val;
        return;
    }
    pushdown(u,l,r);
    int mid=(l+r)>>1;
    if(ql<=mid) update(u<<1,l,mid,ql,qr,val);
    if(qr>mid) update(u<<1|1,mid+1,r,ql,qr,val);
    pushup(u);
}

long long query(int u,int l,int r,int ql,int qr)
{
    if(ql>qr||ql>r||qr<l) return 0;
    if(ql<=l&&r<=qr)
    {
        return seg[u];
    }
    pushdown(u,l,r);
    int mid=(l+r)>>1;

    /* 
     * 【改动点 6】查询结果的初始化与合并
     * - 求和:   res 初始为 0,    合并方式: res += left + right
     * - 最小值: res 初始为 INF,  合并方式: res = min(res, query(...))
     * - 最大值: res 初始为 -INF, 合并方式: res = max(res, query(...))
     */
    long long res=0; 
    if(ql<=mid) res+=query(u<<1,l,mid,ql,qr);
    if(qr>mid) res+=query(u<<1|1,mid+1,r,ql,qr);
    
    return res;
}
```
#### Segment Tree 线段树进阶
##### merge_sort_tree 归并树
```cpp
// 归并树实现
// 原理：基于线段树结构，每个节点存储该区间所有元素的有序序列 (vector)
// 适用场景：查询区间内小于/大于等于某个值的元素个数

const int MAX = 1e5 + 5;
const int LIM = 4e5 + 5; // 建议依然开 4 倍空间

int a[MAX];
vector<int> seg[LIM];

// 时间复杂度 : O(n log n) —— 每一层合并的总代价是 O(n)，共 log n 层
// 空间复杂度 : O(n log n) —— 每个元素在每一层都会被存储一次
void build(int t, int i, int j)
{
    seg[t].clear();
    if (i == j)
    {
        seg[t].push_back(a[i]);
        return;
    }
    int left = t << 1, right = left | 1;
    int mid = (i + j) / 2;
    build(left, i, mid);
    build(right, mid + 1, j);
    // 使用 std::merge 将两个子节点的有序 vector 合并到父节点
    merge(seg[left].begin(), seg[left].end(), seg[right].begin(), seg[right].end(), back_inserter(seg[t]));
}

// 功能：返回区间 [l, r] 内满足 A[i] <= val 的元素个数
// 时间复杂度 : O(log^2 n) —— 线段树查询 O(log n)，每个节点内二分查找 O(log n)
int query1(int t, int i, int j, int l, int r, int val)
{
    if (i > r || j < l) return 0;
    if (l <= i && j <= r)
    {
        // 在有序 vector 中使用 upper_bound 查找第一个大于 val 的位置
        int pos = upper_bound(seg[t].begin(), seg[t].end(), val) - seg[t].begin();
        return pos;
    }
    int left = t << 1, right = left | 1;
    int mid = (i + j) / 2;
    return query1(left, i, mid, l, r, val) + query1(right, mid + 1, j, l, r, val);
}

// 功能：返回区间 [l, r] 内满足 A[i] >= val 的元素个数
// 时间复杂度 : O(log^2 n)
int query2(int t, int i, int j, int l, int r, int val)
{
    if (i > r || j < l) return 0;
    if (l <= i && j <= r)
    {
        // 使用 lower_bound 查找第一个大于等于 val 的位置
        int pos = lower_bound(seg[t].begin(), seg[t].end(), val) - seg[t].begin();
        return (int)seg[t].size() - pos;
    }
    int left = t << 1, right = left | 1;
    int mid = (i + j) / 2;
    return query2(left, i, mid, l, r, val) + query2(right, mid + 1, j, l, r, val);
}
```
##### persistent_segtree 可持久化线段树(主席树)
```cpp
// 可持久化线段树（主席树）
// 示例题目：SPOJ - MKTHNUM (静态区间第 K 小/大数)
// 内存需求：通常为 O(n log n + 4n)，建议开足够大的空间

#include <bits/stdc++.h>
using namespace std;

const int MAX = 1e5 + 5;

int compress[MAX]; // 离散化后的数组
vector<pair<int,int>> nums; // 用于辅助离散化

struct node {
    int cnt;     // 该区间内包含的元素个数
    node *lc, *rc; // 左、右子节点指针
};

node *null, *root[MAX]; // null 是空节点指针，root[i] 存储第 i 个版本（前 i 个数）的根

// 初始化：创建一个全为 0 的空树
void init()
{
    null = new node{0, NULL, NULL};
    null->lc = null;
    null->rc = null;
    root[0] = null;
}

// 时间复杂度: O(log n)
// 功能：在历史版本的基础上，插入一个新值 x，并返回新版本的根节点
node* insert(node *cur, int l, int r, int x, int val)
{
    if (l > x || r < x) return cur; // 如果不在范围内，复用旧节点
    else if (l == r)
    {
        return new node{cur->cnt + val, null, null}; // 到达叶子节点，新建
    }
    int mid = (l + r) / 2;
    // 关键点：新建一个节点，其中一个儿子指向旧版本，另一个儿子递归新建
    return new node{cur->cnt + val, insert(cur->lc, l, mid, x, val), insert(cur->rc, mid + 1, r, x, val)};
}

// 时间复杂度 : O(log n)
// 功能：通过两个版本的根节点之差（前缀和思想），找到区间第 K 小的数
int query(node *a, node *b, int l, int r, int k)
{
    if (l == r) return l;
    // 利用前缀和思想：b 版本的左子树 count 减去 a 版本的左子树 count，即为当前查询区间左侧的元素个数
    int total = b->lc->cnt - a->lc->cnt;
    int mid = (l + r) / 2;
    if (total >= k) return query(a->lc, b->lc, l, mid, k); // 左侧够 K 个，去左边找
    return query(a->rc, b->rc, mid + 1, r, k - total);   // 否则去右边找剩下的
}

int main()
{
    init();
    int n, q, x, l, r, k, idx, ans;
    if (scanf("%d %d", &n, &q) == EOF) return 0;
    for(int i = 1; i <= n; ++i)
    {
        scanf("%d", &x);
        nums.push_back({x, i});
    }
    // 1. 离散化：将大范围数值映射到 1~n
    sort(nums.begin(), nums.end());
    for(int i = 1; i <= n; ++i)
    {
        compress[nums[i-1].second] = i; 
    }

    // 2. 建树：每个位置 i 都基于 i-1 的版本进行一次 insert
    for(int i = 1; i <= n; ++i)
    {
        root[i] = insert(root[i-1], 1, n, compress[i], 1);
    }

    // 3. 回答询问
    while (q--)
    {
        scanf("%d %d %d", &l, &r, &k);
        // 查询 [l, r] 相当于 root[r] 版本减去 root[l-1] 版本
        idx = query(root[l-1], root[r], 1, n, k);
        ans = nums[idx-1].first; // 映射回原值
        printf("%d\n", ans);
    }
    return 0;
}
```
##### 李超线段树
```cpp
//李超线段树模板
//能解决一般线段树无法处理的线段加入功能
//利用几何原理实现
//查询时间复杂度𝑂(log⁡𝑛)
//插入时间复杂度𝑂(log^2 n)
//空间复杂度: O(n + V)（V 为值域，线段树开 4V）
#include<bits/stdc++.h>
using namespace std;
#define int long long

constexpr int MOD1=39989;
constexpr int MOD2=1000000000;
constexpr int MAXT=40000;
using pdi=pair<double,int>;

constexpr double eps=1e-9;

int cmp(double x,double y)
{
  if(x-y>eps) return 1;
  if(y-x>eps) return -1;
  return 0;
}

struct line{
  double k,b;
}p[100005];

int s[160005];
int cnt;

double calc(int id,int d)
{
    return p[id].b+p[id].k*d;
}

void add(int x0,int y0,int x1,int y1)
{
    cnt++;
    if(x0==x1) // 特判直线斜率不存在的情况
    {
        p[cnt].k=0,p[cnt].b=max(y0, y1);
    }
    else
    {
        p[cnt].k=1.0*(y1-y0)/(x1-x0),p[cnt].b=y0-p[cnt].k*x0;
    }
}

void upd(int root,int cl,int cr,int u)
{  // 对线段完全覆盖到的区间进行修改
    int &v=s[root],mid=(cl+cr)>>1;
    if(!v)
    {
        v=u;
        return;
    }
    int bmid=cmp(calc(u,mid),calc(v,mid));
    if(bmid==1||(!bmid&&u<v)) swap(u,v);
    if(cl==cr) return;
    int bl=cmp(calc(u,cl),calc(v,cl)),br=cmp(calc(u,cr),calc(v,cr));
    if(bl==1||(!bl&&u<v)) upd(root<<1,cl,mid,u);
    if(br==1||(!br&&u<v)) upd(root<<1|1,mid+1,cr,u);
}

void update(int root,int cl,int cr,int l,int r,int u)
{  // 定位插入线段完全覆盖到的区间
    if(l<=cl&&cr<=r)
    {
        upd(root,cl,cr,u);
        return;
    }
    int mid=(cl+cr)>>1;
    if(l<=mid) update(root<<1,cl,mid,l,r,u);
    if(mid<r) update(root<<1|1,mid+1,cr,l,r,u);
}

pdi pmax(pdi x,pdi y)
{  // pair max函数
  if(cmp(x.first,y.first)==-1)
    return y;
  else if(cmp(x.first,y.first)==1)
    return x;
  else
    return x.second<y.second?x:y;
}

pdi query(int root,int l,int r,int d)
{  // 查询
    if(r<d||d<l) return {-1e18,0};
    int mid=(l+r)>>1;
    pdi cur=s[root]?pdi{calc(s[root],d),s[root]}:pdi{-1e18,0};
    if(l==r)
    {
        return cur;
    }
    if(d<=mid) return pmax(cur,query(root<<1,l,mid,d));
    return pmax(cur,query(root<<1|1,mid+1,r,d));
}

void solve()
{
    int n,lastans=0;
    cin>>n;
    while(n--)
    {
        int op;
        cin>>op;
        if(op==1)
        {
            int x0,y0,x1,y1;
            cin>>x0>>y0>>x1>>y1;
            x0=(x0+lastans-1+MOD1)%MOD1+1,
            x1=(x1+lastans-1+MOD1)%MOD1+1;
            y0=(y0+lastans-1+MOD2)%MOD2+1,
            y1=(y1+lastans-1+MOD2)%MOD2+1;
            if(x0>x1) swap(x0,x1),swap(y0,y1);
            add(x0,y0,x1,y1);
            update(1,1,MOD1,x0,x1,cnt);
        }
        else
        {
            int x;
            cin>>x;
            x=(x+lastans-1+MOD1)%MOD1+1;
            cout<<(lastans=query(1,1,MOD1,x).second)<<endl;
        }
    }
}

signed main()
{
    cin.tie(NULL)->sync_with_stdio(false);
    int t=1;
    //cin>>t;
    while(t--)
    {
        solve();
    }
}
```
#### Stacks 栈
##### stock_span 股票跨度问题(单调栈经典应用)
```cpp
// 股票跨度问题 (Stock Span Problem)
// 原理：使用单调栈维护一个位置序列，使得栈内对应的值是单调递增/递减的
// 功能：计算每个元素向左和向右能“辐射”到的最远距离（直到遇到更大的值）
/*
这个板子除了求跨度，还可以瞬间变形成以下功能的模板：
最大矩形面积 (Largest Rectangle in Histogram)：
计算每个高度 h[i] 的左右辐射范围，面积 S = h[i] \times (left\_span[i] + right\_span[i] - 1)。
接雨水 (Trapping Rain Water)：
单调递减栈的经典应用。
*/
const int MAX = 1e5 + 5;

int a[MAX];          // 原始价格数组
int left_span[MAX];  // 左侧跨度：包含 i 在内，左侧连续小于等于 a[i] 的元素个数
int right_span[MAX]; // 右侧跨度：包含 i 在内，右侧连续小于等于 a[i] 的元素个数

// 时间复杂度: O(N) —— 每个元素最多进栈一次、出栈一次
// 空间复杂度: O(N)
void stock_span(int n)
{
    stack<int> s;

    // --- 第一步：计算左侧跨度 ---
    s.push(1);
    left_span[1] = 1;
    for(int i = 2; i <= n; ++i)
    {
        // 弹出栈中所有比当前值 a[i] 小或相等的元素
        while(!s.empty() && a[s.top()] <= a[i]) // 注意：原代码逻辑是 a[s.top()] >= a[i]，这取决于具体定义。通常 Span 是求连续小于等于的数量。
        {
            s.pop();
        }
        if (s.empty())
        {
            left_span[i] = i; // 左侧全部比它小
        }
        else
        {
            left_span[i] = i - s.top(); // 距离上一个比它大的元素的位置
        }
        s.push(i);
    }

    // 清空栈以复用
    while(!s.empty()) s.pop();

    // --- 第二步：计算右侧跨度 ---
    s.push(n);
    right_span[n] = 1;
    for(int i = n - 1; i >= 1; --i)
    {
        while(!s.empty() && a[s.top()] <= a[i])
        {
            s.pop();
        }
        if (s.empty())
        {
            right_span[i] = n - i + 1; // 右侧全部比它小
        }
        else
        {
            right_span[i] = s.top() - i;
        }
        s.push(i);
    }
}
```
#### Tries 字典树/前缀树
##### Tries 字典树/前缀树
```cpp
// 时间复杂度: 单次 insert/find O(|S|)
// 空间复杂度: O(MAXN * 26)
const int TRIE_MAX = 100005;
int nex[TRIE_MAX][26], cnt;//cnt可以统计不同前缀的数量
bool exist[TRIE_MAX];//是否存在该节点结尾的字符串

void trie_init()
{
    for(int i=0;i<=cnt;i++)
    {
        memset(nex[i],0,sizeof(nex[i]));
        exist[i]=false;
    }
    cnt=0;
}

void insert(string s)//插入字符串
{
    int p=0;
    for(int i=0;i<(int)s.size();i++)
    {
        int c=s[i]-'a';

        if(!nex[p][c])
        nex[p][c]=++cnt;
        
        p=nex[p][c];
    }
    exist[p]=true;
}

bool find(string s)//查找字符串是否存在
{
    int p=0;
    for(int i=0;i<(int)s.size();i++)
    {
        int c=s[i]-'a';
        
        if(!nex[p][c])
        return 0;

        p=nex[p][c];
    }
    return exist[p];
}


```
##### xor_max 最大异或对(01-Trie)
```cpp
// 01-Trie 实现：用于解决异或最大化与最小化问题
// 空间复杂度: O(MAX * LN)，其中 MAX 是插入数值的个数，LN 是数值的二进制位数

const int MAX = 1e5 + 5; // 预计插入的最大元素数量
const int LN = 30;       // 根据题目数值范围调整（如 10^9 需 LN=30）

// 静态数组池优化（0 号为根节点）
int ch[MAX * LN][2];
int trie_sz = 0;

// 初始化 01-Trie
void trie_init()
{
    for(int i = 0; i <= trie_sz; ++i) ch[i][0] = ch[i][1] = 0;
    trie_sz = 0;
}

// 插入一个整数 n 到 Trie 中
// 时间复杂度: O(LN)
void insert(int n)
{
    int u = 0;
    for(int i = LN - 1; i >= 0; --i)
    {
        int x = (n >> i) & 1; // 取出第 i 位的值（0 或 1）
        if (!ch[u][x])
        {
            ch[u][x] = ++trie_sz;
            ch[trie_sz][0] = ch[trie_sz][1] = 0;
        }
        u = ch[u][x];
    }
}

// 查询 Trie 中与 n 异或结果最小的值，并返回该异或结果
// 时间复杂度: O(LN)
int query_min(int n)
{
    int u = 0, ans = 0;
    for(int i = LN - 1; i >= 0; --i)
    {
        int x = (n >> i) & 1;
        // 尽量走和 n 的当前位相同的路径（相同位异或得 0，结果最小）
        if (ch[u][x])
        {
            u = ch[u][x];
        }
        else
        {
            ans ^= (1U << i); // 没得选，只能走不同的路，该位异或结果为 1
            u = ch[u][1 ^ x];
        }
    }
    return ans;
}

// 查询 Trie 中与 n 异或结果最大的值，并返回该异或结果
// 时间复杂度: O(LN)
int query_max(int n)
{
    int u = 0, ans = 0;
    for(int i = LN - 1; i >= 0; --i)
    {
        int x = (n >> i) & 1;
        // 尽量走和 n 的当前位不同的路径（不同位异或得 1，结果最大）
        if (ch[u][1 ^ x])
        {
            ans ^= (1U << i);
            u = ch[u][1 ^ x];
        }
        else
        {
            u = ch[u][x];
        }
    }
    return ans;
}
```
#### Union Find 并查集
##### union_find 并查集
```cpp
// 并查集实现（包含路径压缩与按秩合并）
// 假设说明：默认使用 1-based indexing（从 1 开始编号）
// 空间复杂度: O(n)

const int UF_MAX = 2e5 + 5;
int uf_n, set_size;
int parent[UF_MAX], uf_rank[UF_MAX];

// 初始化 n 个独立的集合
// 时间复杂度: O(n)
void uf_init(int a)
{
    uf_n = set_size = a;
    for(int i = 1; i <= uf_n; ++i)
    {
        parent[i] = i; // 初始时每个节点的父节点是自己
        uf_rank[i] = 1; // 初始集合大小/秩为 1
    }
}

// 路径压缩查找：递归查找根节点并扁平化树结构
// 时间复杂度: 接近 O(1)
int uf_find(int x)
{
    if (x != parent[x])
    {
        return parent[x] = uf_find(parent[x]);
    }
    return x;
}

// 合并两个集合
// 时间复杂度: O(α(N))，α 是反阿克曼函数
void uf_unite(int x, int y)
{
    int xroot = uf_find(x), yroot = uf_find(y);
    if (xroot != yroot)
    {
        // 按秩合并：将小的树合并到大的树下，保持树的平衡
        if (uf_rank[xroot] >= uf_rank[yroot])
        {
            parent[yroot] = xroot;
            uf_rank[xroot] += uf_rank[yroot];
        }
        else
        {
            parent[xroot] = yroot;
            uf_rank[yroot] += uf_rank[xroot];
        }
        set_size -= 1; // 连通块数量减 1
    }
}

// 返回当前连通块的总数
int uf_size() { return set_size; }

// 调试打印函数
void uf_print() {
    for(int i = 1; i <= uf_n; ++i)
        cout << i << " -> " << parent[i] << "\n";
}
```
#### 树链剖分
```cpp
/*
fa⁡(𝑥)表示结点𝑥在树上的父亲．
dep⁡(𝑥)表示结点𝑥在树上的深度．
siz⁡(𝑥)表示结点𝑥的子树的结点个数．
son⁡(𝑥)表示结点𝑥的重儿子．
top⁡(𝑥)表示结点𝑥所在重链的顶部结点（深度最小）．
dfn⁡(𝑥)表示结点𝑥的DFS序，也是其在线段树中的编号．
rnk⁡(𝑥)表示DFS序所对应的结点编号，有rnk⁡(dfn(𝑥))=𝑥
*/
/*
路径上维护
链上的DFS序是连续的，可以使用线段树、树状数组维护．
每次选择深度较大的链往上跳，直到两点在同一条链上．
同样的跳链结构适用于维护、统计路径上的其他信息．

子树维护
有时会要求，维护子树上的信息，譬如将以𝑥为根的子树的所有结点的权值增加𝑣．
在DFS搜索的时候，子树中的结点的DFS序是连续的．
每一个结点记录bottom表示所在子树连续区间末端的结点．
这样就把子树信息转化为连续的一段区间信息．

求最近公共祖先
不断向上跳重链，当跳到同一条重链上时，深度较小的结点即为LCA．
向上跳重链时需要先跳所在重链顶端深度较大的那个．
*/
// 时间复杂度: 预处理 O(n)，LCA 查询 O(log n)（配合线段树路径操作 O(log^2 n)，子树操作 O(log n)）
// 空间复杂度: O(n)
const int HLD_MAX = 2e5 + 5;
vector<int> G[HLD_MAX];
int fa[HLD_MAX], dep[HLD_MAX], siz[HLD_MAX], son[HLD_MAX];
int top[HLD_MAX], dfn[HLD_MAX], rnk[HLD_MAX], idx;

void hld_init(int n)
{
    idx = 0;
    for(int i = 0; i <= n; i++)
    {
        G[i].clear();
        son[i] = 0;
    }
}

void dfs1(int u, int f)
{
    fa[u]=f,dep[u]=dep[f]+1,siz[u]=1,son[u]=0;
    for(auto v:G[u])
    {
        if(v==f) continue;
        dfs1(v,u);
        siz[u]+=siz[v];
        if(siz[v]>siz[son[u]]) son[u]=v;
    }
}

void dfs2(int u, int ftop)
{
    top[u]=ftop,dfn[u]=++idx,rnk[idx]=u;
    if(son[u]) dfs2(son[u],ftop);
    for(auto v:G[u])
    if(v!=son[u]&&v!=fa[u]) dfs2(v,v);
}

int lca(int u,int v)
{
    while(top[u]!=top[v])
    {
        if(dep[top[u]]>dep[top[v]])
        u=fa[top[u]];
        else
        v=fa[top[v]];
    }
    return dep[u]>dep[v]?v:u;
}
```
### General 通用基础
#### __int128读入输出
```cpp
// 时间复杂度: O(log10(|x|))
// 空间复杂度: read O(1)，print 递归栈 O(log10(|x|))
using int128=__int128;

int128 read()
{
    int128 x = 0;
    int f = 1;
    int ch = getchar();
    while(ch != EOF && (ch < '0' || ch > '9'))
    {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}

void print_u128(unsigned __int128 x)
{
    if (x > 9)
    print_u128(x / 10);
    putchar(x % 10 + '0');
}

void print(int128 x)
{
    if (x < 0)
    {
        putchar('-');
        print_u128(-(unsigned __int128)x);
    }
    else
    {
        print_u128((unsigned __int128)x);
    }
}
```
#### mod_optimisation 取模优化
```cpp
#include <iostream>
#ifdef _MSC_VER
#include <immintrin.h>
#endif

/**
 * 极致优化的 64位 / 32位 除法与取模
 * 功能：计算 (x / y) 和 (x % y)，其中 x 为 64位，y 为 32位
 * 优点：比标准 C++ 的 x / y 快约 3-5 倍，直接调用硬件指令
 * 风险：必须满足 (x >> 32) < y，即高 32 位必须小于除数，否则 CPU 会抛出溢出异常
 * 时间复杂度: O(1)
 * 空间复杂度: O(1)
 */
inline void fasterLLDivMod(unsigned long long x, unsigned y, unsigned &out_d, unsigned &out_m) {
    unsigned xh = (unsigned)(x >> 32), xl = (unsigned)x;
    unsigned d, m;

    // 安全检查：如果高位大于等于除数，硬件指令会直接崩溃（SIGFPE）
    // 在 (a*b)%m 且 m 是 unsigned int 范围内时，这个条件通常是满足的
    if (xh >= y) {
        out_d = (unsigned)(x / y);
        out_m = (unsigned)(x % y);
        return;
    }

#if (defined(__GNUC__) || defined(__clang__)) && (defined(__x86_64__) || defined(__i386__))
    // 针对 GCC/Clang (Linux/Codeforces/蓝桥杯评测机)
    // 使用内联汇编直接调用 divl 指令
    asm (
        "divl %4"
        : "=a" (d), "=d" (m)    // 输出：a 寄存器存商，d 寄存器存余数
        : "d" (xh), "a" (xl), "r" (y) // 输入：d 高位，a 低位，r 任意寄存器存 y
        : "cc"                  // 告诉编译器：该指令会修改状态标志位
    );
#elif defined(_MSC_VER)
    // 针对 MSVC (Windows/Visual Studio)
    // MSVC x64 不支持 __asm 关键字，必须使用编译器内置函数
    #if defined(_M_X64)
        // 64位模式下使用内置函数 _udiv64
        d = (unsigned)_udiv64(x, y, &m);
    #else
        // 32位模式下可以使用内联汇编
        __asm {
            mov edx, xh
            mov eax, xl
            div y
            mov d, eax
            mov m, edx
        }
    #endif
#else
    // 保底方案：如果环境都不支持，使用标准 C++
    d = (unsigned)(x / y);
    m = (unsigned)(x % y);
#endif

    out_d = d;
    out_m = m;
}

// 实际竞赛中的最常用写法：快速计算 (a * b) % m
inline unsigned fast_mod(unsigned a, unsigned b, unsigned m) {
    unsigned d, res;
    fasterLLDivMod((unsigned long long)a * b, m, d, res);
    return res;
}
```
#### prefix_sums 前缀和
```cpp
// 前缀和 (Prefix Sums)
// 用于处理区间和查询相关的问题
// 注意：以下代码均假设下标从 1 开始 (1-based indexing)
// 空间复杂度: 一维 O(n)，二维 O(n * m)

// --- 一维前缀和 ---
const int MAX = 100005;

int inp[MAX];         // 原数组
long long sum[MAX];   // 前缀和数组

// 预处理函数：时间复杂度 O(n)
void build(int n) {
    sum[0] = 0;       // 初始边界设为 0
    for(int i = 1; i <= n; ++i) {
        sum[i] = sum[i-1] + inp[i]; // 当前和 = 前一个的和 + 当前元素
    }
}

// 查询函数：时间复杂度 O(1)
// 返回区间 [l, r] 内所有元素的和
long long query(int l, int r) {
    return sum[r] - sum[l-1];
}

// --- 二维前缀和 ---
const int MAX_2D = 1005;

int inp_2D[MAX_2D][MAX_2D];
long long sum_2D[MAX_2D][MAX_2D];

// 预处理函数：时间复杂度 O(n * m)
void build(int n, int m) {
    for(int i = 0; i <= n; ++i) sum_2D[i][0] = 0;
    for(int j = 0; j <= m; ++j) sum_2D[0][j] = 0;
    // 第一步：按行累加
    for(int i = 1; i <= n; ++i) {
        for(int j = 1; j <= m; ++j) {
            sum_2D[i][j] = sum_2D[i][j-1] + inp_2D[i][j];
        }
    }
    // 第二步：按列累加（最终 sum[i][j] 表示以 (1,1) 为左上角，(i,j) 为右下角的矩形和）
    for(int j = 1; j <= m; ++j) {
        for(int i = 2; i <= n; ++i) {
            sum_2D[i][j] += sum_2D[i-1][j];
        }
    }
}
/*
//递推方式实现
// 优化后的二维预处理：时间复杂度 O(n * m)
// 优点：单次扫描内存，缓存命中率高，代码简洁
void build_optimized(int n, int m) {
    for(int i = 1; i <= n; ++i) {
        for(int j = 1; j <= m; ++j) {
            // 核心递推公式：
            // 当前前缀和 = 上方 + 左方 - 左上方(重复部分) + 当前格子的值
            sum_2D[i][j] = sum_2D[i-1][j] + sum_2D[i][j-1] - sum_2D[i-1][j-1] + inp_2D[i][j];
        }
    }
}
*/
// 查询函数：时间复杂度 O(1)
// (x1, y1) 是子矩阵的左上角坐标
// (x2, y2) 是子矩阵的右下角坐标
long long query(int x1, int y1, int x2, int y2) {
    // 利用容斥原理计算子矩阵和
    return sum_2D[x2][y2] + sum_2D[x1-1][y1-1] - sum_2D[x2][y1-1] - sum_2D[x1-1][y2];
}
```
#### 莫队
##### 普通莫队
```cpp
// 作用：通过离线处理询问的处理顺序，优化询问的查询时间复杂度
// 普通莫队的两种思路：
// 1.经典排序
// 2.奇偶排序
// 经典排序：按照√n的块长度把l分为√n块，然后再对r排序，然后直接按这个顺序暴力滑动窗口
// 奇偶排序：依然分为√n块，然后奇块中r从小到大排序，偶块中r从大到小排序，然后滑动窗口
// 时间复杂度: O((n + q) * sqrt(n))（块长取 n / sqrt(q) 时为 O(n * sqrt(q))）
// 空间复杂度: O(n + q + V)

const int MO_MAXN = 2e5 + 5;
const int MO_MAXV = 1e6 + 5; // 值域上限（若值域较大需先离散化）

int mo_a[MO_MAXN];      // 原数组 (1-indexed)
int mo_cnt[MO_MAXV];    // 每个值在当前窗口中的出现次数
long long mo_ans[MO_MAXN];
int mo_block;           // 块长
long long cur_ans = 0;  // 当前窗口 [L, R] 的答案

struct MoQuery {
    int l, r, id;
} mo_q[MO_MAXN];

// 1. 经典排序比较器
bool cmp_mo_classic(const MoQuery &a, const MoQuery &b) {
    int ba = (a.l - 1) / mo_block, bb = (b.l - 1) / mo_block;
    if (ba != bb) return ba < bb;
    return a.r < b.r;
}

// 2. 奇偶排序比较器（推荐，常数优化显著）
bool cmp_mo_odd_even(const MoQuery &a, const MoQuery &b) {
    int ba = (a.l - 1) / mo_block, bb = (b.l - 1) / mo_block;
    if (ba != bb) return ba < bb;
    return (ba & 1) ? (a.r > b.r) : (a.r < b.r);
}

// 加入下标 pos 处的元素（此处以统计区间不同元素个数为例，按题意修改）
void mo_add(int pos) {
    int x = mo_a[pos];
    if (++mo_cnt[x] == 1) cur_ans++;
}

// 删除下标 pos 处的元素
void mo_del(int pos) {
    int x = mo_a[pos];
    if (--mo_cnt[x] == 0) cur_ans--;
}

// 执行离线莫队求解（n 为序列长度，q 为询问数，下标均 1-indexed）
void solve_mo(int n, int q) {
    mo_block = max(1, (int)(n / max(1.0, sqrt(q))));
    sort(mo_q + 1, mo_q + q + 1, cmp_mo_odd_even); // 可按需切换为 cmp_mo_classic

    int L = 1, R = 0; // 当前维护区间 [L, R]，初始为空区间
    cur_ans = 0;
    for (int i = 1; i <= q; ++i) {
        int ql = mo_q[i].l, qr = mo_q[i].r;
        // 注意顺序：先扩张再收缩，防止窗口区间出现 L > R + 1 导致计数变负
        while (L > ql) mo_add(--L);
        while (R < qr) mo_add(++R);
        while (L < ql) mo_del(L++);
        while (R > qr) mo_del(R--);
        mo_ans[mo_q[i].id] = cur_ans;
    }
    // 多测清理：仅撤销当前窗口 [L, R] 内的计数，避免 O(V) memset
    while (L <= R) mo_del(L++);
}
```
### Graphs 图论
#### Basics 基础
##### lca 最近公共祖先(基础版)
```cpp
// 树上点差分：统计某个节点被多少条路径覆盖
// 使用公式：diff[a]++;diff[b]++;diff[lca]--;diff[fa[lca][0]]--;
// 树上边差分：统计某条树边被多少条路径覆盖
// 使用公式：diff[a]++;diff[b]++;diff[lca] -= 2;
// 时间复杂度: 预处理 O(N log N)，单次查询 O(log N)
// 空间复杂度: O(N log N)
#include <iostream>
#include <vector>
#include <cmath>
using namespace std;

const int MAXN = 1e5 + 5;
const int LOGN = 20;

vector<int> adj[MAXN];//记录路径
int depth[MAXN];//记录深度
int fa[MAXN][LOGN];

// 1. DFS 预处理深度与 2^i 祖先（默认 1-indexed，调用 dfs(root, 0, 1)，0 作虚拟根哨兵）
void dfs(int u, int p, int d) {
    depth[u] = d;
    fa[u][0] = p;
    for (int i = 1; i < LOGN; ++i) {
        if (fa[u][i-1] != 0) {
            fa[u][i] = fa[fa[u][i-1]][i-1];
        } else {
            fa[u][i] = 0;
        }
    }
    for (int v : adj[u]) {
        if (v != p) dfs(v, u, d + 1);
    }
}

// 2. 倍增查询 LCA
int lca(int u, int v) {
    if (depth[u] < depth[v]) swap(u, v);
    
    // Step 1: 让 u 向上跳到与 v 相同的深度
    for (int i = LOGN - 1; i >= 0; --i) {
        if (depth[u] - (1 << i) >= depth[v]) {
            u = fa[u][i];
        }
    }
    
    if (u == v) return u;
    
    // Step 2: u 和 v 一起向上跳，直到位于 LCA 的正下方
    for (int i = LOGN - 1; i >= 0; --i) {
        if (fa[u][i] != fa[v][i]) {
            u = fa[u][i];
            v = fa[v][i];
        }
    }
    
    return fa[u][0]; // 它们的父节点即为 LCA
}
```
##### lca 最近公共祖先(终极版)
```cpp
// 用于计算树中两个节点的 LCA（最近公共祖先）的程序
// 也可以用于查找两个节点之间的路径
// 参考自：https://www.topcoder.com/community/data-science/data-science-tutorials/range-minimum-query-and-lowest-common-ancestor/
// 空间复杂度: O(V log V)
#include <bits/stdc++.h>
using namespace std;

const int MAX = 1e5 + 2;     // 最大节点数
const int LIM = 18;          // ST 表的第一维（2^18 > 2 * 10^5）

vector<int> adj[MAX];        // 邻接表
int par[MAX];               // 存储父节点
int euler[MAX*2];           // 欧拉序列（DFS 遍历顺序）
int level[MAX*2];           // 欧拉序列中每个位置对应的节点深度
int height[MAX];            // 每个节点的深度
int subtree[MAX];           // 以该节点为根的子树大小
int occur[MAX];             // 每个节点在欧拉序列中首次出现的位置
int cnt;                    // 欧拉序列计时器

// DFS 遍历：时间复杂度 O(V + E)
void dfs_lca(int u, int p, int l) {
    par[u] = p;
    height[u] = l;
    subtree[u] = 1;
    occur[u] = cnt;         // 记录节点 u 首次出现的位置
    level[cnt] = height[u];
    euler[cnt++] = u;       // 将 u 加入欧拉序列
    for(auto v : adj[u]) {
        if (v != p) {
            dfs_lca(v, u, l+1);
            level[cnt] = height[u]; // 回溯时再次记录深度
            euler[cnt++] = u;       // 回溯时再次将父节点加入序列
            subtree[u] += subtree[v];
        }
    }
}

int lg[MAX*2];              // 预处理 log2 的值
int rmq[LIM+1][MAX*2];      // ST 表（Sparse Table）用于 RMQ

void init(int n) {
    static bool lg_done = false;
    // 预处理 log 数组，加速后续计算
    if (!lg_done) {
        for(int i = 2; i < 2*MAX; ++i) {
            lg[i] = lg[i/2] + 1;
        }
        lg_done = true;
    }
    // 初始化 ST 表的第一层
    for(int i = 1; i <= n; ++i) {
        rmq[0][i] = i;
    }
}

// 预处理 ST 表：时间复杂度 O(V log V)
void build_rmq(int n) {
    init(n);
    for(int i = 1; i <= lg[n]; ++i) {
        int x = n - (1<<i) + 1, y = (1<<(i-1));
        for(int j = 1; j <= x; ++j) {
            // 存储深度最小的节点在欧拉序列中的下标
            if (level[rmq[i-1][j]] < level[rmq[i-1][j+y]]) {
                rmq[i][j] = rmq[i-1][j];
            }
            else {
                rmq[i][j] = rmq[i-1][j+y];
            }
        }
    }
}

// 经典的区间最小值查询 (RMQ)：时间复杂度 O(1)
int query(int i, int j) {
    int x = lg[j-i+1];
    if (level[rmq[x][i]] < level[rmq[x][j-(1<<x)+1]]) {
        return rmq[x][i];
    }
    else {
        return rmq[x][j-(1<<x)+1];
    }
}

// LCA 查询：时间复杂度 O(1)
int lca(int x, int y) {
    // 确保 x 是序列中先出现的
    if (occur[x] > occur[y]) {
        swap(x, y);
    }
    // LCA 就是欧拉序列中从 occur[x] 到 occur[y] 之间深度最小的节点
    return euler[query(occur[x], occur[y])];
}

// 预处理 LCA 的入口函数
void init_lca(int n, int root = 1) {
    cnt = 1;
    dfs_lca(root, -1, 0);
    build_rmq(cnt - 1);
}

// 获取两点之间的路径：时间复杂度 O(路径长度)
vector<int> get_path(int x, int y) {
    vector<int> path, temp;
    int w = lca(x, y);      // 先找到最近公共祖先
    // 向上爬到 LCA
    while (x != w) {
        path.push_back(x);
        x = par[x];
    }
    // 处理另一条路径
    while(y != w) {
        temp.push_back(y);
        y = par[y];
    }
    path.push_back(w);      // 加入 LCA
    // 将第二条路径反转后接上
    for(int i=temp.size()-1; i>=0; --i) {
        path.push_back(temp[i]);
    }
    return path;
}

int main() {
    int n, x, y;
    if (scanf("%d", &n) != EOF) {
        for(int i=1; i<n; ++i) {
            scanf("%d %d", &x, &y);
            adj[x].push_back(y);
            adj[y].push_back(x);
        }
        init_lca(n);
    }

    return 0;
}
```
##### lca 最近公共祖先(状压)
```cpp
// 增加val数组维护按位或，在求lca的同时可以将路径按位或的值返回
// 按位与同样适用（按位与时 ans 初值需设为全 1）
// 时间复杂度: 预处理 O(N log N)，单次查询 O(log N)
// 空间复杂度: O(N log N)
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int MAXN=1e5+5;
const int LOGN=20;

int n,m;
vector<int> num;
vector<vector<int>> adj;
vector<vector<int>> fa;
vector<vector<unsigned long long>> val;
vector<int> dep;

void dfs(int u,int p,int d)
{
    dep[u]=d;
    fa[u][0]=p;
    val[u][0]=(1ULL<<num[u]);
    for(int i=1;i<LOGN;i++)
    {
        if(fa[u][i-1]!=0)
        {
            fa[u][i]=fa[fa[u][i-1]][i-1];
            val[u][i]=val[u][i-1]|val[fa[u][i-1]][i-1];
        }
        else
        {
            fa[u][i]=0;
            val[u][i]=val[u][i-1];
        }
    }
    for(int v:adj[u])
    {
        if(v!=p)dfs(v,u,d+1);
    }
}

unsigned long long lca(int u,int v)
{
    unsigned long long ans=0;
    if(dep[u]<dep[v])swap(u,v);
    for(int i=LOGN-1;i>=0;i--)
    {
        if(dep[u]-(1<<i)>=dep[v])
        {
            ans|=val[u][i];
            u=fa[u][i];
        }
    }
    if(u==v)
    {
        ans|=val[u][0];
        return ans;
    }
    for(int i=LOGN-1;i>=0;i--)
    {
        if(fa[u][i]!=fa[v][i])
        {
            ans|=val[u][i];
            ans|=val[v][i];
            u=fa[u][i];
            v=fa[v][i];
        }
    }
    ans|=val[u][0]|val[v][0]|val[fa[u][0]][0];
    return ans;
}

void solve()
{
    int n,q;
    cin>>n>>q;
    num.assign(n+1,0);
    adj.assign(n+1,vector<int> ());
    fa.assign(n+1,vector<int> (LOGN,0));
    val.assign(n+1,vector<unsigned long long> (LOGN,0));
    dep.assign(n+1,0);
    for(int i=1;i<=n;i++)
    {
        cin>>num[i];
    }
    for(int i=1;i<=n-1;i++)
    {
        int a,b;
        cin>>a>>b;
        adj[a].push_back(b);
        adj[b].push_back(a);
    }
    dfs(1,0,1);
    for(int i=0;i<q;i++)
    {
        int a,b;
        cin>>a>>b;
        unsigned long long temp=lca(a,b);
        int cnt=__builtin_popcountll(temp);
        cout<<cnt<<"\n";
    }
}

signed main()
{
    cin.tie(NULL)->sync_with_stdio(false);
    int t=1;
    cin>>t;
    while(t--)
    {
        solve();
    }
}
```
##### topological_sort 拓扑排序
```cpp
// 使用 栈(Stack) 和 DFS(深度优先搜索) 实现拓扑排序
// 时间复杂度：O(V + E)，其中 V 为顶点数，E 为边数
// 空间复杂度：O(V + E)

const int MAX = 2e5 + 5; // 最大节点数

int topo_V;
vector<int> adj[MAX];          // 邻接表
stack<int> topo_S;             // 用于存储完成 DFS 的节点
int vis_state[MAX];            // 访问状态：0 未访问，1 在递归栈中（判环），2 已完成
vector<int> topological_order; // 存储最终生成的拓扑序列

// 清空图：重置邻接表
void topo_clear(int n) {
    topo_V = n;
    for(int i = 1; i <= topo_V; ++i) {
        adj[i].clear();
    }
    topological_order.clear();
}

// 添加有向边：从 a 指向 b
void topo_add_edge(int a, int b) {
    adj[a].push_back(b);
}

// DFS 核心函数（返回 false 表示检测到有向环）
bool topo_dfs(int u) {
    vis_state[u] = 1;
    for(size_t i = 0; i < adj[u].size(); ++i) {
        int v = adj[u][i];
        if (vis_state[v] == 1) return false; // 检测到环
        if (vis_state[v] == 0 && !topo_dfs(v)) return false;
    }
    vis_state[u] = 2;
    // 当节点 u 的所有邻居节点都访问完毕后，将 u 压入栈中
    // 这保证了被依赖的节点总是后入栈，从而在弹出时先输出
    topo_S.push(u);
    return true;
}

// 执行拓扑排序（返回 true 表示成功，false 表示图中有环）
bool topo_sort(int n) {
    topo_V = n;
    topological_order.clear();
    while(!topo_S.empty()) topo_S.pop();
    for(int i = 1; i <= topo_V; ++i) vis_state[i] = 0;

    for(int i = 1; i <= topo_V; ++i) {
        if(vis_state[i] == 0) {
            if (!topo_dfs(i)) return false;
        }
    }
    // 将栈中的节点依次弹出，得到正向的拓扑序列
    while(!topo_S.empty()) {
        topological_order.push_back(topo_S.top());
        topo_S.pop();
    }
    return true;
}

// 打印结果
void topo_print() {
    for(size_t i = 0; i < topological_order.size(); ++i) {
        printf("%d ", topological_order[i]);
    }
    printf("\n");
}
```
##### triangles 图中的三角形计数
```cpp
/*
统计无向图中三角形（三元组）的数量

算法参考自：
https://www.quora.com/How-would-one-find-a-number-of-triangles-in-a-given-undirected-graph/answer/Roman-Iedemskyi?srid=Zh26
*/

const int MAX = 1e5 + 5;
const int MAXM = 2e5 + 5;

int n, m;
int mark[MAX];                 // 标记点是否为“重点” (Heavy node)
pair<int, int> edge[MAXM];     // 边的表示 (first, second)（需无重边无自环简单无向图）
vector<int> adj[MAX];          // 邻接表表示
vector<int> heavy, light;      // 存储重点和轻点集合

// 时间复杂度：O(M * sqrt(M) * log V)
// 空间复杂度：O(V + M)
long long cnt_triangles() {
    if (m == 0) return 0;
    int cut = max(1, (int)ceil(sqrt(m))); // 根号阈值：度数大于等于 cut 的称为重点
    heavy.clear();
    light.clear();

    for(int i = 1; i <= n; ++i) {
        if ((int)adj[i].size() >= cut) {
            mark[i] = 1;      // 标记为重点
            heavy.push_back(i);
        }
        else {
            mark[i] = 0;      // 标记为轻点
            light.push_back(i);
        }
        // 为了后续使用 binary_search，对邻接表进行排序
        sort(adj[i].begin(), adj[i].end());
    }

    long long ans = 0;
    
    // 第一部分：处理三个点全部都是“重点”的情况
    // 由于重点的数量不超过 sqrt(M) 个，这里的复杂度是 O((sqrt M)^3) = O(M^1.5)
    for(int i = 0; i < (int)heavy.size(); ++i) {
        for(int j = i+1; j < (int)heavy.size(); ++j) {
            for(int k = j+1; k < (int)heavy.size(); ++k) {
                int x = heavy[i], y = heavy[j], z = heavy[k];
                // 检查这三个重点是否两两相连
                if (binary_search(adj[x].begin(), adj[x].end(), y)) {
                    if (binary_search(adj[x].begin(), adj[x].end(), z)) {
                        if (binary_search(adj[y].begin(), adj[y].end(), z)) {
                            ans += 3; // 这里采用了一种特殊的计数逻辑，最后会统一除以 3
                        }
                    }
                }
            }
        }
    }

    // 第二部分：处理包含至少一个“重点”且包含“轻点”的情况
    long long temp = 0;
    for(int i = 0; i < (int)heavy.size(); ++i) {
        int x = heavy[i];
        for(int j = 1; j <= m; ++j) {
            int y = edge[j].first, z = edge[j].second;
            // 如果两个端点都是重点，已经在第一部分处理过了，跳过
            if (mark[y] && mark[z]) {
                continue;
            }
            // 检查重点 x 是否与这条边 (y, z) 的两个端点都相连
            if (binary_search(adj[y].begin(), adj[y].end(), x)) {
                if (binary_search(adj[z].begin(), adj[z].end(), x)) {
                    ans += 3;
                    if (mark[y] || mark[z]) {
                        temp += 3; // 用于修正重复计算的中间变量
                    }
                }
            }
        }
    }
    ans -= (temp/2);

    // 第三部分：处理三个点全部都是“轻点”的情况
    for(int i = 1; i <= m; ++i) {
        int x = edge[i].first, y = edge[i].second;
        // 只有当边的两个端点都是轻点时
        if (mark[x] == 0 && mark[y] == 0) {
            // 始终遍历度数较小的那个点的邻接表，优化常数
            if (adj[x].size() > adj[y].size()) {
                swap(x, y);
            }
            for(auto z : adj[x]) {
                // 检查共同邻居 z 是否也是轻点
                if (mark[z] == 0) {
                    if (binary_search(adj[y].begin(), adj[y].end(), z)) {
                        ans += 1;
                    }
                }
            }
        }
    }

    ans /= 3; // 最终结果除以 3，得到不重不漏的三角形总数
    return ans;
}
```
#### SCC 强连通分量
##### scc 强连通分量
```cpp
// Tarjan 算法实现：查找有向图中的强连通分量 (SCC)
// 时间复杂度 : O(V + E)
// 空间复杂度 : O(V + E)

int n,m;
vector<vector<int>> road;       // 邻接表存图
vector<int> dfn,low,belong;     // dfn: DFS时间戳, low: 能追溯到的最早栈中时间戳, belong: 所属SCC编号
vector<int> stk;                // 模拟栈：存储当前路径中尚未归属 SCC 的节点
int cnt=0,scc=0;                // cnt: 时间戳计数器, scc: 强连通分量个数（编号从 1 开始）

// 单次 DFS：计算 dfn/low 并在回溯时提取强连通分量
void tarjan(int u)
{
    dfn[u]=low[u]=++cnt;        // 记录当前节点时间戳，初始追溯值为自身
    stk.push_back(u);           // 节点入栈
    for(auto v:road[u])
    {
        if(dfn[v]==-1)          // v 尚未访问（树边）
        {
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }
        else if(belong[v]==-1)  // v 已访问且仍在栈中，尚未归属 SCC（返祖边/横叉边）
        {
            low[u]=min(low[u],dfn[v]);
        }
    }
    // u 是当前强连通分量的根，不断弹栈提取整个连通分量
    if(dfn[u]==low[u])
    {
        scc++;
        int x;
        do{
            x=stk.back();
            stk.pop_back();
            belong[x]=scc;      // 标记所属 SCC 编号（注意：Tarjan 求出的是逆拓扑序）
        }while(x!=u);
    }
}

/* 初始化与调用示例：
road.assign(n+1, {});
dfn.assign(n+1, -1);
low.assign(n+1, -1);
belong.assign(n+1, -1);
stk.clear();
cnt=scc=0;
for(int i=1; i<=n; ++i)
    if(dfn[i]==-1) tarjan(i);
*/
```
#### Biconnectivity 双连通性
##### cutedge割边（桥）
```cpp
// Tarjan 算法实现：查找无向图中的割边（桥）
// 时间复杂度 : O(V + E)
// 空间复杂度 : O(V + E)

int n,m;
vector<vector<pair<int,int>>> road; // 邻接表存无向图：{邻接点, 边编号}
vector<int> dfn,low;                // dfn: DFS时间戳, low: 不走来边能追溯到的最早时间戳
vector<bool> cutedge;               // 标记每条边是否为割边（按边编号索引）
int cnt=0;                          // 时间戳计数器

// 单次 DFS：计算 dfn/low，通过边编号屏蔽来边（天然兼容重边）
void tarjan(int u,int preedge)
{
    dfn[u]=low[u]=++cnt;            // 记录当前节点时间戳，初始追溯值为自身
    for(auto v:road[u])
    {
        if(preedge==v.second)continue; // 跳过刚才走过来的那条边，避免原路返回
        if(dfn[v.first]==-1)        // v 尚未访问（树边）
        {
            tarjan(v.first,v.second);
            low[u]=min(low[u],low[v.first]);
            // v 的子树无法绕回 u 或 u 的祖先，说明当前边为割边
            if(low[v.first]>dfn[u])
            {
                cutedge[v.second]=true;
            }
        }
        else                        // v 已访问（返祖边或重边），更新追溯值
        {
            low[u]=min(low[u],dfn[v.first]);
        }
    }
}

/* 初始化与调用示例：
road.assign(n+1, {});
dfn.assign(n+1, -1);
low.assign(n+1, -1);
cutedge.assign(m+1, false);
cnt=0;
for(int i=1; i<=m; ++i) {
    int a, b; cin >> a >> b;
    road[a].push_back({b, i});
    road[b].push_back({a, i});
}
for(int i=1; i<=n; ++i)
    if(dfn[i]==-1) tarjan(i, -1);
*/
```
##### E-BCC边双连通分量
```cpp
// Tarjan 算法实现：查找无向图中的边双连通分量 (eBCC)
// 时间复杂度 : O(V + E)
// 空间复杂度 : O(V + E)

int n,m;
vector<vector<pair<int,int>>> road; // 邻接表存无向图：{邻接点, 边编号}
vector<int> dfn,low;                // dfn: DFS时间戳, low: 不走来边能追溯到的最早时间戳
vector<int> stk;                    // 模拟栈：存储当前尚未归属边双的节点
vector<vector<int>> ebcc;           // 存储每个边双连通分量内的节点（编号从 1 开始）
int cnt=0,ebcccnt=0;                // cnt: 时间戳计数器, ebcccnt: 边双连通分量个数

// 单次 DFS：计算 dfn/low，通过边编号屏蔽来边（天然兼容重边），回溯时提取边双
void tarjan(int u,int preedge)
{
    dfn[u]=low[u]=++cnt;            // 记录当前节点时间戳，初始追溯值为自身
    stk.push_back(u);               // 节点入栈
    for(auto v:road[u])
    {
        if(preedge==v.second)continue; // 跳过刚才走过来的那条边，避免原路返回
        if(dfn[v.first]==-1)        // v 尚未访问（树边）
        {
            tarjan(v.first,v.second);
            low[u]=min(low[u],low[v.first]);
        }
        else                        // v 已访问（返祖边或重边），无向图无横叉边可直接更新
        {
            low[u]=min(low[u],dfn[v.first]);
        }
    }
    // u 与父节点之间的边为割边（或 u 为 DFS 树根），不断弹栈提取整个边双
    if(dfn[u]==low[u])
    {
        ebcccnt++;
        int x;
        do{
            x=stk.back();
            stk.pop_back();
            ebcc[ebcccnt].push_back(x); // 加入当前边双（若需缩点，可在此记录 belong[x]=ebcccnt）
        }while(x!=u);
    }
}

/* 初始化与调用示例：
road.assign(n+1, {});
dfn.assign(n+1, -1);
low.assign(n+1, -1);
ebcc.assign(n+1, {});               // 注意开 n+1 而非 m+1（边双数量上限为点数 n）
stk.clear();
cnt=ebcccnt=0;
for(int i=1; i<=m; ++i) {
    int a, b; cin >> a >> b;
    road[a].push_back({b, i});
    road[b].push_back({a, i});
}
for(int i=1; i<=n; ++i)
    if(dfn[i]==-1) tarjan(i, -1);
*/
```
##### articulation 割点/割边（桥）（Tarjan 算法求无向图连通性）
```cpp
// 割点 (Articulation Point / Cut Vertex) 与割边 (Bridge) 的实现
// 时间复杂度 : O(V + E)
// 空间复杂度 : O(V + E)
const int MAX = 2e5 + 5;

int ap_V, ap_timer;
vector<pair<int, int>> ap_adj[MAX]; // 无向图邻接表：{邻居, 边编号}（用边编号判返祖边可兼容重边）
bool ap_visited[MAX];               // 访问标记
int ap_low[MAX];                    // low[u] 表示 u 或其子树通过回边能追溯到的最早祖先的 disc 值
int ap_disc[MAX];                   // disc[u] 表示节点 u 被发现的时间戳（第几个被访问）
bool articulation[MAX];             // 标记该点是否为割点
vector<pair<int, int>> bridges;     // 存储所有割边（桥）
int ap_edge_cnt;

// 初始化与清空邻接表
void ap_init(int n) {
    ap_V = n;
    ap_timer = 0;
    ap_edge_cnt = 0;
    bridges.clear();
    for(int i = 1; i <= ap_V; ++i) {
        ap_adj[i].clear();
        ap_visited[i] = false;
        articulation[i] = false;
    }
}

// 添加无向边
void ap_add_edge(int a, int b) {
    ++ap_edge_cnt;
    ap_adj[a].push_back({b, ap_edge_cnt});
    ap_adj[b].push_back({a, ap_edge_cnt});
}

// DFS 核心：寻找割点与割边
void ap_dfs(int u, int in_edge) {
    int children = 0;   // 在 DFS 树中，u 的子树个数
    ap_visited[u] = true;
    ap_disc[u] = ap_low[u] = ++ap_timer; // 初始化发现时间轴和回溯时间轴

    for(size_t i = 0; i < ap_adj[u].size(); ++i) {
        int v = ap_adj[u][i].first;
        int eid = ap_adj[u][i].second;
        if (eid == in_edge) continue;
        if (!ap_visited[v]) {
            children += 1;
            ap_dfs(v, eid);

            // 递归回来后，更新当前点的 low 值
            ap_low[u] = min(ap_low[u], ap_low[v]);

            // 割边（桥）判断条件：v 无法回到 u 或 u 的祖先
            if (ap_low[v] > ap_disc[u]) {
                bridges.push_back({u, v});
            }
            // 割点判断条件 1：如果 u 是根节点且有两个及以上的独立子树
            if (in_edge == -1 && children > 1) {
                articulation[u] = true;
            }
            // 割点判断条件 2：如果 u 不是根节点，且其子节点 v 无法通过回边追溯到 u 的祖先
            else if (in_edge != -1 && ap_low[v] >= ap_disc[u]) {
                articulation[u] = true;
            }
        }
        // 处理回边：如果 v 已经访问过且不是来时的树边
        else {
            ap_low[u] = min(ap_low[u], ap_disc[v]);
        }
    }
}

// 解决函数：处理非连通图（森林）的情况
void ap_solve() {
    ap_timer = 0;
    bridges.clear();
    for(int i = 1; i <= ap_V; ++i) {
        ap_visited[i] = false;
        articulation[i] = false;
    }
    for(int i = 1; i <= ap_V; ++i) {
        if (!ap_visited[i]) {
            ap_dfs(i, -1);
        }
    }
}

void ap_print() {
    printf("Articulation points are : \n");
    for(int i = 1; i <= ap_V; ++i) {
        if (articulation[i]) {
            printf("%d ", i);
        }
    }
    printf("\n");
}
```
#### Flows & Matching 网络流与匹配
##### Edmond_karp EK 增广路算法
```cpp
// Edmonds-Karp 算法：求解网络最大流
// 采用邻接表（Adjacency List）表示法
// 时间复杂度：O(VE^2)，其中 V 是顶点数，E 是边数
// 空间复杂度：O(V + E)

const int EK_MAX = 15000;

struct EKEdge {
    int a, b;
    long long cap, flow;
};

int ek_n, ek_source, ek_sink;
int ek_dis[EK_MAX];       // 存储到源点的距离（BFS 层级）
int ek_pred[EK_MAX];      // 存储增广路中每个点的前驱边索引
vector<EKEdge> ek_e;      // 边集（包含正向边和反向边）
vector<int> ek_adj[EK_MAX]; // 邻接表，存储边在 ek_e 中的下标

// 初始化：n 为节点数，s 为源点，t 为汇点（支持 0..n）
void ek_init(int n, int s, int t) {
    ek_n = n; ek_source = s; ek_sink = t;
    ek_e.clear();
    for(int i = 0; i <= ek_n; ++i) ek_adj[i].clear();
}

// 初始化距离数组
void ek_set_dis() {
    for(int i = 0; i <= ek_n; ++i) ek_dis[i] = -1;
}

// 初始化前驱数组
void ek_set_pred() {
    for(int i = 0; i <= ek_n; ++i) ek_pred[i] = -1;
}

// 添加边：a -> b，容量为 cap
void ek_add_edge(int a, int b, long long cap) {
    EKEdge e1 = {a, b, cap, 0}; // 正向边
    EKEdge e2 = {b, a, 0, 0};   // 反向边（初始容量为 0）
    
    // 正向边下标为 id，反向边下标为 id^1
    ek_adj[a].push_back((int)ek_e.size());
    ek_e.push_back(e1);
    ek_adj[b].push_back((int)ek_e.size());
    ek_e.push_back(e2);
}

// BFS 寻找增广路：时间复杂度 O(E)
bool ek_augment() {
    queue<int> q;
    q.push(ek_source);
    ek_set_dis();
    ek_dis[ek_source] = 0;
    
    while(!q.empty() && ek_dis[ek_sink] == -1) {
        int v = q.front();
        q.pop();
        for(size_t i = 0; i < ek_adj[v].size(); ++i) {
            int id = ek_adj[v][i];
            int to = ek_e[id].b;
            // 如果目标点未访问，且该边还有剩余容量
            if (ek_dis[to] == -1 && ek_e[id].flow < ek_e[id].cap) {
                ek_dis[to] = ek_dis[v] + 1;
                ek_pred[to] = id; // 记录是从哪条边走过来的
                q.push(to);
            }
        }
    }
    // 如果汇点的 dis 不为 -1，说明找到了增广路
    return ek_dis[ek_sink] != -1;
}

// 计算最大流
long long ek_max_flow() {
    if (ek_source == ek_sink) return 0;
    long long flow = 0;
    ek_set_pred();
    // 只要能找到增广路，就继续增加流量
    while(ek_augment()) {
        int id = ek_pred[ek_sink];
        long long pushed = LLONG_MAX;
        
        // 第一遍回溯：找到整条增广路上能通过的最小剩余容量
        while(id != -1) {
            pushed = min(pushed, ek_e[id].cap - ek_e[id].flow);
            id = ek_pred[ek_e[id].a];
        }
        
        // 第二遍回溯：更新正向边和反向边的流量
        id = ek_pred[ek_sink];
        while(id != -1) {
            ek_e[id].flow += pushed;      // 正向边增加流量
            ek_e[id^1].flow -= pushed;    // 反向边减少流量（回溯/反悔机制）
            id = ek_pred[ek_e[id].a];
        }
        flow += pushed;
        ek_set_pred();
    }
    return flow;
}

// 调试用：打印当前图中所有边的流量情况
void ek_print_graph() {
    for(size_t i = 0; i < ek_e.size(); ++i) {
        printf("from: %d to : %d flow : %lld cap : %lld\n", ek_e[i].a, ek_e[i].b, ek_e[i].flow, ek_e[i].cap);
    }
}
```
##### dinic Dinic  算法(更高效的网络流)
```cpp
// Dinic 算法实现：高效寻找网络最大流
// 使用邻接表（Adjacency List）表示法
// 时间复杂度：O(V^2E)，在二分图匹配中可达到 O(E * sqrt(V))
// 空间复杂度：O(V + E)

const int DINIC_MAX = 15000;

struct DinicEdge {
    int a, b;
    long long cap, flow;
};

int dinic_n, dinic_source, dinic_sink;
int dinic_dis[DINIC_MAX];       // 存储分层图中每个点的层级（距离源点的步数）
int dinic_ptr[DINIC_MAX];       // 当前弧优化：记录每个点当前处理到邻接表的哪条边
vector<DinicEdge> dinic_e;      // 边集
vector<int> dinic_adj[DINIC_MAX]; // 邻接表

// 初始化：n 节点数，s 源点，t 汇点（支持 0..n）
void dinic_init(int n, int s, int t) {
    dinic_n = n; dinic_source = s; dinic_sink = t;
    dinic_e.clear();
    for(int i = 0; i <= dinic_n; ++i) dinic_adj[i].clear();
}

// 初始化层级数组
void dinic_set_dis() {
    for(int i = 0; i <= dinic_n; ++i) dinic_dis[i] = -1;
}

// 重置当前弧指针
void dinic_set_ptr() {
    for(int i = 0; i <= dinic_n; ++i) dinic_ptr[i] = 0;
}

// 添加有向边（自动添加反向边）
void dinic_add_edge(int a, int b, long long cap) {
    DinicEdge e1 = {a, b, cap, 0};
    DinicEdge e2 = {b, a, 0, 0};
    dinic_adj[a].push_back((int)dinic_e.size());
    dinic_e.push_back(e1);
    dinic_adj[b].push_back((int)dinic_e.size());
    dinic_e.push_back(e2);
}

// BFS 建立分层图
// 作用：只允许流量从第 i 层流向第 i+1 层，防止走回头路或无效路
bool dinic_bfs() {
    queue<int> q;
    q.push(dinic_source);
    dinic_set_dis();
    dinic_dis[dinic_source] = 0;
    while(!q.empty() && dinic_dis[dinic_sink] == -1) {
        int v = q.front();
        q.pop();
        for(size_t i = 0; i < dinic_adj[v].size(); ++i) {
            int id = dinic_adj[v][i];
            int to = dinic_e[id].b;
            // 只有剩余容量 > 0 且未被分层的节点才加入新层级
            if (dinic_dis[to] == -1 && dinic_e[id].flow < dinic_e[id].cap) {
                dinic_dis[to] = dinic_dis[v] + 1;
                q.push(to);
            }
        }
    }
    return dinic_dis[dinic_sink] != -1; // 如果汇点不在分层图中，说明没有增广路了
}

// DFS 寻找增广路（多路增广 + 当前弧优化）
// flow 表示当前路径上游传下来的最大可用流量
long long dinic_dfs(int v, long long flow) {
    if (!flow || v == dinic_sink) return flow;

    long long total = 0;
    // 当前弧优化：ptr[v] 保证了已经尝试过且无法增广的边不会被重复遍历
    for(; dinic_ptr[v] < (int)dinic_adj[v].size(); ++dinic_ptr[v]) {
        int id = dinic_adj[v][dinic_ptr[v]];
        int to = dinic_e[id].b;
        // 严格遵守分层图：只能流向下一层，且有剩余容量
        if (dinic_dis[to] != dinic_dis[v] + 1 || dinic_e[id].flow == dinic_e[id].cap) continue;

        long long pushed = dinic_dfs(to, min(flow - total, dinic_e[id].cap - dinic_e[id].flow));
        if (pushed) {
            dinic_e[id].flow += pushed;      // 更新正向边流量
            dinic_e[id^1].flow -= pushed;    // 更新反向边流量
            total += pushed;
            if (total == flow) return total;
        } else {
            dinic_dis[to] = -1; // 炸点优化：该点无法再流到汇点
        }
    }
    return total;
}

// 计算最大流主函数
long long dinic_max_flow() {
    if (dinic_source == dinic_sink) return 0;
    long long flow = 0;
    // 只要 BFS 还能建立分层图，就不断通过 DFS 寻找多条增广路
    while(dinic_bfs()) {
        dinic_set_ptr(); // 每一层都要重置当前弧指针
        flow += dinic_dfs(dinic_source, LLONG_MAX);
    }
    return flow;
}

void dinic_print_graph() {
    for(size_t i = 0; i < dinic_e.size(); ++i) {
        printf("from: %d to : %d flow : %lld cap : %lld\n", dinic_e[i].a, dinic_e[i].b, dinic_e[i].flow, dinic_e[i].cap);
    }
}
```
##### hopcraft_karp HK算法(二分图匹配优化)
```cpp
// Hopcroft-Karp 算法实现：二分图最大匹配
// 时间复杂度 : O(E * sqrt(V))
// 空间复杂度 : O(V + E)
const int HK_MAX = 2e5 + 5; // 需覆盖 n + m
const int HK_NIL = 0;       // 定义空节点（哨兵），用于处理未匹配状态

bool hk_reverse;            // 用于优化：确保左侧集合节点数较少
int hk_n, hk_m;             // hk_n: 左侧集合大小, hk_m: 右侧集合大小
int hk_dis[HK_MAX];         // 存储 BFS 分层的距离
int hk_match[HK_MAX];       // 存储匹配关系，match[i] 表示与 i 匹配的节点编号
vector<int> hk_adj[HK_MAX]; // 邻接表

void hk_init(int a, int b) {
    hk_n = a;
    hk_m = b;
    hk_reverse = false;
    // 技巧：让 hk_n 始终是较小的集合，可以稍微优化 BFS/DFS 的效率
    if (hk_n > hk_m) {
        hk_reverse = true;
        swap(hk_n, hk_m);
    }
    for(int i = 0; i <= hk_n + hk_m; ++i) {
        hk_match[i] = HK_NIL;
        hk_adj[i].clear();
    }
}

// 添加无向边（a 为原左部点 1..a_max，b 为原右部点 1..b_max）
void hk_add_edge(int a, int b) {
    if (hk_reverse) {
        hk_adj[b].push_back(a + hk_n);
    }
    else {
        hk_adj[a].push_back(b + hk_n);
    }
}

// BFS：寻找是否存在多条最短的增广路，并建立分层图
bool hk_bfs() {
    queue<int> q;
    for(int i = 1; i <= hk_n; ++i) {
        if (hk_match[i] == HK_NIL) { // 如果左侧点未匹配
            hk_dis[i] = 0;           // 作为起点加入队列
            q.push(i);
        }
        else {
            hk_dis[i] = INT_MAX;     // 已匹配点初始化为无穷大
        }
    }
    hk_dis[HK_NIL] = INT_MAX; // 初始化哨兵节点的距离

    while(!q.empty()) {
        int u = q.front();
        q.pop();
        // 如果当前距离已经超过了找到的增广路长度，就不再往下找
        if (hk_dis[u] < hk_dis[HK_NIL]) {
            for(size_t i = 0; i < hk_adj[u].size(); ++i) {
                int v = hk_adj[u][i];
                // 如果 v 匹配的节点 match[v] 还没被分层
                if (hk_dis[hk_match[v]] == INT_MAX) {
                    hk_dis[hk_match[v]] = hk_dis[u] + 1;
                    q.push(hk_match[v]);
                }
            }
        }
    }
    // 如果哨兵节点的距离不再是无穷大，说明找到了通往未匹配点的增广路
    return hk_dis[HK_NIL] != INT_MAX;
}

// DFS：沿着 BFS 找出的分层结构寻找增广路
bool hk_dfs(int u) {
    if (u != HK_NIL) {
        for(size_t i = 0; i < hk_adj[u].size(); ++i) {
            int v = hk_adj[u][i];
            // 只有层级满足 +1 关系的才进行 DFS
            if (hk_dis[hk_match[v]] == hk_dis[u] + 1) {
                if (hk_dfs(hk_match[v])) {
                    hk_match[v] = u;
                    hk_match[u] = v;
                    return true;
                }
            }
        }
        // 如果从 u 出发找不到增广路，标记其距离为无穷大，避免重复搜索
        hk_dis[u] = INT_MAX;
        return false;
    }
    return true;
}

// 计算最大匹配数
int hk_max_matching() {
    int matching = 0;
    // 每一轮 BFS 找出当前所有最短增广路的长度
    while(hk_bfs()) {
        for(int i = 1; i <= hk_n; ++i) {
            // 如果左侧点未匹配，且能找到增广路
            if (hk_match[i] == HK_NIL && hk_dfs(i)) {
                ++matching;
            }
        }
    }
    return matching;
}

// 打印匹配详情
void hk_print_matches() {
    for(int i = 1; i <= hk_n; ++i) {
        if (hk_match[i] != HK_NIL) {
            // 减去 hk_n 是为了还原右侧集合的原始编号
            if (hk_reverse) printf("%d matches with %d\n", hk_match[i] - hk_n, i);
            else printf("%d matches with %d\n", i, hk_match[i] - hk_n);
        }
    }
}
```
##### karger Karger 算法（一种求图的最小割的随机化算法）
```cpp
// Karger 随机化算法：用于查找无向图的最小割
// 找到正确最小割的概率约为 2 / (V * (V - 1))
// 可以通过多次执行该算法并取最小值来显著提高准确率
// 时间复杂度：单次 O(E * α(V))，迭代 T 次总时间 O(T * E * α(V))（T = O(V^2 log V) 保证高概率）
// 空间复杂度：O(V + E)

const int KG_MAX = 1e4 + 4;
const int KG_ITERATIONS = 50; // 可根据时间与点数调大迭代次数

struct KargerEdge {
    int from, to;
};

int kg_V, kg_set_size;
int kg_parent[KG_MAX], kg_rank[KG_MAX];
vector<KargerEdge> kg_e;
mt19937 kg_rng((unsigned)chrono::steady_clock::now().time_since_epoch().count());

void kg_dsu_init(int n) {
    kg_set_size = n;
    for(int i = 1; i <= n; ++i) kg_parent[i] = i, kg_rank[i] = 1;
}
int kg_find(int x) {
    if (x != kg_parent[x]) return kg_parent[x] = kg_find(kg_parent[x]);
    return x;
}
void kg_unite(int x, int y) {
    int xroot = kg_find(x), yroot = kg_find(y);
    if (xroot != yroot) {
        if (kg_rank[xroot] >= kg_rank[yroot]) {
            kg_parent[yroot] = xroot;
            kg_rank[xroot] += kg_rank[yroot];
        }
        else {
            kg_parent[xroot] = yroot;
            kg_rank[yroot] += kg_rank[xroot];
        }
        kg_set_size -= 1; // 每合并一次，连通分量数减一
    }
}

void karger_init(int n) {
    kg_V = n;
    kg_e.clear();
}
void karger_add_edge(int a, int b) {
    kg_e.push_back({a, b});
}

// 单次 Karger 算法求解：时间复杂度 O(E * α(V))
int karger_once() {
    if (kg_e.empty()) return 0;
    kg_dsu_init(kg_V);
    vector<KargerEdge> perm = kg_e;
    shuffle(perm.begin(), perm.end(), kg_rng);

    // 核心逻辑：按随机边序收缩，直到剩下最后 2 个超节点
    for(const auto &ed : perm) {
        if (kg_set_size <= 2) break;
        if (kg_find(ed.from) != kg_find(ed.to)) {
            kg_unite(ed.from, ed.to);
        }
    }
    if (kg_set_size > 2) return 0; // 图原本不连通，最小割为 0

    // 统计连接这两个不同集合的边数，即为本次随机求得的“割”
    int cut_edges = 0;
    for(const auto &ed : kg_e) {
        if (kg_find(ed.from) != kg_find(ed.to)) {
            cut_edges += 1;
        }
    }
    return cut_edges;
}

// 迭代多次取最小值，以提高获得全局最小割的概率
int karger_min_cut(int iterations = KG_ITERATIONS) {
    if (kg_V < 2) return 0;
    int ans = (int)kg_e.size();
    for(int i = 0; i < iterations; ++i) {
        ans = min(ans, karger_once());
    }
    return ans;
}
```
##### min_cut 最小割
```cpp
// 使用 Dinic 算法实现最小割 (Min-cut)
// 包含调试功能、割边存储以及点集划分
// 时间复杂度 : O(V^2E)
// 空间复杂度 : O(V + E)

const int MC_MAX = 15000;
const int MC_RED = 1;
const int MC_BLUE = 2;

struct MCEdge {
    int a, b;
    long long cap, flow;
};

int mc_n, mc_source, mc_sink;
int mc_dis[MC_MAX];         // 存储分层图的层级
int mc_ptr[MC_MAX];         // 当前弧优化指针
int mc_color[MC_MAX];       // 用于顶点划分的颜色标记
vector<MCEdge> mc_e;        // 所有边（包括反向边）
vector<MCEdge> min_cut_edges; // 存储属于最小割的边
vector<int> mc_adj[MC_MAX]; // 邻接表

void mc_init(int n, int s, int t) {
    mc_n = n; mc_source = s; mc_sink = t;
    mc_e.clear();
    min_cut_edges.clear();
    for(int i = 0; i <= mc_n; ++i) mc_adj[i].clear();
}

void mc_set_dis() {
    for(int i = 0; i <= mc_n; ++i) mc_dis[i] = -1;
}

void mc_set_ptr() {
    for(int i = 0; i <= mc_n; ++i) mc_ptr[i] = 0;
}

void mc_add_edge(int a, int b, long long cap) {
    MCEdge e1 = {a, b, cap, 0};
    MCEdge e2 = {b, a, 0, 0};
    mc_adj[a].push_back((int)mc_e.size());
    mc_e.push_back(e1);
    mc_adj[b].push_back((int)mc_e.size());
    mc_e.push_back(e2);
}

// BFS 建立分层图
bool mc_bfs() {
    queue<int> q;
    q.push(mc_source);
    mc_set_dis();
    mc_dis[mc_source] = 0;
    while(!q.empty() && mc_dis[mc_sink] == -1) {
        int v = q.front();
        q.pop();
        for(size_t i = 0; i < mc_adj[v].size(); ++i) {
            int id = mc_adj[v][i];
            int to = mc_e[id].b;
            if (mc_dis[to] == -1 && mc_e[id].flow < mc_e[id].cap) {
                mc_dis[to] = mc_dis[v] + 1;
                q.push(to);
            }
        }
    }
    return mc_dis[mc_sink] != -1;
}

// DFS 寻找增广路
long long mc_dfs(int v, long long flow) {
    if (!flow || v == mc_sink) return flow;
    long long total = 0;
    for(; mc_ptr[v] < (int)mc_adj[v].size(); ++mc_ptr[v]) {
        int id = mc_adj[v][mc_ptr[v]];
        int to = mc_e[id].b;
        if (mc_dis[to] != mc_dis[v] + 1 || mc_e[id].flow == mc_e[id].cap) continue;
        long long pushed = mc_dfs(to, min(flow - total, mc_e[id].cap - mc_e[id].flow));
        if (pushed) {
            mc_e[id].flow += pushed;
            mc_e[id^1].flow -= pushed;
            total += pushed;
            if (total == flow) return total;
        } else {
            mc_dis[to] = -1;
        }
    }
    return total;
}

// 计算最大流
long long mc_max_flow() {
    if (mc_source == mc_sink) return 0;
    long long flow = 0;
    while(mc_bfs()) {
        mc_set_ptr();
        flow += mc_dfs(mc_source, LLONG_MAX);
    }
    return flow;
}

// 核心功能：构建最小割集
// 逻辑：在残余网络中，从源点能到达的点属于 S 集合，不能到达的属于 T 集合。
// 连接 S 集合和 T 集合且流量满载的边即为最小割边。
void build_min_cut() {
    min_cut_edges.clear();
    for(size_t i = 0; i < mc_e.size(); i += 2) { // 只遍历原始正向边
        // 条件：流量已满，且起点在源点连通区，终点不在
        if (mc_e[i].flow == mc_e[i].cap) {
            if (mc_dis[mc_e[i].a] != -1 && mc_dis[mc_e[i].b] == -1) {
                min_cut_edges.push_back(mc_e[i]);
            }
        }
    }
}

// 将顶点划分为两个互斥的集合
void build_partition() {
    for(int i = 1; i <= mc_n; ++i) {
        // 源点能到达的标为 blue，其余标为 red
        mc_color[i] = (mc_dis[i] == -1) ? MC_RED : MC_BLUE;
    }
}

// 打印整图状态（调试用）
void mc_print_graph() {
    for(size_t i = 0; i < mc_e.size(); ++i) {
        printf("from: %d to : %d flow : %lld cap : %lld\n", mc_e[i].a, mc_e[i].b, mc_e[i].flow, mc_e[i].cap);
    }
}

// 打印最小割边
void print_min_cut() {
    printf("Edges in min cut are : \n");
    for(size_t i = 0; i < min_cut_edges.size(); ++i) {
        printf("from : %d to : %d\n", min_cut_edges[i].a, min_cut_edges[i].b);
    }
}

// 打印顶点划分结果
void print_partition() {
    printf("Vertices in 1st partition (T set) are : \n");
    for(int i = 1; i <= mc_n; ++i) {
        if (mc_color[i] == MC_RED) printf("%d ", i);
    }
    printf("\nVertices in 2nd partition (S set) are : \n");
    for(int i = 1; i <= mc_n; ++i) {
        if (mc_color[i] == MC_BLUE) printf("%d ", i);
    }
    printf("\n");
}
```
#### MST 最小生成树
##### kruskal Kruskal 算法
```cpp
// Kruskal 算法实现：求解最小生成树 (MST)
// 算法复杂度：O(E log E)（排序耗时为主），之后每次并查集操作复杂度接近 O(α(V))
// 空间复杂度：O(V + E)

const int KR_MAX = 2e5 + 5;

struct KEdge {
    int u, v;
    long long weight;
    // 重载 < 运算符，用于按边权排序
    friend bool operator < (const KEdge& one, const KEdge& two) {
        return one.weight < two.weight;
    }
};

int kr_V;
int kr_parent[KR_MAX], kr_sz[KR_MAX];
vector<KEdge> kr_edges; // 存储所有边
vector<KEdge> MST;      // 存储 MST 中的边

void kr_dsu_init(int n) {
    for(int i = 1; i <= n; ++i) {
        kr_parent[i] = i; // 初始时每个点都是自己的父节点
        kr_sz[i] = 1;     // 按子树大小合并
    }
}

// 路径压缩查找：使得查找效率接近 O(1)
int kr_find(int x) {
    if (x != kr_parent[x]) return kr_parent[x] = kr_find(kr_parent[x]);
    return x;
}

// 按秩合并：将小树合并到大树下
void kr_unite(int x, int y) {
    int xroot = kr_find(x), yroot = kr_find(y);
    if (xroot != yroot) {
        if (kr_sz[xroot] >= kr_sz[yroot]) {
            kr_parent[yroot] = xroot;
            kr_sz[xroot] += kr_sz[yroot];
        } else {
            kr_parent[xroot] = yroot;
            kr_sz[yroot] += kr_sz[xroot];
        }
    }
}

void kruskal_clear(int n) {
    kr_V = n;
    kr_edges.clear();
    MST.clear();
}

void kruskal_add_edge(int a, int b, long long c) {
    kr_edges.push_back({a, b, c});
}

// 计算 MST（图不连通返回 -1）
long long kruskal_solve() {
    // 1. 将所有边按权值从小到大排序
    sort(kr_edges.begin(), kr_edges.end());
    
    kr_dsu_init(kr_V);
    MST.clear();
    long long mst_weight = 0;
    
    // 2. 贪心选择：依次考虑每一条边
    for(int i = 0; i < (int)kr_edges.size(); ++i) {
        // 如果这条边的两个端点不属于同一个集合（即不构成环）
        if (kr_find(kr_edges[i].u) != kr_find(kr_edges[i].v)) {
            kr_unite(kr_edges[i].u, kr_edges[i].v); // 合并集合
            MST.push_back(kr_edges[i]);             // 记录边
            mst_weight += kr_edges[i].weight;       // 累加权值
        }
        // 优化：如果 MST 已经找到了 V-1 条边，可以提前结束
        if ((int)MST.size() == kr_V - 1) break;
    }
    if ((int)MST.size() < kr_V - 1) return -1;
    return mst_weight;
}

void kruskal_print() {
    printf("Edges in MST are : \n");
    // 注意：如果图不连通，MST.size() 会小于 V-1
    for(int i = 0; i < (int)MST.size(); ++i) {
        printf("%d : %d %d (weight: %lld)\n", i, MST[i].u, MST[i].v, MST[i].weight);
    }
    printf("\n");
}
```
#### Shortest Path Distances 最短路
##### SPFA 负权最短路(Bellman-Ford优化版本)
```cpp
// 时间复杂度 : 平均 O(kE)，最坏 O(VE)
// 空间复杂度 : O(V + E)
const long long SPFA_MAX = 2e5 + 5; // 足够覆盖大部分图论题
const long long SPFA_INF = 0x3f3f3f3f3f3f3f3fLL;

struct SPFAEdge {
    int to;
    long long weight;
};

int spfa_n;
vector<SPFAEdge> spfa_adj[SPFA_MAX];
bool spfa_in_queue[SPFA_MAX]; // 标记点是否在队列中
int spfa_cnt[SPFA_MAX];       // 记录点入队次数，用于检测负环
long long spfa_dis[SPFA_MAX]; // 存储最短距离

void spfa_init(int n) {
    spfa_n = n;
    for (int i = 0; i <= spfa_n; ++i) {
        spfa_adj[i].clear();
    }
}

void spfa_add_edge(int u, int v, long long w) {
    spfa_adj[u].push_back({v, w});
}

// 返回值：true 表示存在从 source 可达的负环，false 表示正常（判全图负环需全点入队或加超级源）
bool spfa_run(int source) {
    for (int i = 0; i <= spfa_n; ++i) {
        spfa_dis[i] = SPFA_INF;
        spfa_in_queue[i] = false;
        spfa_cnt[i] = 0;
    }
    queue<int> q;

    spfa_dis[source] = 0;
    q.push(source);
    spfa_in_queue[source] = true;
    spfa_cnt[source] = 1;

    while (!q.empty()) {
        int u = q.front();
        q.pop();
        spfa_in_queue[u] = false;

        for (auto &edge : spfa_adj[u]) {
            int v = edge.to;
            long long w = edge.weight;

            if (spfa_dis[v] > spfa_dis[u] + w) {
                spfa_dis[v] = spfa_dis[u] + w;
                
                if (!spfa_in_queue[v]) {
                    q.push(v);
                    spfa_in_queue[v] = true;
                    spfa_cnt[v]++;
                    
                    // 如果某个点入队次数超过总顶点数，说明存在负环
                    if (spfa_cnt[v] > spfa_n) return true;
                }
            }
        }
    }
    return false;
}
//简单使用
int main() {
    int n, m, s;
    cin >> n >> m >> s;
    
    spfa_init(n);
    for(int i = 0; i < m; ++i) {
        int u, v; long long w;
        cin >> u >> v >> w;
        spfa_add_edge(u, v, w);
    }

    if (spfa_run(s)) {
        cout << "存在负环，无法求最短路" << endl;
    } else {
        // 输出 s 到各点的最短距离
        for(int i = 1; i <= n; ++i) {
            if(spfa_dis[i] == SPFA_INF) cout << "INF ";
            else cout << spfa_dis[i] << " ";
        }
    }
    return 0;
}
```
##### bellman_ford Bellman-Ford 算法(处理负权边)
```cpp
// Bellman-Ford 算法实现：求解单源最短路径
// 支持有向图和无向图，且能处理负权边（注意：无向图含负权边即形成负环，故默认有向图）
// 时间复杂度 : O(V * E)
// 空间复杂度 : O(V + E)

const long long BF_MAX = 1e4 + 4;
const long long BF_INF = 0x3f3f3f3f3f3f3f3fLL;
// 使用邻接表存储：pair.first 是终点，pair.second 是边权
vector< pair<long long,long long> > bf_adj[BF_MAX];
long long bf_V;
bool bf_directed = true;
long long bf_dis[BF_MAX];   // 存储源点到各点的最短距离
long long bf_pred[BF_MAX];  // 存储路径中的前驱节点，用于重建路径

void bf_init(long long n, bool type = true) {
    bf_V = n;
    bf_directed = type;
    for(long long i = 1; i <= bf_V; ++i) bf_adj[i].clear();
}

void bf_set_dis() {
    for(long long i = 1; i <= bf_V; ++i) {
        bf_dis[i] = BF_INF; // 初始化为无穷大
        bf_pred[i] = -1;
    }
}

void bf_add_edge(long long a, long long b, long long c) {
    bf_adj[a].push_back({b, c});
    if (!bf_directed) {
        bf_adj[b].push_back({a, c});
    }
}

// 负权环检测（仅检测从 source 可达的负环）
bool bf_check_negative_cycle() {
    for(long long u = 1; u <= bf_V; ++u) {
        if (bf_dis[u] == BF_INF) continue;
        for(size_t i = 0; i < bf_adj[u].size(); ++i) {
            long long v = bf_adj[u][i].first;
            long long weight = bf_adj[u][i].second;
            // 如果 V-1 轮后还能缩短距离，说明环路总权重为负
            if (bf_dis[v] > bf_dis[u] + weight) {
                return true;
            }
        }
    }
    return false;
}

// 算法主逻辑
bool bf_solve(int source) {
    bf_set_dis();
    bf_dis[source] = 0;
    bf_pred[source] = -1;

    // 进行 V-1 轮松弛操作（Relaxation）
    // 原理：最短路径最多包含 V-1 条边
    for(long long i = 1; i < bf_V; ++i) {
        bool changed = false; // 优化：如果某一轮没有发生松弛，可提前结束
        for(long long u = 1; u <= bf_V; ++u) {
            if (bf_dis[u] == BF_INF) continue; // 避免无效松弛

            for(size_t j = 0; j < bf_adj[u].size(); ++j) {
                long long v = bf_adj[u][j].first;
                long long weight = bf_adj[u][j].second;
                if (bf_dis[v] > bf_dis[u] + weight) {
                    bf_dis[v] = bf_dis[u] + weight;
                    bf_pred[v] = u;
                    changed = true;
                }
            }
        }
        if (!changed) break; 
    }

    // 第 V 轮检查：如果还能松弛，说明存在负权环
    return bf_check_negative_cycle();
}

void bf_print() {
    for(long long i = 1; i <= bf_V; ++i) {
        if (bf_dis[i] == BF_INF)
            printf("Vertex节点/顶点: %lld, Distance距离: INF, Predecessor前驱节点/父节点: None\n", i);
        else
            printf("Vertex节点/顶点: %lld, Distance距离: %lld, Predecessor前驱节点/父节点: %lld\n", i, bf_dis[i], bf_pred[i]);
    }
    printf("\n");
}
```
##### dijkstra Dijkstra 算法
```cpp
// Dijkstra 算法实现：使用优先队列优化单源最短路径
// 适用于有向图和无向图，但要求边权必须为非负数
// 时间复杂度 : O((V + E) log V)
// 空间复杂度 : O(V + E)

const long long DIJ_MAX = 1e5 + 5;
const long long DIJ_INF = 0x3f3f3f3f3f3f3f3fLL;

long long dij_V;
bool dij_directed;
vector< pair<long long,long long> > dij_adj[DIJ_MAX]; // 邻接表：{终点, 边权}
long long dij_dis[DIJ_MAX];   // 存储源点到各点的最短距离
long long dij_pred[DIJ_MAX];  // 存储路径中的前驱节点

void dij_init(long long n, bool type = false) {
    dij_V = n;
    dij_directed = type;
    for(long long i = 1; i <= dij_V; ++i) dij_adj[i].clear();
}

void dij_set_dis() {
    for(long long i = 1; i <= dij_V; ++i) {
        dij_dis[i] = DIJ_INF; // 初始化为无穷大
        dij_pred[i] = -1;
    }
}

void dij_add_edge(long long a, long long b, long long c) {
    dij_adj[a].push_back({b, c});
    if (!dij_directed) {
        dij_adj[b].push_back({a, c});
    }
}

void dij_solve(int source) {
    dij_set_dis();
    // 优先队列：存储 {距离, 节点编号}，使用 greater 实现小顶堆（距离最小的优先弹出）
    priority_queue< pair<long long,long long>, vector< pair<long long,long long> >, greater< pair<long long,long long> > > Q;

    dij_dis[source] = 0;
    dij_pred[source] = -1;
    Q.push({dij_dis[source], source});

    while(!Q.empty()) {
        long long d = Q.top().first;  // 当前弹出的最短路径估计值
        long long u = Q.top().second; // 对应的节点编号
        Q.pop();

        // 懒惰删除（Lazy Deletion）优化：
        // 如果弹出的距离已经大于记录的最短距离，说明这个点已经被更新过了，直接跳过
        if (d != dij_dis[u]) {
            continue;
        }

        // 遍历所有邻居进行松弛操作
        for(size_t i = 0; i < dij_adj[u].size(); ++i) {
            long long v = dij_adj[u][i].first;
            long long weight = dij_adj[u][i].second;
            long long prio = dij_dis[u] + weight;

            if (dij_dis[v] > prio) {
                dij_dis[v] = prio;
                dij_pred[v] = u;
                Q.push({dij_dis[v], v});
            }
        }
    }
}

void dij_print() {
    for(long long i = 1; i <= dij_V; ++i) {
        if (dij_dis[i] == DIJ_INF)
            printf("Vertex: %lld, Distance: INF, Predecessor: None\n", i);
        else
            printf("Vertex: %lld, Distance: %lld, Predecessor: %lld\n", i, dij_dis[i], dij_pred[i]);
    }
    printf("\n");
}
```
##### Floyd-Warshall 全源最短路
```cpp
// 时间复杂度: O(V^3) (V为顶点数)
// 空间复杂度: O(V^2)
const int FLOYD_MAX = 505; // Floyd 的 V^3 复杂度决定了它通常只能处理 V <= 500 的图
const long long FLOYD_INF = 0x3f3f3f3f3f3f3f3fLL;

int floyd_n;
long long floyd_dist[FLOYD_MAX][FLOYD_MAX]; // 邻接矩阵存储距离

void floyd_init(int n) {
    floyd_n = n;
    // 初始化：对角线为0，其余为 INF
    for (int i = 1; i <= floyd_n; ++i) {
        for (int j = 1; j <= floyd_n; ++j) {
            if (i == j) floyd_dist[i][j] = 0;
            else floyd_dist[i][j] = FLOYD_INF;
        }
    }
}

// 添加边
void floyd_add_edge(int u, int v, long long w) {
    // 如果是无向图，u->v 和 v->u 都要加；有向图只加一次
    // 注意：如果有重边，取最小值
    floyd_dist[u][v] = min(floyd_dist[u][v], w);
}

// 核心算法：三层循环（若结束后存在 floyd_dist[i][i] < 0，则图含负环）
void floyd_solve() {
    // k 是中间点，i 是起点，j 是终点
    for (int k = 1; k <= floyd_n; ++k) {
        for (int i = 1; i <= floyd_n; ++i) {
            for (int j = 1; j <= floyd_n; ++j) {
                // 如果从 i 经过 k 到 j 的距离更短，则更新
                if (floyd_dist[i][k] != FLOYD_INF && floyd_dist[k][j] != FLOYD_INF) {
                    floyd_dist[i][j] = min(floyd_dist[i][j], floyd_dist[i][k] + floyd_dist[k][j]);
                }
            }
        }
    }
}

long long floyd_get_dist(int u, int v) {
    return floyd_dist[u][v];
}
```
#### 欧拉路径/回路
##### Hierholzer算法
```cpp
//选起点
//无向图：奇度点只能有 0 个（回路，随便找个有边的点当起点）或 2 个（路径，必须从其中一个奇度点出发）。
//有向图：要么全员 入度 == 出度（回路）；要么恰有 1 个点 出度 - 入度 == 1（起点）和 1 个点 入度 - 出度 == 1（终点），其余全相等。
//从选好的起点跑 dfs(start)，倒序得到 ans。
//检查 ans.size() == m + 1（走过的点数是否等于总边数 + 1）。如果不是，说明有孤立的边没走到（图不连通），直接无解！
vector<int> adj[N];
vector<int> ans;

void dfs(int u) {
    while (!adj[u].empty()) {
        int v = adj[u].back();
        adj[u].pop_back(); // 走过直接删边，保证每条边只访问一次
        dfs(v);
    }
    ans.push_back(u); // 无路可走，回溯时记录
}

// 调用完 dfs(start) 后：
// reverse(ans.begin(), ans.end());
```
### Maths 数学
#### Basics 基础
##### basic_maths 基础数学工具（含 $gcd$、$lcm$ 等）
```cpp
// 1. 最大公约数 (Greatest Common Divisor)
// 时间复杂度: O(log(max(a, b)))，空间复杂度: O(1)
// 提示：直接调用 C++ 内置的 std::__gcd 即可，效率很高
template<typename T> T gcd(T a, T b) {
    return (b ? __gcd(a, b) : a);
}

// 2. 最小公倍数 (Least Common Multiple)
// 时间复杂度: O(log(max(a, b)))，空间复杂度: O(1)
// 注意：先做除法再做乘法 (b / gcd) 是为了防止 a * b 直接溢出
template<typename T> T lcm(T a, T b) {
    if (a == 0 || b == 0) return 0;
    return (a * (b / gcd(a, b)));
}

// 3. 安全加法取模 (a + b) % c
// 时间复杂度: O(1)，空间复杂度: O(1)
int add(int a, int b, int c) {
    int res = a + b;
    // 使用减法代替取模运算，效率更高
    return (res >= c ? res - c : res);
}

// 4. 安全减法取模 (a - b) % c
// 时间复杂度: O(1)，空间复杂度: O(1)
int mod_neg(int a, int b, int c) {
    int res; 
    if(abs(a - b) < c) res = a - b;
    else res = (a - b) % c;
    // 确保结果为正数
    return (res < 0 ? res + c : res);
}

// 5. 安全乘法取模 (a * b) % c
// 时间复杂度: O(1)，空间复杂度: O(1)
int mul(int a, int b, int c) {
    // 强制转换为 long long 防止中间结果溢出
    long long res = (long long)a * b;
    return (res >= c ? res % c : res);
}

// 6. 大数乘法取模 (避免 long long * long long 的溢出)
// 时间复杂度: O(1)，空间复杂度: O(1)
// 适用于 m 接近 1e18 的情况（使用 __int128 精准无溢出）
long long mulmod(long long a, long long b, long long m) {
    a = (a % m + m) % m;
    b = (b % m + m) % m;
    return (long long)((__int128)a * b % m);
}

// 7. 快速幂 (Exponentiation)
// 时间复杂度: O(log n)，空间复杂度: O(1)
// 通过二进制拆分实现 a^n
long long expo(long long a, long long n) {
    long long x = 1, p = a;
    while(n) {
        if(n & 1) x = x * p;
        p = p * p;
        n >>= 1;
    }
    return x;
}

// 8. 快速幂取模 (Modular Exponentiation)
// 时间复杂度: O(log n)，空间复杂度: O(1)
// 竞赛中最常用的函数之一，处理 (a^n) % m
int power(long long a, long long n, int m) {
    int x = 1 % m, p = (int)((a % m + m) % m);
    while(n) {
        if(n & 1) x = mul(x, p, m);
        p = mul(p, p, m);
        n >>= 1;
    }
    return x;
}
```
##### combinations 组合数
```cpp
// 方案一：使用杨辉三角计算 C(n, r) 模任意数（质数或合数）
// 预处理复杂度 : O(n^2)，空间复杂度 : O(n^2)
// 查询复杂度 : O(1)
const int MAX = 1e3 + 3;
const int MOD = 1e9 + 7;

int ncr[MAX][MAX];

void pascal() {
    for (int i = 0; i < MAX; ++i) {
        ncr[i][0] = ncr[i][i] = 1;
        for (int j = 1; j < i; ++j) {
            ncr[i][j] = ncr[i-1][j-1] + ncr[i-1][j];
            if (ncr[i][j] >= MOD) ncr[i][j] -= MOD;
        }
    }
}

// 方案二：上述函数的空间优化版本
// 时间复杂度 : 预处理 O(n^2)，查询 O(1)
// 状态转移只依赖上一行，空间复杂度可优化至 O(n)
// 注意：该版本仅能查询最后一行（n）或（n-1）的结果
// 查询 C(n, r) 请使用 ncr[n&1][r]
const int MAX_OPT = 1e3 + 3;
const int MOD_OPT = 1e9 + 7;

int ncr_opt[2][MAX_OPT];

void pascal_optimized() {
    for (int i = 0; i < MAX_OPT; ++i) {
        ncr_opt[i&1][0] = ncr_opt[i&1][i] = 1;
        for (int j = 1; j < i; ++j) {
            ncr_opt[i&1][j] = ncr_opt[(i-1)&1][j-1] + ncr_opt[(i-1)&1][j];
            if (ncr_opt[i&1][j] >= MOD_OPT) ncr_opt[i&1][j] -= MOD_OPT;
        }
    }
}

// 方案三：在 O(1) 时间内计算 C(n, r) 模质数
// 空间复杂度 : O(n)
const int MAX_PRIME = 1e5 + 5;
const int MOD_PRIME = 1e9 + 7;        // 必须是质数

int add(int a, int b, int c){int res=a+b;return(res>=c?res-c:res);}
int mod_neg(int a, int b, int c){int res;if(abs(a-b)<c)res=a-b;else res=(a-b)%c;return(res < 0 ? res+c : res);}
int mul(int a, int b, int c){long long res=(long long)a*b;return(res>=c?res%c:res);}
template<typename T>T power(T e, T n, T m){T x=1%m,p=(e%m+m)%m;while(n){if(n&1)x=(T)((__int128)x*p%m);p=(T)((__int128)p*p%m);n>>=1;}return x;}
template<typename T>T extended_euclid(T a, T b, T &x, T &y){T xx=0,yy=1;y=0;x=1;while(b){T q=a/b,t=b;b=a%b;a=t;\
t=xx;xx=x-q*xx;x=t;t=yy;yy=y-q*yy;y=t;}return a;}
template<typename T>T mod_inverse(T a, T n){T x,y;T d=extended_euclid(a,n,x,y);return(d>1?-1:(x%n+n)%n);}

int fact[MAX_PRIME], invp[MAX_PRIME];

// 预处理复杂度 : O(n)
void init() {
    fact[0] = 1; 
    invp[0] = 1;
    for(int i = 1; i < MAX_PRIME; ++i) {
        fact[i] = mul(fact[i-1], i, MOD_PRIME);
    }
    invp[MAX_PRIME-1] = mod_inverse(fact[MAX_PRIME-1], MOD_PRIME);
    // 从 MAX-2 递推到 0，确保全量逆元可用
    for(int i = MAX_PRIME-2; i >= 0; --i) {
        invp[i] = mul(invp[i+1], i+1, MOD_PRIME);
    }
}

// 查询复杂度 : O(1)
int ncr_fast(int n, int r) {
    if (r < 0 || r > n) return 0;
    return mul(fact[n], mul(invp[n-r], invp[r], MOD_PRIME), MOD_PRIME);
}

// 方案四：在 O(n) 内计算 C(n, r) 模任何数（质数或合数）
// 空间复杂度 : O(N)
// 方法：通过分解 n! 中所有质因子的幂次，然后将 pow(prime, count) 模 num 累乘
// 线性筛存储每个数的最小质因子 (SPF)，用于 O(1) 判断质数
const int MAX_COMP = 1e5 + 5;
const int MOD_ANY = 100;        // 可以是任意合数

vector<int> lp, primes;

// 线性筛复杂度: O(n)
void factor_sieve() {
    lp.resize(MAX_COMP);
    lp[1] = 1;
    for (int i = 2; i < MAX_COMP; ++i) {
        if (lp[i] == 0) {
            lp[i] = i;
            primes.emplace_back(i);
        }
        for (int j = 0; j < (int)primes.size() && primes[j] <= lp[i]; ++j) {
            int x = i * primes[j];
            if (x >= MAX_COMP) break;
            lp[x] = primes[j];
        }
    }
}

// 勒让德定理：计算最大指数 i 使得 p^i 整除 n!
int count_fact(int n, int p) {
    int k = 0;
    while (n) {
        k += n/p;
        n /= p;
    }
    return k;
}

int ncr_any_mod(int n, int r) {
    if (r < 0 || n < r) return 0;
    if (n == r || r == 0) return 1 % MOD_ANY;
    int ans = 1 % MOD_ANY;
    for(int i = 2; i <= n; ++i) {
        // 如果当前数是质数
        if (lp[i] == i) {
            // 指数相减：n! 的幂次 - (n-r)! 的幂次 - r! 的幂次
            int cnt = count_fact(n, i) - count_fact(n-r, i) - count_fact(r, i);
            if (cnt > 0) ans = mul(ans, power(i, cnt, MOD_ANY), MOD_ANY);
        }
    }
    return ans;
}
```
##### fibonacci_mod_m 斐波那契数列取模
```cpp
/*
斐波那契数列定义如下递归式：
f[0] = 0, f[1] = 1
f[n] = f[n-1] + f[n-2]
*/

const int MAX = 1e5 + 5;
const int MOD = 1e9 + 7;

// (a + b) % c 的安全加法
int add(int a, int b, int c){int res=a+b;return(res>=c?res-c:res);}
// (a - b) % c 的安全减法，处理负数结果
int mod_neg(int a, int b, int c){int res;if(abs(a-b)<c)res=a-b;else res=(a-b)%c;return(res<0?res+c:res);}
// (a * b) % c 的乘法，防止溢出
int mul(int a, int b, int c){long long res=(long long)a*b;return(res>=c?res%c:res);}

int fibo[MAX];

// 线性预处理函数：时间复杂度 O(N)，空间复杂度 O(N)
void init() {
    fibo[0] = 0, fibo[1] = 1;
    for(int i = 2; i < MAX; ++i) {
        fibo[i] = add(fibo[i-1], fibo[i-2], MOD);
    }
}

// 快速倍增法实现：时间复杂度 O(log n)，空间复杂度 O(log n) 递归栈 + O(N) 预处理表
// 利用公式：
// F(2n) = F(n) * [2*F(n+1) - F(n)]
// F(2n+1) = F(n)^2 + F(n+1)^2
inline int fib(int& x, int& y, long long n) {
    // 较小范围内直接使用预处理结果（查表优化）
    if (n >= 0 && n < MAX - 1) {
        x = fibo[n], y = fibo[n+1];
    }
    else {
        int a, b;
        fib(a, b, n >> 1); // 递归计算 F(n/2) 和 F(n/2 + 1)
        
        // 计算 z = 2*F(n+1) - F(n)
        int z = mod_neg(add(b, b, MOD), a, MOD);
        
        // x = F(2n), y = F(2n+1)
        x = mul(a, z, MOD);
        y = add(mul(a, a, MOD), mul(b, b, MOD), MOD);
        
        // 如果 n 是奇数，利用递推式向后平移一位
        if (n & 1) {
            x = add(x, y, MOD); // 新的 F(n) = F(2n) + F(2n+1)
            // 交换 x 和 y，使得 x = F(n), y = F(n+1)
            swap(x, y);
        }
    }
    return x;
}

// 统一调用接口
inline int fib(long long n) {
    int x = 0, y = 1;
    return fib(x, y, n);
}
```
##### general-combinations 通用组合数工具（处理各种不同范围的 $nCr$）
```cpp
/*
通用组合数取模模板 (nCr % m)
适用于任意整数 n, m, r。除了需要符合 long long 范围外无其他限制。

复杂度分析：时间 O(sqrt(m) + pk + log2(n)*log_pk(n) + log(m))，空间 O(max(p_i^k_i))
- sqrt(m): 对模数 m 进行质因数分解。
- pk: 预处理 p^k 范围内的阶乘（pk 是 m 的质因子幂次）。
- log 部分: 递归计算阶乘模 pk 以及中国剩余定理 (CRT) 的合并。

限制：由于 pk 项的存在，建议 m <= 10^6。
如果 m 是一个巨大的质数，pk 项会导致超时（TLE），此时应改用普通卢卡斯定理。

使用方法：无依赖，直接调用 ncr(n, r, m)。
*/

// 1. 质因数分解：将 m 分解为 p1^e1 * p2^e2...
vector<pair<long long, int>> factorise(long long m) {
    vector<pair<long long, int>> ans;
    for(long long i = 2; i * i <= m; ++i) {
        if (m % i == 0) {
            int e = 0;
            while(m % i == 0) m /= i, e += 1;
            ans.push_back({i, e});
        }
    }
    if (m > 1) ans.push_back({m, 1});
    return ans;
}

long long mul(long long a, long long b, long long c) {
    return (long long)((__int128)a * b % c);
}

long long mod_neg(long long a, long long b, long long c) {
    long long res; if(abs(a-b) < c) res = a - b;
    else res = (a-b) % c;
    return (res < 0 ? res + c : res);
}

// 2. 扩展欧几里得：用于求逆元
long long extended_euclid(long long a, long long b, long long &x, long long &y) {
    long long xx = 0, yy = 1; y = 0; x = 1;
    while(b) {
        long long q = a / b, t = b;
        b = a % b; a = t;
        t = xx; xx = x - q * xx;
        x = t; t = yy;
        yy = y - q * yy; y = t;
    }
    return a;
}

long long mod_inverse(long long a, long long n) {
    long long x, y, z = 0;
    long long d = extended_euclid(a, n, x, y);
    return (d > 1 ? -1 : mod_neg(x, z, n));
}

// 快速幂（普通版与取模版）
long long expo(long long a, long long b) {
    long long x = 1, y = a;
    while(b) {
        if (b&1) x = x * y;
        y = y * y;
        b >>= 1;
    }
    return x;
}

long long power(long long a, long long b, long long c) {
    long long x = 1, y = a;
    while(b) {
        if (b&1) x = mul(x, y, c);
        y = mul(y, y, c);
        b >>= 1;
    }
    return x;
}

// 3. 预处理阶乘：去掉所有质因子 p 后的 i! % pk
vector<long long> init(long long p, long long pk) {
    vector<long long> fact(pk);
    fact[0] = 1;
    for(int i = 1; i < pk; ++i) {
        long long red = i;
        if (red % p == 0) red = 1;
        fact[i] = mul(fact[i-1], red, pk);
    }
    return fact;
}

// 4. 核心：计算 n! % pk (不包含质因子 p 的部分)
long long fact_mod(long long n, long long p, long long pk, vector<long long> &fact) {
    long long res = 1;
    while(n > 0) {
        long long times = n/pk;
        res = mul(res, power(fact[pk-1], times, pk), pk);
        res = mul(res, fact[n%pk], pk);
        n /= p; // 递归处理 n/p, n/p^2...
    }
    return res;
}

// 勒让德定理：统计 n! 中质因子 p 的总个数
long long count_fact(long long n, long long p) {
    long long ans = 0;
    while(n) {
        ans += n/p;
        n /= p;
    }
    return ans;
}

// 5. 计算 C(n, r) % pk
long long ncr(long long n, long long r, long long p, long long e) {
    if (r > n || r < 0) return 0;
    if (r == 0 || n == r) return 1;
    long long _e = count_fact(n, p) - count_fact(r, p) - count_fact(n-r, p);
    if (_e >= e) return 0;
    long long pk = expo(p, e);
    vector<long long> fact = init(p, pk);
    long long ans = fact_mod(n, p, pk, fact);
    ans = mul(ans, mod_inverse(fact_mod(r, p, pk, fact), pk), pk);
    ans = mul(ans, mod_inverse(fact_mod(n-r, p, pk, fact), pk), pk);
    ans = mul(ans, power(p, _e, pk), pk);
    return ans;
}

vector<long long> rem, mods;
vector<pair<long long,pair<long long,long long>>> crt;

// 6. CRT 预处理：计算合并模数所需的参数
void pre_process() {
    crt.clear();
    if (mods.empty()) return;
    long long a = 1, b = 1, m = mods[0];
    crt.push_back({mods[0], {a, b}});
    for(int i = 1; i < (int)mods.size(); ++i) {
        a = mod_inverse(m, mods[i]);
        b = mod_inverse(mods[i], m);
        crt.push_back({m, {a, b}});
        m *= mods[i];
    }
}

// 7. 中国剩余定理合并：将各 p^i 的结果合并为模 m 的结果
long long find_crt() {
    long long ans = rem[0], m = crt[0].first, a, b;
    for(int i = 1; i < (int)mods.size(); ++i) {
        a = crt[i].second.first;
        b = crt[i].second.second;
        m = crt[i].first;
        // ans = (ans * M_inv * M + rem * m_inv * m) % (M * m)
        __int128 M = (__int128)m * mods[i];
        ans = (long long)(((__int128)ans * b % M * mods[i] + (__int128)rem[i] * a % M * m) % M);
    }
    return ans;
}

// 主调用函数：nCr % m
long long ncr(long long n, long long r, long long m) {
    if (m == 1) return 0;
    vector<pair<long long, int>> pf = factorise(m);
    rem.clear();
    mods.clear();
    for(auto it : pf) {
        long long pk = expo(it.first, it.second);
        long long get = ncr(n, r, it.first, it.second);
        rem.push_back(get);
        mods.push_back(pk);
    }
    pre_process();
    return find_crt();
}
```
##### partition(number-theory) 整数划分问题（把一个正整数拆分成若干正整数之和的方案数）
```cpp
/*
 * 算法原理：基于五边形数定理的生成函数
 * 参考：https://en.wikipedia.org/wiki/Partition_(number_theory)#Generating_function
 * 递推式：p(n) = Σ (-1)^(k-1) * p(n - g_k)
 * 其中 g_k 是广义五边形数：k(3k-1)/2
 */

const int MAX = 1e5 + 5;
const int MOD = 1e9 + 7;

// 自定义长整型绝对值函数，避免浮点数精度损失
long long absl(long long a) {
    if (a < 0) return (-a);
    return a;
}

vector<int> idx; // 存储广义五边形数及其正负符号信息
long long dp[MAX]; // dp[i] 表示整数 i 的拆分方案数

// 初始化函数：计算所有小于 MAX 的广义五边形数
// 复杂度 : O(sqrt(n))
void init() {
    for(int i = 1; i < MAX; ++i) {
        // 计算广义五边形数：i(3i-1)/2 和 i(3i+1)/2
        // 并根据定理交替存储符号（k 为奇数时系数为 1，偶数时为 -1）
        int u = i*(3*i-1)/2 * (i%2==0 ? -1:1);
        idx.push_back(u);
        u = i*(3*i+1)/2 * (i%2==0 ? -1:1);
        idx.push_back(u);
        
        // 当五边形数超过 MAX 时停止，因为后续项对 dp 无贡献
        if (absl(u) > MAX) {
            break;
        }
    }
}

// 核心计算函数：利用递推关系计算 DP 数组
// 时间复杂度 : O(n * sqrt(n))，空间复杂度 : O(n)
void calculate() {
    dp[0] = 1; // 基础情况：0 的拆分为 1 种
    int ops = 0;
    for(int i = 1; i < MAX; ++i) {
        for(int j = 0; j < (int)idx.size(); ++j) {
            int sign = (idx[j] < 0 ? -1:1); // 提取公式中的正负号
            long long val = absl(idx[j]);
            
            if (i >= val) {
                ops += 1;
                // 根据五边形数定理累加/累减
                dp[i] += sign * dp[i - val];
            }
            else {
                // 五边形数增长极快，后续项必然大于 i，可直接跳出
                break;
            }
        }
        // 最终结果取模，注意由于有减法操作，需加 MOD 后取模
        // 在取模前 dp[i] 可能达到 6e10（约 2^36），long long 能够安全承载
        dp[i] = (dp[i] % MOD + MOD) % MOD;
    }
}
```
##### stirling 斯特林数
```cpp
// 基础斯特林数计算：使用递推公式 S2(n, k) = S2(n-1, k-1) + k * S2(n-1, k)
// 时间复杂度 : O(n^2)，空间复杂度 : O(n^2)
const int MAX_NAIVE = 1003;
const int MOD_NAIVE = 1e9 + 7;

typedef long long LL;

int add_n(int a, int b, int c) {
    int res = a + b;
    return (res >= c ? res - c : res);
}

int mul_n(int a, int b, int c) {
    LL res = (LL)a * b;
    return (res >= c ? res % c : res);
}

int s2[MAX_NAIVE][MAX_NAIVE];

void stirling_naive(int n) {
    s2[0][0] = 1;
    for(int i = 1; i <= n; ++i) {
        s2[i][0] = 0;
        s2[i][i] = 1;
        for(int j = 1; j < i; ++j) {
            // S2(i, j) = S2(i-1, j-1) + j * S2(i-1, j)
            s2[i][j] = add_n(s2[i-1][j-1], mul_n(s2[i-1][j], j, MOD_NAIVE), MOD_NAIVE);
        }
    }
}

// =====================================================================
// 高级斯特林数计算：使用 FFT 实现 (质数模数且 MOD > MAX)
// 时间复杂度 : O(n log n)，空间复杂度 : O(LIM)
// 注意：在使用前需先调用 preCompute() 和 init()。
// =====================================================================

const int MAX = 1e5 + 5;            // 多项式最大长度
const int MOD = 1e9 + 7;

const double PI = acos(-1.0);
const int LIM = 1 << 18;            // 必须是 2 的幂，大于等于 2 * (MAX)

// 复数结构：比标准库 STL 更快，仅包含算法所需功能
struct COMPLEX {
    double x, y;
    COMPLEX(double a = 0.0, double b = 0.0) : x(a), y(b) {}
    COMPLEX conj() const { return COMPLEX(x, -y); }
    COMPLEX operator + (const COMPLEX& b) const { return COMPLEX(x + b.x, y + b.y); }
    COMPLEX operator - (const COMPLEX& b) const { return COMPLEX(x - b.x, y - b.y); }
    COMPLEX operator * (const double& num) const { return COMPLEX(x * num, y * num); }
    COMPLEX operator / (const double& num) const { return COMPLEX(x / num, y / num); }
    COMPLEX operator * (const COMPLEX& b) const {
        return COMPLEX(x * b.x - y * b.y, y * b.x + x * b.y);
    }
};

COMPLEX W[LIM], invW[LIM];

// 预处理单位根
void preCompute() {
    for(int i = 0; i < LIM/2; ++i) {
        double ang = 2 * PI * i / LIM;
        double _cos = cos(ang), _sin = sin(ang);
        W[i] = COMPLEX(_cos, _sin);
        invW[i] = COMPLEX(_cos, -_sin);
    }
}

// 快速傅里叶变换
void FFT(COMPLEX *a, int n, bool invert = false) {
    for(int i = 1, j = 0; i < n; ++i) {
        int bit = n >> 1;
        for(; j >= bit; bit >>= 1) j -= bit;
        j += bit;
        if (i < j) swap(a[i], a[j]);
    }
    for(int len = 2; len <= n; len <<= 1) {
        for(int i = 0; i < n; i += len) {
            int ind  = 0, add = LIM/len;
            for(int j = 0; j < len/2; ++j) {
                COMPLEX u = a[i+j];
                COMPLEX v = a[i+j+len/2] * (invert ? invW[ind] : W[ind]);
                a[i+j] = u + v;
                a[i+j+len/2] = u - v;
                ind += add;
            }
        }
    }
    if (invert) for(int i = 0; i < n; ++i) a[i] = a[i]/n;
}

COMPLEX f[LIM], g[LIM], ff[LIM], gg[LIM];

// 多项式乘法计算：c[k] = sum_{i=0}^k a[i] b[k-i] % MOD
// 采用了拆分法（Split FFT）来支持大模数下的卷积防止溢出
vector<int> multiply(vector<int> &A, vector<int> &B) {
    int n1 = A.size(), n2 = B.size();
    int final_size = n1 + n2 - 1, N = 1;
    while(N < final_size) N <<= 1;
    vector<int> C(final_size, 0);
    int SQRTMOD = (int)sqrt(MOD) + 10;
    for(int i = 0; i < N; ++i) f[i] = COMPLEX(), g[i] = COMPLEX();
    for(int i = 0; i < n1; ++i) { int v = (A[i] % MOD + MOD) % MOD; f[i] = COMPLEX(v % SQRTMOD, v / SQRTMOD); }
    for(int i = 0; i < n2; ++i) { int v = (B[i] % MOD + MOD) % MOD; g[i] = COMPLEX(v % SQRTMOD, v / SQRTMOD); }
    FFT(f, N), FFT(g, N);
    COMPLEX X, Y, a1, a2, b1, b2;
    for(int i = 0; i < N; ++i) {
        X = f[i], Y = f[(N-i)%N].conj();
        a1 = (X + Y) * COMPLEX(0.5, 0);
        a2 = (X - Y) * COMPLEX(0, -0.5);
        X = g[i], Y = g[(N-i)%N].conj();
        b1 = (X + Y) * COMPLEX(0.5, 0);
        b2 = (X - Y) * COMPLEX(0, -0.5);
        ff[i] = a1 * b1 + a2 * b2 * COMPLEX(0, 1);
        gg[i] = a1 * b2 + a2 * b1;
    }
    FFT(ff, N, 1), FFT(gg, N, 1);
    for(int i = 0; i < final_size; ++i) {
        long long x = llround(ff[i].x) % MOD;
        long long y = llround(ff[i].y) % MOD;
        long long z = llround(gg[i].x) % MOD;
        C[i] = (int)((x + (y * SQRTMOD + z) % MOD * SQRTMOD) % MOD + MOD) % MOD;
    }
    return C;
}

int add(int a, int b, int c) { int res = a + b; return (res >= c ? res - c : res); }
int sub(int a, int b, int c) { int res = a - b; return (res < 0 ? res + c : res); }
int mul(int a, int b, int c) { LL res = (LL)a * b; return (res >= c ? res % c : res); }

int power(int a, int b, int c) {
    int x = 1, y = a;
    while(b) {
        if (b&1) x = mul(x, y, c);
        y = mul(y, y, c);
        b >>= 1;
    }
    return x;
}

int fact[MAX], invp[MAX];

// 预处理阶乘和逆元
void init() {
    fact[0] = 1, invp[0] = 1;
    for(int i = 1; i < MAX; ++i) {
        fact[i] = mul(fact[i-1], i, MOD);
    }
    invp[MAX-1] = power(fact[MAX-1], MOD-2, MOD);
    for(int i = MAX-2; i >= 1; --i) {
        invp[i] = mul(invp[i+1], i+1, MOD);
    }
}

// 基于容斥原理的斯特林数计算：S2(n, k) = (1/k!) * sum_{j=0}^k (-1)^(k-j) * C(k, j) * j^n
// 转换为多项式卷积形式，利用 FFT 求解
vector<int> stirling(int n) {
    n += 1;
    vector<int> A(n), B(n);
    for(int i = 0; i < n; ++i) {
        A[i] = mul(invp[i], power(i, n-1, MOD), MOD);
    }
    for(int i = 0; i < n; ++i) {
        B[i] = i%2 == 1 ? sub(0, invp[i], MOD) : invp[i];
    }
    vector<int> ans = multiply(A, B);
    ans.resize(n);
    return ans;
}
```
##### summation 数列求和/数论分块求和
```cpp
// =====================================================================
// 方案一：拉格朗日插值法计算 Summation(i^k)
// 时间复杂度 : 预处理 O(MAX_LAG)，单次查询 O(k log MOD)
// 空间复杂度 : O(MAX_LAG)
// 原理：自然数 k 次幂的和是一个 k+1 次多项式，通过前 k+2 个点即可唯一确定多项式
// =====================================================================
const int MAX_LAG = 1e6 + 6;
const int MOD = 1e9 + 7;

int add(int a, int b, int c) { int r = a + b; return r >= c ? r - c : r; }
int mod_neg(long long a, long long b, int c) { long long r = (a - b) % c; return (int)(r < 0 ? r + c : r); }
int mul(int a, int b, int c) { return (int)((long long)a * b % c); }
int power(long long a, long long b, int c) {
    int r = 1 % c, x = (int)((a % c + c) % c);
    while (b) { if (b & 1) r = mul(r, x, c); x = mul(x, x, c); b >>= 1; }
    return r;
}
int mod_inverse(int a, int m) { return power(a, m - 2, m); }

vector<int> vals;
int invp[MAX_LAG], invp2[MAX_LAG];

// 线性预处理逆元，用于插值公式中的分母计算
void pre_compute_lagrange() {
    invp[1] = 1;
    for(int i = 2; i < MAX_LAG; ++i) {
        invp[i] = mul(MOD - MOD / i, invp[MOD % i], MOD);
    }
    for(int i = 1; i < MAX_LAG; ++i) {
        invp2[i] = mod_neg(0, invp[i], MOD); // (MOD - i)^(-1) ≡ -i^(-1) (mod MOD)
    }
}

// 核心函数：计算 1^k + 2^k + ... + n^k
inline int summation_lagrange(long long n, int k) {
    vals.clear();
    int sum = 0;
    vals.push_back(sum); // 0^k = 0
    // 1. 预处理前 k+1 个点：(i, f(i))
    for(int i = 0; i <= k; ++i) {
        sum = add(sum , power(i + 1, k, MOD), MOD);
        vals.push_back(sum);
    }
    
    n %= MOD;
    if (n < (long long)vals.size()) return vals[n];
    
    int ans = 0;
    int store = 1, temp;
    
    // 2. 拉格朗日插值预处理：计算公式中的公共乘积部分
    for(int j = 1; j < (int)vals.size(); ++j) {
        store = mul(store, mod_neg(n, j, MOD), MOD);
        store = mul(store, invp2[j], MOD);
    }
    
    // 3. 线性扫一遍完成插值计算
    for(int i = 0; i < (int)vals.size(); ++i) {
        ans = add(ans, mul(vals[i], store, MOD), MOD);
        if (i + 1 == (int)vals.size()) break;
        // 更新 store，为计算下一个基函数做准备
        temp = mul(mod_neg(n, i, MOD), mod_inverse(mod_neg(n, (i + 1), MOD), MOD), MOD);
        store = mul(store, temp, MOD);
        temp = mul(mod_neg(i, ((int)vals.size() - 1), MOD), invp[i + 1], MOD);
        store = mul(store, temp, MOD);
    }
    return ans;
}

// =====================================================================
// 方案二：利用第二类斯特林数计算（类似伯努利公式效果）
// 时间复杂度：预处理 O(k^2)，单次查询 O(k)
// 空间复杂度：O(k^2)
// 适用场景：k 较小（如 1000 左右）但查询次数较多
// =====================================================================
const int MAX_BER = 1e3 + 3;

int invp_ber[MAX_BER + 1];
int S[MAX_BER][MAX_BER]; // 存储第二类斯特林数相关的系数

void generate_bernoulli() {
    invp_ber[1] = 1;
    for(int i = 2; i <= MAX_BER; ++i) {
        invp_ber[i] = mul(MOD - MOD / i, invp_ber[MOD % i], MOD);
    }
    S[0][0] = 1;
    for (int i = 1; i < MAX_BER; ++i) {
        S[i][0] = 0;
        for (int j = 1; j <= i; ++j) {
            // 递推公式：S2(i, j) = S2(i-1, j-1) + j * S2(i-1, j)
            S[i][j] = (int)((long long)S[i - 1][j] * j % MOD);
            S[i][j] = add(S[i][j], S[i-1][j-1], MOD);
        }
    }
    // 结合下降阶乘幂的性质进行系数转化
    for(int i = 1; i < MAX_BER; ++i) {
        for(int j = 1; j <= i; ++j) {
            S[i][j] = (int)((long long)S[i][j] * invp_ber[j + 1] % MOD);
        }
    }
}

int solve_bernoulli(long long n, int k) {
    n %= MOD;
    if (k == 0) return (int)n;
    
    int p = 1;
    long long res = 0;
    for (int j = 0; j <= k; ++j) {
        // 累乘 (n + 1 - j)
        p = (int)((long long)p * mod_neg(n + 1 - j, 0, MOD) % MOD);
        res = (res + (long long)S[k][j] * p) % MOD;
    }
    return (int)res;
}
```
##### 线性基解决XOR相关问题
```cpp
// 时间复杂度: insert/query_max/query_min/contains/query_kth 均为 O(B)，rebuild/merge 为 O(B^2)（B = 61）
// 空间复杂度: O(B)
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

const int LB_MAX_BIT = 60;         // 处理 0 ~ 2^60-1 范围内的数
long long lb_p[LB_MAX_BIT + 1];    // 线性基数组
bool lb_has_zero;                  // 记录原集合是否能异或出 0 (即是否存在线性相关)
int lb_cnt;                        // 线性基的大小（秩）
vector<long long> lb_d;            // 用于求第 k 小的重构数组

void lb_init() {
    fill(lb_p, lb_p + LB_MAX_BIT + 1, 0);
    lb_has_zero = false;
    lb_cnt = 0;
    lb_d.clear();
}

// 1. 插入一个数 x
bool lb_insert(long long x) {
    for (int i = LB_MAX_BIT; i >= 0; --i) {
        if ((x >> i) & 1) {
            if (!lb_p[i]) {
                lb_p[i] = x;
                lb_cnt++;
                return true; // 插入成功
            }
            x ^= lb_p[i];
        }
    }
    lb_has_zero = true; // x 消成了 0，说明原集合线性相关，可以凑出 0
    return false;
}

// 2. 查询子集最大异或和
long long lb_query_max() {
    long long res = 0;
    for (int i = LB_MAX_BIT; i >= 0; --i) {
        if ((res ^ lb_p[i]) > res) {
            res ^= lb_p[i];
        }
    }
    return res;
}

// 3. 查询子集非零最小异或和
long long lb_query_min() {
    for (int i = 0; i <= LB_MAX_BIT; ++i) {
        if (lb_p[i]) return lb_p[i];
    }
    return 0;
}

// 4. 判断 x 能否由非空子集异或得到
bool lb_contains(long long x) {
    if (x == 0) return lb_has_zero;
    for (int i = LB_MAX_BIT; i >= 0; --i) {
        if ((x >> i) & 1) {
            if (!lb_p[i]) return false;
            x ^= lb_p[i];
        }
    }
    return true;
}

// 5. 重构线性基（简化为行阶梯形），为求第 k 小做准备
void lb_rebuild() {
    lb_d.clear();
    long long tmp[LB_MAX_BIT + 1];
    for (int i = 0; i <= LB_MAX_BIT; ++i) tmp[i] = lb_p[i];

    // 高斯消元，使得对于每个 p[i]，比它低的最高位上如果对应 p[j] 不为 0，消去该位上的 1
    for (int i = LB_MAX_BIT; i >= 0; --i) {
        if (!tmp[i]) continue;
        for (int j = i - 1; j >= 0; --j) {
            if ((tmp[i] >> j) & 1) {
                tmp[i] ^= tmp[j];
            }
        }
    }
    for (int i = 0; i <= LB_MAX_BIT; ++i) {
        if (tmp[i]) lb_d.push_back(tmp[i]);
    }
}

// 6. 查询第 k 小异或和 (1-indexed)
// 注意：需先调用 lb_rebuild()
long long lb_query_kth(long long k) {
    if (k <= 0) return -1;
    if (lb_has_zero) k--; // 如果能凑出 0，0 是最小的（第 1 小），k 需要偏移
    if (k == 0) return 0;
    if (lb_d.size() < 63 && (unsigned long long)k >= (1ULL << lb_d.size())) return -1; // 超过可表示的异或和种类上限

    long long res = 0;
    for (size_t i = 0; i < lb_d.size(); ++i) {
        if (((unsigned long long)k >> i) & 1) {
            res ^= lb_d[i];
        }
    }
    return res;
}

// 7. 将另一组线性基 other_p 合并到当前线性基
void lb_merge(const long long other_p[], bool other_has_zero) {
    for (int i = LB_MAX_BIT; i >= 0; --i) {
        if (other_p[i]) {
            lb_insert(other_p[i]);
        }
    }
    if (other_has_zero) lb_has_zero = true;
}
```
#### Modular arithmetic 模运算/同余
##### binomial_sum_mod_p 二项式系数和取模
```cpp
/*
Calculates the sum of C(n, i) mod p in complexity O(sqrt(K) * log(K))
核心原理：分块倍增 + 多项式平移 (Lagrange Interpolation Shift)
适用场景：N, K, P 均为 10^9 级别且 P 为质数（且 P > sqrt(K)）
时间复杂度: O(sqrt(K) * log(K))
空间复杂度: O(sqrt(K))
*/

#include <bits/stdc++.h>
using namespace std;

const double BS_PI = acos(-1.0);
const int BS_LIM = 1 << 18; // >= 4 * sqrt(K)

struct BSComplex {
    double x, y;
    BSComplex(double a = 0.0, double b = 0.0) : x(a), y(b) {}
    BSComplex conj() const { return BSComplex(x, -y); }
    BSComplex operator+(const BSComplex &b) const { return BSComplex(x + b.x, y + b.y); }
    BSComplex operator-(const BSComplex &b) const { return BSComplex(x - b.x, y - b.y); }
    BSComplex operator*(const BSComplex &b) const { return BSComplex(x * b.x - y * b.y, x * b.y + y * b.x); }
};

BSComplex bs_w[BS_LIM], bs_fa[BS_LIM], bs_fb[BS_LIM], bs_fc[BS_LIM], bs_fd[BS_LIM];
int bs_rev[BS_LIM];

long long bs_qpow(long long a, long long b, long long mod) {
    long long r = 1 % mod;
    a = (a % mod + mod) % mod;
    for (; b; b >>= 1, a = a * a % mod) if (b & 1) r = r * a % mod;
    return r;
}

void bs_fft(BSComplex *a, int n, bool inv) {
    for (int i = 0; i < n; ++i) if (i < bs_rev[i]) swap(a[i], a[bs_rev[i]]);
    for (int len = 2; len <= n; len <<= 1) {
        double ang = 2.0 * BS_PI / len * (inv ? -1 : 1);
        BSComplex wn(cos(ang), sin(ang));
        for (int i = 0; i < n; i += len) {
            BSComplex w(1, 0);
            for (int j = 0; j < len / 2; ++j) {
                BSComplex u = a[i + j], v = a[i + j + len / 2] * w;
                a[i + j] = u + v;
                a[i + j + len / 2] = u - v;
                w = w * wn;
            }
        }
    }
    if (inv) for (int i = 0; i < n; ++i) a[i].x /= n, a[i].y /= n;
}

// 任意模数 Split FFT 多项式乘法
vector<int> bs_poly_mul(const vector<int> &A, const vector<int> &B, int mod) {
    if (A.empty() || B.empty()) return {};
    int sz = (int)A.size() + (int)B.size() - 1, n = 1, lg = 0;
    while (n < sz) n <<= 1, ++lg;
    for (int i = 0; i < n; ++i) bs_rev[i] = (bs_rev[i >> 1] >> 1) | ((i & 1) << (lg - 1));
    const int M = 32768;
    for (int i = 0; i < n; ++i) {
        int a = i < (int)A.size() ? A[i] : 0;
        int b = i < (int)B.size() ? B[i] : 0;
        bs_fa[i] = BSComplex(a & (M - 1), a >> 15);
        bs_fb[i] = BSComplex(b & (M - 1), b >> 15);
    }
    bs_fft(bs_fa, n, false);
    bs_fft(bs_fb, n, false);
    for (int i = 0; i < n; ++i) {
        int j = (n - i) & (n - 1);
        BSComplex a1 = (bs_fa[i] + bs_fa[j].conj()) * BSComplex(0.5, 0);
        BSComplex a2 = (bs_fa[i] - bs_fa[j].conj()) * BSComplex(0, -0.5);
        BSComplex b1 = (bs_fb[i] + bs_fb[j].conj()) * BSComplex(0.5, 0);
        BSComplex b2 = (bs_fb[i] - bs_fb[j].conj()) * BSComplex(0, -0.5);
        bs_fc[i] = a1 * b1 + a2 * b2 * BSComplex(0, 1);
        bs_fd[i] = a1 * b2 + a2 * b1;
    }
    bs_fft(bs_fc, n, true);
    bs_fft(bs_fd, n, true);
    vector<int> C(sz);
    for (int i = 0; i < sz; ++i) {
        long long x = llround(bs_fc[i].x) % mod;
        long long y = llround(bs_fd[i].x) % mod;
        long long z = llround(bs_fc[i].y) % mod;
        C[i] = (int)(((x + (y << 15) + ((z % mod) << 30)) % mod + mod) % mod);
    }
    return C;
}

// 批量求逆元 O(n + log mod)
vector<int> bs_batch_inv(const vector<int> &a, int mod) {
    int n = a.size();
    vector<int> pre(n + 1, 1), res(n);
    for (int i = 0; i < n; ++i) pre[i + 1] = (long long)pre[i] * (a[i] ? a[i] : 1) % mod;
    long long inv = bs_qpow(pre[n], mod - 2, mod);
    for (int i = n - 1; i >= 0; --i) {
        res[i] = a[i] ? (long long)pre[i] * inv % mod : 0;
        if (a[i]) inv = inv * a[i] % mod;
    }
    return res;
}

// 拉格朗日连续点值平移：已知次数 <= d 的多项式在 0..d 的点值 y，求在 m, m+1, ..., m+cnt-1 处的点值
vector<int> lagrange_shift(const vector<int> &y, long long m, int cnt, int mod, const vector<int> &invf) {
    int d = (int)y.size() - 1;
    m = (m % mod + mod) % mod;
    vector<int> A(d + 1), B(d + cnt);
    for (int i = 0; i <= d; ++i) {
        long long c = (long long)y[i] * invf[i] % mod * invf[d - i] % mod;
        if ((d - i) & 1) c = (mod - c) % mod;
        A[i] = (int)c;
    }
    vector<int> denom(d + cnt);
    for (int t = 0; t < d + cnt; ++t) denom[t] = (int)((m - d + t + mod) % mod);
    B = bs_batch_inv(denom, mod);
    vector<int> conv = bs_poly_mul(A, B, mod);

    vector<int> res(cnt);
    long long prod = 1;
    for (int i = 0; i <= d; ++i) prod = prod * ((m - i + mod) % mod) % mod;
    for (int k = 0; k < cnt; ++k) {
        long long pt = (m + k) % mod;
        if (pt <= d) {
            res[k] = y[pt];
        } else {
            res[k] = (long long)conv[d + k] * prod % mod;
        }
        // 更新滑动窗口乘积 prod = prod_{i=0..d} (m + k + 1 - i)
        if (k + 1 < cnt) {
            long long out_val = (m + k - d + mod) % mod;
            long long in_val = (m + k + 1) % mod;
            if (out_val == 0) {
                prod = 1;
                for (int i = 0; i <= d; ++i) prod = prod * ((m + k + 1 - i + mod) % mod) % mod;
            } else {
                prod = prod * B[k] % mod * in_val % mod;
            }
        }
    }
    return res;
}

// 核心函数：O(sqrt(K) log K) 计算 sum_{i=0..K} C(N, i) mod p
int binomial_sum_mod_p(int N, int K, int mod) {
    if (mod == 1) return 0;
    if (K < 0) return 0;
    if (K == 0) return 1 % mod;
    if (N <= K) return (int)bs_qpow(2, N, mod);
    // 利用对称性优化
    if ((long long)K * 2 > N) {
        long long total = bs_qpow(2, N, mod);
        return (int)((total - binomial_sum_mod_p(N, N - K - 1, mod) + mod) % mod);
    }

    int B = (int)sqrt(K);
    if (B <= 1) {
        long long ans = 1, cur = 1;
        for (int i = 1; i <= K; ++i) {
            cur = cur * (N - i + 1) % mod * bs_qpow(i, mod - 2, mod) % mod;
            ans = (ans + cur) % mod;
        }
        return (int)ans;
    }

    // 预处理阶乘逆元 0..2B
    vector<int> fac(2 * B + 2, 1), invf(2 * B + 2, 1);
    for (int i = 1; i <= 2 * B + 1; ++i) fac[i] = (long long)fac[i - 1] * i % mod;
    invf[2 * B + 1] = (int)bs_qpow(fac[2 * B + 1], mod - 2, mod);
    for (int i = 2 * B; i >= 0; --i) invf[i] = (long long)invf[i + 1] * (i + 1) % mod;

    long long invB = bs_qpow(B, mod - 2, mod);

    // 倍增计算 P_d(tB), Q_d(tB), S_d(tB) 在 t = 0..d 处的点值
    // P_d(x) = prod_{j=0..d-1}(N-x-j), Q_d(x) = prod_{j=1..d}(x+j), S_d(x)/Q_d(x) = sum_{j=0..d-1} C(N,x+j)/C(N,x)
    vector<int> P = {N % mod, (N - B % mod + mod) % mod};
    vector<int> Q = {1, (B + 1) % mod};
    vector<int> S = {1, (B + 1) % mod};

    int cur_d = 1;
    int top_bit = 31 - __builtin_clz(B);
    for (int bit = top_bit - 1; bit >= 0; --bit) {
        // 1. 倍增 cur_d -> 2 * cur_d
        vector<int> P_ext = lagrange_shift(P, cur_d + 1, cur_d, mod, invf);
        vector<int> Q_ext = lagrange_shift(Q, cur_d + 1, cur_d, mod, invf);
        vector<int> S_ext = lagrange_shift(S, cur_d + 1, cur_d, mod, invf);
        vector<int> P0 = P, Q0 = Q, S0 = S;
        P0.insert(P0.end(), P_ext.begin(), P_ext.end());
        Q0.insert(Q0.end(), Q_ext.begin(), Q_ext.end());
        S0.insert(S0.end(), S_ext.begin(), S_ext.end());

        long long shift_dx = (long long)cur_d * invB % mod;
        vector<int> P1 = lagrange_shift(P, shift_dx, 2 * cur_d + 1, mod, invf);
        vector<int> Q1 = lagrange_shift(Q, shift_dx, 2 * cur_d + 1, mod, invf);
        vector<int> S1 = lagrange_shift(S, shift_dx, 2 * cur_d + 1, mod, invf);

        int nd = cur_d * 2;
        P.resize(nd + 1); Q.resize(nd + 1); S.resize(nd + 1);
        for (int t = 0; t <= nd; ++t) {
            P[t] = (long long)P0[t] * P1[t] % mod;
            Q[t] = (long long)Q0[t] * Q1[t] % mod;
            S[t] = ((long long)S0[t] * Q1[t] + (long long)P0[t] * S1[t]) % mod;
        }
        cur_d = nd;

        // 2. 若该二进制位为 1，推进 cur_d -> cur_d + 1
        if ((B >> bit) & 1) {
            int lastP = lagrange_shift(P, cur_d + 1, 1, mod, invf)[0];
            int lastQ = lagrange_shift(Q, cur_d + 1, 1, mod, invf)[0];
            int lastS = lagrange_shift(S, cur_d + 1, 1, mod, invf)[0];
            P.push_back(lastP); Q.push_back(lastQ); S.push_back(lastS);
            for (int t = 0; t <= cur_d + 1; ++t) {
                long long x = (long long)t * B % mod;
                long long mulQ = (x + cur_d + 1) % mod;
                long long mulP = (N - x - cur_d + 2LL * mod) % mod;
                S[t] = (long long)(S[t] + P[t]) % mod * mulQ % mod;
                P[t] = (long long)P[t] * mulP % mod;
                Q[t] = (long long)Q[t] * mulQ % mod;
            }
            cur_d++;
        }
    }

    // 批量求 Q[0..B-1] 的逆元，累加前 B 块 (0 .. B^2 - 1)
    vector<int> Q_blk(Q.begin(), Q.begin() + B);
    vector<int> invQ = bs_batch_inv(Q_blk, mod);
    long long ans = 0, cur_c = 1; // cur_c = C(N, t * B)
    for (int t = 0; t < B; ++t) {
        ans = (ans + cur_c * S[t] % mod * invQ[t]) % mod;
        cur_c = cur_c * P[t] % mod * invQ[t] % mod;
    }

    // 暴力累加剩余项 i = B^2 .. K
    for (int i = B * B; i <= K; ++i) {
        ans = (ans + cur_c) % mod;
        if (i < K) cur_c = cur_c * (N - i) % mod * bs_qpow(i + 1, mod - 2, mod) % mod;
    }
    return (int)ans;
}

int main() {
    printf("%d\n", binomial_sum_mod_p(2e9, 1e9, 1e9 + 7));
    return 0;
}
```
##### chinese_remainder 中国剩余定理 (CRT)
```cpp
/*
 * Chinese Remainder Theorem (CRT) Implementation
 * 时间复杂度: Pre-process O(N log M), Find O(N)
 * 空间复杂度: O(N)
 * Requirement: Modulus values (mods) must be pairwise co-prime.
 */

#include <vector>
#include <cmath>
#include <iostream>

using namespace std;

// Rem 存储余数序列 (a_i)，Mods 存储模数序列 (m_i)
vector<long long> rem, mods;

// crt 存储预处理信息：{当前的模数乘积 M, {M 对下一个 m_i 的逆元, 下一个 m_i 对 M 的逆元}}
vector<pair<long long, pair<long long, long long>>> crt;

/**
 * 带有负数保护的取模运算
 * 计算 (a - b) % c，确保结果在 [0, c-1] 范围内
 */
long long mod_neg(long long a, long long b, long long c) {
    long long res = (a - b) % c;
    return (res < 0 ? res + c : res);
}

/**
 * 扩展欧几里得算法 (EXGCD)
 * 求 ax + by = gcd(a, b) 的一组解
 */
template<typename T> T extended_euclid(T a, T b, T &x, T &y) {
    T xx = 0, yy = 1; y = 0; x = 1;
    while (b) {
        T q = a / b, t = b;
        b = a % b; a = t;
        t = xx; xx = x - q * xx;
        x = t; t = yy;
        yy = y - q * yy; y = t;
    }
    return a;
}

/**
 * 费马小定理/EXGCD 求模逆元
 * 返回 a 在模 n 意义下的逆元，若不存在则返回 -1
 */
template<typename T> T mod_inverse(T a, T n) {
    T x, y;
    T d = extended_euclid(a, n, x, y);
    // 如果 gcd(a, n) != 1，则逆元不存在
    return (d > 1 ? -1 : (x % n + n) % n);
}

/**
 * CRT 预处理函数
 * 在 mods 数组填满后调用，提前计算合并过程中需要的逆元和累乘模数
 * 若存在不互质模数则返回 false
 */
bool pre_process() {
    if (mods.empty()) return true;
    crt.clear();
    
    long long a = 1, b = 1, m = mods[0];
    // 第一项存入初始模数
    crt.push_back({mods[0], {a, b}});
    
    for (int i = 1; i < (int)mods.size(); ++i) {
        // a = m % mods[i] 的逆元
        a = mod_inverse(m, mods[i]);
        // b = mods[i] % m 的逆元
        b = mod_inverse(mods[i], m);
        if (a == -1 || b == -1) return false;
        
        crt.push_back({m, {a, b}});
        // 增量合并模数：M = m1 * m2 * ... * mi
        m *= mods[i];
    }
    return true;
}

/**
 * 执行 CRT 合并计算
 * 返回满足所有同余方程的最小非负整数解 ans
 */
long long find_crt() {
    if (rem.empty() || mods.empty()) return 0;
    
    long long ans = (rem[0] % mods[0] + mods[0]) % mods[0];
    long long m = crt[0].first; // 初始模数
    long long a, b;
    
    for (int i = 1; i < (int)mods.size(); ++i) {
        a = crt[i].second.first;  // 预存的逆元1
        b = crt[i].second.second; // 预存的逆元2
        m = crt[i].first;         // 之前的模数乘积 M
        long long ri = (rem[i] % mods[i] + mods[i]) % mods[i];
        
        // 利用公式：ans = (ans * m_i * inv_mi + rem_i * M * inv_M) % (M * m_i)
        __int128 M = (__int128)m * mods[i];
        ans = (long long)(((__int128)ans * b % M * mods[i] + (__int128)ri * a % M * m) % M);
    }
    return ans;
}
```
##### count_primes 素数计数函数
```cpp
// 时间复杂度: 预处理 O(MAX * M)，单次 lehmer_pi(x) 约 O(x^(2/3) / log^2 x)
// 空间复杂度: O(MAX * M)（约 64 MB）
// MAX 约等于 2*sqrt(MAXN)，用于线性筛和 phi 表预处理的上限
const int MAX = 2e6 + 5; 
// M 取 7，即前 7 个素数积超过 MAX 的最小 x，用于 phi 函数周期性加速
const int M = 7;    

vector<int> lp, primes, pi;
int phi[MAX+1][M+1], sz[M+1];

// 线性筛：计算最小质因子 lp、素数表 primes 和前缀 pi 函数
void factor_sieve() {
    lp.resize(MAX);
    pi.resize(MAX);
    lp[1] = 1;
    pi[0] = pi[1] = 0;
    for (int i = 2; i < MAX; ++i) {
        if (lp[i] == 0) {
            lp[i] = i;
            primes.emplace_back(i);
        }
        for (int j = 0; j < primes.size() && primes[j] <= lp[i]; ++j) {
            int x = i * primes[j];
            if (x >= MAX) break;
            lp[x] = primes[j];
        }
        pi[i] = primes.size();
    }
}

// 初始化：计算 phi[n][0] 基础值及 phi[n][i] 递推表
void init() {
    factor_sieve();
    for(int i = 0; i <= MAX; ++i) {
        phi[i][0] = i;
    }
    sz[0] = 1;
    for(int i = 1; i <= M; ++i) {
        sz[i] = primes[i-1]*sz[i-1]; // 计算前 i 个素数的乘积（周期）
        for(int j = 1; j <= MAX; ++j) {
            // 递推式：phi(n, i) = phi(n, i-1) - phi(n / p_{i-1}, i-1)
            phi[j][i] = phi[j][i-1] - phi[j/primes[i-1]][i-1];
        }
    }
}

// 鲁棒的正整数平方根，防止浮点误差
int sqrt2(long long x) {
    if (x <= 0) return 0;
    long long r = (long long)sqrt((double)x);
    while (r * r > x) --r;
    while ((r + 1) * (r + 1) <= x) ++r;
    return (int)r;
}

// 鲁棒的正整数立方根，防止浮点误差
int cbrt3(long long x) {
    if (x <= 0) return 0;
    long long r = (long long)cbrt((double)x);
    while (r * r * r > x) --r;
    while ((r + 1) * (r + 1) * (r + 1) <= x) ++r;
    return (int)r;
}

// 计算 phi(x, s)：不超过 x 且不被前 s 个素数整除的数字个数
long long getphi(long long x, int s) {
    if (x == 0) return 0;
    if (s == 0) return x;
    // 优化 1：命中预处理表，利用 phi 函数的周期性加速
    if (s <= M) {
        return phi[x % sz[s]][s] + (x / sz[s]) * phi[sz[s]][s];
    }
    // 优化 2：x 较小时利用预处理的 pi 函数直接返回
    long long ps = primes[s - 1];
    if (x < MAX && x <= ps * ps) {
        return max(1, pi[x] - s + 1);
    }
    // 优化 3：x 较小时的二级递归展开优化
    if (x < MAX && x / ps <= ps * ps) {
        int sx = pi[sqrt2(x)];
        long long ans = pi[x] - (long long)(sx + s - 2) * (sx - s + 1) / 2;
        for (int i = s + 1; i <= sx; ++i) {
            ans += pi[x / primes[i - 1]];
        }
        return ans;
    }
    return getphi(x, s - 1) - getphi(x / ps, s - 1);
}

// 基础 pi(x) 计算接口，包含 P2 部分的初步处理
long long getpi(long long x) {
    if (x < MAX) return pi[x];
    int cx = cbrt3(x), sx = sqrt2(x);
    long long ans = getphi(x, pi[cx]) + pi[cx] - 1;
    for (int i = pi[cx] + 1, ed = pi[sx]; i <= ed; ++i) {
        ans -= getpi(x / primes[i - 1]) - i + 1;
    }
    return ans;
}

// 核心 Lehmer 算法实现：递归计算 pi(x)
long long lehmer_pi(long long x) {
    if(x < MAX)   return pi[x];
    // 计算 a = pi(x^(1/4)), b = pi(x^(1/2)), c = pi(x^(1/3))
    int a = (int)lehmer_pi(sqrt2(sqrt2(x)));
    int b = (int)lehmer_pi(sqrt2(x));
    int c = (int)lehmer_pi(cbrt3(x));
    
    // 核心公式：phi(x, a) + (b+a-2)*(b-a+1)/2 - sum(lehmer_pi(x/p_i)) - P2
    long long sum = getphi(x, a) + (long long)(b + a - 2) * (b - a + 1) / 2;
    for (int i = a + 1; i <= b; i++) {
        long long w = x / primes[i-1];
        sum -= lehmer_pi(w);
        if (i > c) continue;
        // 计算 P2 项
        long long lim = lehmer_pi(sqrt2(w));
        for (int j = i; j <= lim; j++) {
            sum -= lehmer_pi(w / primes[j-1]) - (j - 1);
        }
    }
    return sum;
}
```
##### discrete_log 离散对数(BSGS 算法)
```cpp
// 离散对数实现 (Discrete log implementations)
// 时间复杂度: 均摊 O(sqrt(c) * log c)
// 空间复杂度: O(sqrt(c))

/**
 * 带有负数保护的乘法取模
 * 计算 (a * b) % c，确保结果在 [0, c-1]
 */
int mod_neg(int a, int b, int c) {
    long long res = (long long)a * b % c;
    if (res < 0) res += c;
    return (int)res;
}

// 基础乘法取模优化
int mul(int a, int b, int c) {
    long long res = (long long)a * b;
    return (res >= c ? res % c : res);
}

// 扩展欧几里得算法：求 ax + by = gcd(a, b)
template<typename T> T extended_euclid(T a, T b, T &x, T &y) {
    T xx = 0, yy = 1; y = 0; x = 1;
    while(b) {
        T q = a / b, t = b;
        b = a % b; a = t;
        t = xx; xx = x - q * xx;
        x = t; t = yy;
        yy = y - q * yy; y = t;
    }
    return a;
}

/**
 * 求解最小非负整数 x 满足 a^x ≡ b (mod c)
 * 采用扩展大步小步算法 (Extended BSGS)，支持 gcd(a, c) > 1
 * 失败返回 -1
 */
int baby_step_giant_leap(int a, int b, int c) {
    a %= c; b %= c;
    if (c == 1 || b == 1) return 0;
    int temp = 1 % c, cnt = 0, d = 1, x = a, z = b, y;
    
    // 1. 暴力预处理较小的幂次（通常处理 0 到 31 次幂，防止消因子过程中遗漏解）
    for(int i = 0; i < 32; ++i) {
        if (temp == b) return i;
        temp = mul(temp, a, c);
    }
    
    // 2. 扩展处理：当 gcd(a, c) > 1 时进行约化
    int res = __gcd(a, c);
    while(res > 1) {
        if (b % res) return -1; // 根据扩展欧几里得定理，若 b 不除以 res 则无解
        b /= res;
        c /= res;
        d = mul(d, a/res, c); // 累积系数 d = (a/res_1 * a/res_2 ...)
        res = __gcd(a, c);
        cnt += 1; // 记录约化次数
    }
    
    // 3. 标准 BSGS 过程：分块大小 n = ceil(sqrt(c))
    int n = ceil(sqrt(c));
    int base = 1, v;
    unordered_map<int,int> vals;
    
    // Baby-step: 预处理 a^i (mod c) 存入 map
    for(int i = 0; i < n; ++i) {
        if (!vals.count(base))
            vals[base] = i;
        base = mul(base, a, c);
    }
    
    // Giant-leap: 寻找满足 d * (a^n)^i * a^j ≡ b (mod c) 的解
    for (int i = 0; i < n; ++i) {
        // 利用 EXGCD 求逆元或抵消系数 d
        z = extended_euclid(d, c, x, y);
        if (b % z != 0) return -1;
        v = c / z;
        x = mod_neg(b / z, x, v);
        
        if (vals.count(x)) {
            // 返回结果：巨步次数 * n + 约化次数 + 小步次数
            return i * n + cnt + vals[x];
        }
        d = mul(d, base, c); // 更新巨步系数
    }
    return -1;
}
```
##### euclid_diophantine 扩展欧几里得/丢番图方程
```cpp
// 扩展欧几里得算法与 GCD 计算 (Extended Eulclid Algorithms and gcd calculations)
// 使用扩展欧几里得算法计算任意数的模逆元 (Mod-Inverse for any number using extended euclid algorithms)
// 时间复杂度: gcd/lcm/exgcd/mod_inverse/diophantine/check 为 O(log max(a, b))，基础模运算 O(1)，同余方程求解 O(log max(a, n) + d)
// 空间复杂度: 除同余方程解集 O(d) 外均为 O(1)

template<typename T> T gcd(T a, T b) {
    return (b ? __gcd(a,b): a);
}

template<typename T> T lcm(T a, T b) {
    if (a == 0 || b == 0) return 0;
    return (a * (b / gcd(a,b)));
}

// 模加法优化
int add(int a, int b, int c) {
    int res = a + b;
    return (res >= c ? res - c : res);
}

// 带有负数保护的模减法
int mod_neg(int a, int b, int c) {
    int res; if(abs(a-b) < c) res = a - b;
    else res = (a-b) % c;
    return (res < 0 ? res + c : res);
}

// 模乘法，使用 long long 防止溢出
int mul(int a, int b, int c) {
    long long res = (long long)a * b;
    return (res >= c ? res % c : res);
}

// 扩展欧几里得算法 (Extended Euclid algorithm)
// 返回 d = gcd(a, b)
// 同时求出一组解 x, y 满足 d = ax + by
// 复杂度 (Complexity) : O(log(max(a, b)))
template<typename T> T extended_euclid(T a, T b, T &x, T &y) {
    T xx = 0, yy = 1; y = 0; x = 1;
    while(b) {
        T q = a / b, t = b;
        b = a % b; a = t;
        t = xx; xx = x - q * xx;
        x = t; t = yy;
        yy = y - q * yy; y = t;
    }
    return a;
}

// 求解线性同余方程 ax ≡ b (mod n) 的所有解 (finds all solutions)
vector<long long> modular_linear_equation_solver(long long a, long long b, long long n) {
    long long x, y;
    vector<long long> solutions;
    long long d = extended_euclid(a, n, x, y);
    if (b % d == 0) {
        long long x0 = ((__int128)x * (b / d) % n + n) % n;
        for (long long i = 0; i < d; i++)
            solutions.push_back((x0 + i * (n / d)) % n);
    }
    return solutions;
}

// 求 a 在模 n 意义下的逆元 (Find modulo inverse)
// 计算 b 满足 ab ≡ 1 (mod n)，失败返回 -1
// 复杂度 (Complexity) : O(log(n))
// 注意：该函数需要单独处理 N = 1 的情况，否则会产生错误结果 (HANDLE THE CASE OF N = 1 SEPARATELY)
template<typename T> T mod_inverse(T a, T n) {
    T x, y;
    T d = extended_euclid(a, n, x, y);
    return (d > 1 ? -1 : (x % n + n) % n);
}

// 求解线性丢番图方程 ax + by = c (computes x and y such that ax + by = c)
// 返回 true 表示有解，false 表示无解
bool linear_diophantine(long long a, long long b, long long c, long long &x, long long &y) {
    long long d = extended_euclid(a, b, x, y);
    if (c % d != 0) return false;
    x *= c / d;
    y *= c / d;
    return true;
}

// 检查 ax + by = n (a > 0, b > 0) 是否存在非负整数解 (x >= 0 且 y >= 0)
// 利用线性方程通解来判断结果 (use linear equation and genral solution to get the result)
bool check(long long a, long long b, long long n) {
    if (n < 0) return false;
    if (a == 0 && b == 0) return n == 0;
    if (a == 0) return n % b == 0;
    if (b == 0) return n % a == 0;
    long long x, y;
    long long c = extended_euclid(a, b, x, y);
    if (n % c != 0) return false;
    __int128 x0 = (__int128)x * (n / c);
    __int128 y0 = (__int128)y * (n / c);
    __int128 dx = b / c, dy = a / c;
    // x = x0 + t * dx >= 0 => t >= ceil(-x0 / dx)
    // y = y0 - t * dy >= 0 => t <= floor(y0 / dy)
    auto ceil_div = [](__int128 p, __int128 q) -> __int128 {
        return p >= 0 ? (p + q - 1) / q : p / q;
    };
    auto floor_div = [](__int128 p, __int128 q) -> __int128 {
        return p >= 0 ? p / q : (p - q + 1) / q;
    };
    __int128 t1 = ceil_div(-x0, dx);
    __int128 t2 = floor_div(y0, dy);
    return t2 >= t1;
}
```
##### euler_totient_function 欧拉函数
```cpp
// 欧拉函数 (EULER TOTIENT FUNCTION)

// 场景 1：生成 [1, n] 范围内所有数字的欧拉函数列表
// 时间复杂度 (Complexity): O(n loglog n) - 类似埃氏筛的思路，空间复杂度: O(n)
const int ETF_MAX1 = 100005;

int phi_arr[ETF_MAX1];

void generate_etf_sieve() {
    phi_arr[1] = 1;
    for(int i = 2; i < ETF_MAX1; i++) {
        if(!phi_arr[i]) {
            phi_arr[i] = i-1; // i 是质数
            for(int j = (i<<1); j < ETF_MAX1; j += i) {
                if(!phi_arr[j]) phi_arr[j] = j;
                // 利用公式 phi(n) = n * Product(1 - 1/p)
                phi_arr[j] = phi_arr[j]/i*(i-1);
            }
        }
    }
}

// 场景 2：线性筛优化版 (Improved Complexity : 时间 O(n)，空间 O(n))
// 源码参考：http://codeforces.com/blog/entry/10119
const int ETF_MAX2 = 1000001;

vector<int> etf_lp, etf_primes, etf_phi;

void generate_etf_linear() {
    etf_lp.assign(ETF_MAX2, 0);
    etf_phi.assign(ETF_MAX2, 0);
    etf_primes.clear();
    etf_lp[1] = etf_phi[1] = 1;
    for (int i = 2; i < ETF_MAX2; ++i) {
        if (!etf_lp[i]) {
            etf_lp[i] = i;
            etf_phi[i] = i-1; // 质数的 phi 值为 i-1
            etf_primes.emplace_back(i);
        }
        for (int j = 0; j < (int)etf_primes.size(); ++j) {
            int x = i * etf_primes[j];
            if (x >= ETF_MAX2) break;
            etf_lp[x] = etf_primes[j];
            if (i % etf_primes[j] == 0) {
                // primes[j] 是 i 的因子，根据性质 phi(i * p) = phi(i) * p
                etf_phi[x] = etf_phi[i] * etf_primes[j];
                break;
            }
            else {
                // i 与 primes[j] 互质，根据积性函数性质 phi(i * p) = phi(i) * (p-1)
                etf_phi[x] = etf_phi[i] * (etf_primes[j]-1);
            }
        }
    }
}

// 求单个数的 ETF 值 (Find Value of ETF for given number)
/*
性质说明：
phi (ab) = phi(a)*phi(b) (当 gcd(a,b)=1 时)
对于质数，phi(p) = p-1
对于质数幂，phi(p^k) = p^k * (1 - 1/p)

对于通项公式 N = p1^k1 * p2^k2 * .... pn^kn
phi(N) = N * (1-1/p1) * (1-1/p2) * .... (1-1/pn)
*/

// 方法 1：时间复杂度 O(sqrt(n))，空间复杂度 O(1)，无需提前准备质数表
int phi_single(int n) {
    if (n <= 1) return n;
    int a = n, k = sqrt(n);
    if (n % 2 == 0) {
        a -= a/2;
        while (n%2==0) n >>= 1;
    }
    for (int j = 3; j <= k; j += 2) {
        if (n % j == 0) {
            a -= a/j;
            while (n % j == 0) n /= j;
        }
    }
    if (n > 1) a -= a/n; // 剩余部分是一个质数因子
    return a;
}

// 方法 2：利用提前筛好的质数表，预处理时间 O(MAX)，查询时间 O(log(n))，空间复杂度 O(MAX)
/*
适用于需要对大量不同的 n 频繁查询 ETF 的场景。
因为 n 的质因子个数大约是 log(n) 级别，所以单次查询非常快。
*/
void etf_factor_sieve() {
    etf_lp.assign(ETF_MAX2, 0);
    etf_primes.clear();
    etf_lp[1] = 1;
    for (int i = 2; i < ETF_MAX2; ++i) {
        if (etf_lp[i] == 0) {
            etf_lp[i] = i;
            etf_primes.emplace_back(i);
        }
        for (int j = 0; j < (int)etf_primes.size() && etf_primes[j] <= etf_lp[i]; ++j) {
            int x = i * etf_primes[j];
            if (x >= ETF_MAX2) break;
            etf_lp[x] = etf_primes[j];
        }
    }
}

int phi_spf(int n) {
    if (n <= 1) return n;
    int etf = n, val;
    while (n != 1) {
        val = etf_lp[n]; // 拿到最小质因子
        etf -= etf/val;
        while (n % val==0) n /= val; // 除掉所有该质因子
    }
    return etf;
}
```
##### miller_rabin 素数测试（大素数判定的唯一真神）
```cpp
// 素数检测 (PRIME CHECKERS)

// 基础版：暴力试除法，时间复杂度 O(sqrt(n))，空间复杂度 O(1)
int check(long long n) {
    if (n <= 1) return 0;
    if (n == 2) return 1;
    if (n % 2 == 0) return 0;
    for(long long i = 3; i <= n / i; i += 2) {
        if (n % i == 0) return 0;
    }
    return 1;
}

// 米勒-拉宾素性检验 (MILLER RABIN TEST)
/* 参考自 Wikipedia 的特殊情况（使用固定底数即可确定的范围）：
- 如果 n < 2,047，只需测试 a = 2;
- 如果 n < 1,373,653，测试 a = 2, 3;
- 如果 n < 9,080,191，测试 a = 31, 73;
- 如果 n < 25,326,001，测试 a = 2, 3, 5;
- 如果 n < 4,759,123,141，测试 a = 2, 7, 61; (足以覆盖 int 范围)
- 如果 n < 1,122,004,669,633，测试 a = 2, 13, 23, 1662803;
- 如果 n < 2,152,302,898,747，测试 a = 2, 3, 5, 7, 11;
- 如果 n < 3,474,749,660,383，测试 a = 2, 3, 5, 7, 11, 13;
- 如果 n < 341,550,071,728,321，测试 a = 2, 3, 5, 7, 11, 13, 17.
*/

// 快速乘：防止 a*b 在模 MOD 时溢出，a,b,m <= 10^18，时间复杂度 O(1)，空间复杂度 O(1)
long long mulmod(long long a, long long b, long long MOD) {
    return (long long)((__int128)(a % MOD) * (b % MOD) % MOD);
}

// 快速幂：计算 (b^n) % mod，时间复杂度 O(log n)，空间复杂度 O(1)
long long power(long long b, long long n, long long mod) {
    long long x = 1 % mod, p = b % mod;
    while(n) {
        if(n & 1) x = mulmod(x, p, mod);
        p = mulmod(p, p, mod);
        n >>= 1;
    }
    return x;
}

// Miller-Rabin 核心实现（64 位整数确定性 7 底数），时间复杂度 O(k log p)，空间复杂度 O(1)
bool rabin_miller(long long p) {
    if (p < 2) return false;
    if (p != 2 && p % 2 == 0) return false;
    if (p < 8) return true; // 小素数直接通过
    
    long long s = p - 1;
    while (s % 2 == 0) s >>= 1; // 将 p-1 表示为 s * 2^k
    
    // 64 位整数范围内的确定性底数集合
    static const long long bases[] = {2, 325, 9375, 28178, 450775, 9780504, 1795265022};
    for (long long a : bases) {
        if (a % p == 0) continue;
        long long temp = s;
        long long m = power(a, temp, p);
        
        // 二次探测
        while (temp != (p - 1) && m != 1 && m != (p - 1)) {
            m = mulmod(m, m, p);
            temp <<= 1;
        }
        
        // 如果不满足费马小定理或二次探测失败
        if (m != (p - 1) && temp % 2 == 0) return false;
    }
    return true;
}
```
##### mobius 莫比乌斯反演/莫比乌斯函数
```cpp
// 莫比乌斯函数 (Mobius function)
/*
    性质定义：
    mu[1] = 1
    mu[i] = 0, 如果 i 包含平方因子 (non-squarefree)
    mu[i] = (-1)^x, 其中 i = p1 * p2 * .. px (pi 为互异质数)
*/

// 线性筛算法 (Factor sieve algorithm)
// 源码参考：http://e-maxx.ru/algo/prime_sieve_linear
// 在 lp 向量中存储 n 的最小质因子 (Smallest Prime Factor)
// 时间复杂度 (Complexity) : O(n)，空间复杂度 : O(n)
const int MAX = 1000001;

vector<int> lp, primes, mobius;

void factor_sieve() {
    lp.resize(MAX);
    lp[1] = 1;
    for (int i = 2; i < MAX; ++i) {
        if (lp[i] == 0) {
            lp[i] = i;
            primes.emplace_back(i);
        }
        for (int j = 0; j < primes.size() && primes[j] <= lp[i]; ++j) {
            int x = i * primes[j];
            if (x >= MAX) break;
            lp[x] = primes[j];
        }
    }
}

// 莫比乌斯函数筛法
// 时间复杂度 (Complexity) : O(n)，空间复杂度 : O(n)
void mobius_sieve() {
    mobius.resize(MAX);
    mobius[1] = 1;
    for(int i = 2; i < MAX; ++i) {
        int w = lp[i]; // 拿到 i 的最小质因子
        if (lp[i/w] == w) {
            // 如果 i 能被 w^2 整除，则含有平方因子，mu 值为 0
            mobius[i] = 0;
        }
        else {
            // 否则 mu(i) = -mu(i/p)
            mobius[i] = -mobius[i/w];
        }
    }
}

// 无平方因子数筛法 (Sieve for square-free numbers)
// 时间复杂度 (Complexity): O(n), 实际上 T(n) <= (PI^2/6) * n，空间复杂度 : O(n)

bool sqfree[MAX];

void square_free() {
    memset(sqfree, true, sizeof sqfree);
    sqfree[0] = false;
    for(int i = 2; i < MAX; ++i) { // 从 2 开始，因为 1 的平方不改变性质
        if ((long long)i*i > MAX) {
            break;
        }
        int step = i*i;
        for(int j = step; j < MAX; j += step) {
            // 注意：此处原代码为 sqfree[i] = false，
            // 实际逻辑应为标记倍数：sqfree[j] = false
            sqfree[j] = false; 
        }
    }
}
```
##### pollard_brent 整数分解
```cpp
// Pollard-Rho Brent 大数分解算法 (C++ 带剪枝实现)
// 源码参考：https://www.hackerearth.com/october-clash-16/algorithm/phi-phi-phi/submission/5703764/
// 调用逻辑：先调用 pr_init() 初始化线性筛
// 时间复杂度：预处理 O(MAX)，单次分解 n <= MAX 时 O(log n)，n > MAX 时约 O(n^(1/4) log n)
// 空间复杂度：O(MAX)

const int PR_MAX = 1000001;
vector<int> pr_lp, pr_primes;
mt19937_64 pr_rng(chrono::steady_clock::now().time_since_epoch().count());

// 初始化：预处理线性筛，用于快速处理小范围因数
void pr_init() {
    pr_lp.assign(PR_MAX, 0);
    pr_primes.clear();
    pr_lp[1] = 1;
    for (int i = 2; i < PR_MAX; ++i) {
        if (pr_lp[i] == 0) {
            pr_lp[i] = i;
            pr_primes.push_back(i);
        }
        for (int j = 0; j < (int)pr_primes.size() && pr_primes[j] <= pr_lp[i]; ++j) {
            int x = i * pr_primes[j];
            if (x >= PR_MAX) break;
            pr_lp[x] = pr_primes[j];
        }
    }
}

// 快速乘：防止 a*b % m 溢出
long long pr_mulmod(long long a, long long b, long long m) {
    return (long long)((__int128)(a % m) * (b % m) % m);
}

// 快速幂：计算 (a^n) % m
long long pr_power(long long a, long long n, long long m) {
    long long x = 1 % m, y = a % m;
    while(n) {
        if (n & 1) x = pr_mulmod(x, y, m);
        y = pr_mulmod(y, y, m);
        n >>= 1;
    }
    return x;
}

// Miller-Rabin 证人函数，用于检测合数
bool pr_witness(long long a, long long n) {
    long long x, y, u = n - 1, t = 0;
    while(u % 2 == 0) {
        u >>= 1;
        t += 1;
    }
    x = pr_power(a, u, n);
    while(t--) {
        y = x;
        x = pr_mulmod(x, x, n);
        if(x == 1 && y != 1 && y != n - 1) return true;
    }
    return x != 1;
}

// Miller-Rabin 判定（64 位整数确定性 7 底数）
bool pr_miller_rabin(long long n) {
    if (n < 2) return false;
    if (n < PR_MAX && !pr_lp.empty()) return pr_lp[n] == n;
    if (n == 2) return true;
    if (n % 2 == 0) return false;
    static const long long bases[] = {2, 325, 9375, 28178, 450775, 9780504, 1795265022};
    for (long long a : bases) {
        if (a % n == 0) continue;
        if (pr_witness(a, n)) return false;
    }
    return true;
}

long long pr_absl(long long x) {
    return (x < 0 ? -x : x);
}

long long pr_c = 1;

// 随机映射函数：f(x) = (x^2 + c) % n
long long pr_func(long long x, long long n) {
    long long res = pr_mulmod(x, x, n) + pr_c;
    return (res >= n ? res % n : res);
}

// Pollard-Rho 核心逻辑：寻找因数 d
long long pr_go(long long n) {
    long long x = (long long)(pr_rng() % n), y = x, d = 1;
    while(d == 1) {
        x = pr_func(x, n);
        y = pr_func(pr_func(y, n), n);
        d = __gcd(pr_absl(y - x), n);
    }
    return d; // 如果 d == n 说明本次寻找失败，需要更换参数重试
}

/**
 * 递归进行 Pollard-Rho 分解
 * n: 待分解数, m: 因数数量指针, s: 存储因数的数组
 */
void pollard_rho(long long n, int& m, long long s[]) {
    long long x;
    if (n <= 1) return;
    // 边界情况：n 在线性筛范围内，直接查表分解
    if (n < PR_MAX && !pr_lp.empty()) {
        while (n != 1) {
            int p = pr_lp[n];
            while(n % p == 0) {
                n /= p;
                s[m++] = p;
            }
        }
        return;
    }
    // 如果 n 已经是质数，直接记录
    if (pr_miller_rabin(n)) {
        s[m++] = n;
        return;
    }
    // 否则寻找因数 x 并递归
    while (!pr_miller_rabin(n)) {
        for (pr_c = 1, x = n; x == n; pr_c = 1 + (long long)(pr_rng() % (n - 1))) {
            x = pr_go(n);
        }
        if (x <= 1) break;
        n /= x;
        pollard_rho(x, m, s);
    }
    if (n > 1) s[m++] = n;
}

/**
 * 外部接口：返回 n 的质因数分解结果（因数 + 指数）
 * 返回示例：{{2, 3}, {3, 1}} 表示 2^3 * 3^1 = 24
 */
vector<pair<long long,int>> factorise(long long n) {
    if (n <= 1) return {};
    vector<long long> temp;
    // 先处理掉因子 2
    while(n % 2 == 0) {
        temp.push_back(2);
        n >>= 1;
    }
    int m = 0;
    long long s[70]; // 存储分解出来的因子
    pollard_rho(n, m, s);
    for(int i = 0; i < m; ++i) {
        temp.push_back(s[i]);
    }
    sort(temp.begin(), temp.end());
    
    // 统计因子出现的次数（指数）
    vector<pair<long long,int>> ans;
    for(int i = 0; i < (int)temp.size(); ++i) {
        int j = i, e = 0;
        while(j < (int)temp.size() && temp[j] == temp[i]) {
            e += 1;
            j += 1;
        }
        ans.push_back({temp[i], e});
        i = j - 1;
    }
    return ans;
}
```
##### prime_sieve 素数筛法
```cpp
// 素数列表生成 (Generating List of Primes)

/* 素数定理 (Prime number Theorem)：不超过 n 的素数个数大约为 n/ln(n)
不同范围内的素数个数参考：
1   10              4
2   100             25
3   1,000           168
4   10,000          1,229
5   100,000         9,592
6   1,000,000       78,498
7   10,000,000      664,579
8   100,000,000     5,761,455
*/

// 线性筛算法 (Factor sieve algorithm)
// 源码参考：http://e-maxx.ru/algo/prime_sieve_linear
// 在 lp 向量中存储 n 的最小质因子 (Smallest Prime Factor)
// 时间复杂度 (Complexity) : O(n)，空间复杂度 : O(n)
const int SIEVE_MAX1 = 1000001;

vector<int> sieve_lp, sieve_primes1;

void factor_sieve() {
    sieve_lp.assign(SIEVE_MAX1, 0);
    sieve_primes1.clear();
    sieve_lp[1] = 1;
    for (int i = 2; i < SIEVE_MAX1; ++i) {
        if (sieve_lp[i] == 0) {
            sieve_lp[i] = i;
            sieve_primes1.emplace_back(i);
        }
        for (int j = 0; j < (int)sieve_primes1.size() && sieve_primes1[j] <= sieve_lp[i]; ++j) {
            int x = i * sieve_primes1[j];
            if (x >= SIEVE_MAX1) break;
            sieve_lp[x] = sieve_primes1[j];
        }
    }
}

// 超快、内存高效的分块位筛 (Super fast, memory efficient Segmented Bit Sieve)
// 时间复杂度: O(n log log n)，空间复杂度: O(n / 16 bytes + n / ln n)
const int SIEVE_MAX2 = 100000001;      // 生成 10^8 以内的素数表

// 处理 10^8 规模的数据大约仅需 0.5 秒
unsigned int flag[(SIEVE_MAX2 >> 6) + 1];
vector<int> sieve_primes2;

// 位运算宏：SET 检查该位是否已被标记，MARK 标记该位（只处理奇数以节省空间）
#define SET(x) (flag[(x)>>6]&(1u<<(((x)>>1)&31)))
#define MARK(x) (flag[(x)>>6]|=(1u<<(((x)>>1)&31)))

void sieve() {
    int i, j, x;
    int LIM = (int)ceil(sqrt(SIEVE_MAX2));
    sieve_primes2.emplace_back(2); // 特判唯一的偶素数 2
    for(i = 3; i < LIM; i += 2) {
        if(!SET(i)) {
            sieve_primes2.emplace_back(i);
            // 步长为 i<<1 (即 2i)，因为只标记奇数倍
            for(j = i * i, x = i << 1; j < SIEVE_MAX2; j += x) MARK(j);
        }
    }
    // 处理剩余部分的素数
    for(; i < SIEVE_MAX2; i += 2) {
        if(!SET(i)) sieve_primes2.emplace_back(i);
    }
}

// 使用 C++ bitset 进行极致空间优化
// 源码参考：https://github.com/kartikkukreja/blog-codes/blob/master/src/spoj_CPRIME.cpp
// 时间复杂度: O(n log log n)，空间复杂度: O(n / 16 bytes + n / ln n)
const int SIEVE_MAX3 = 1e8 + 8;

bitset<SIEVE_MAX3 / 2 + 1> num; // 只存储奇数状态，空间进一步压缩
vector<int> sieve_primes3;

void EratostheneSieve() {
    int x = SIEVE_MAX3 / 2, y = ((int)sqrt(SIEVE_MAX3) - 1) / 2, i, j, z;
    for (i = 1; i <= y; ++i) {
        if (num[i] == 0) {
            // 通过索引变换直接在 bitset 上操作
            for (j = (i * (i + 1)) << 1, z = (i << 1); j <= x; j += z + 1) {
                num[j] = 1;
            }
        }
    }
    sieve_primes3.emplace_back(2);
    for (i = 3; i < SIEVE_MAX3; i += 2) {
        if (!num[i >> 1]) sieve_primes3.emplace_back(i);
    }
}
```
##### primitive_root 原根
```cpp
// 针对一般正整数 n 的原根实现 (Primitive root implementations for general n)

// 基础模乘法，时间复杂度 O(1)，空间复杂度 O(1)
int mul(int a, int b, int c) {
    long long res = (long long)a * b;
    return (res >= c ? res % c : res);
}

// 快速幂：计算 (a^b) % c，时间复杂度 O(log b)，空间复杂度 O(1)
int power(int a, int b, int c) {
    int x = 1 % c, y = a % c;
    while(b) {
        if (b & 1) x = mul(x, y, c);
        y = mul(y, y, c);
        b >>= 1;
    }
    return x;
}

// 欧拉函数单点求值：计算 phi(n)
// 时间复杂度：O(sqrt(n))，空间复杂度：O(1)
int phi(int n) {
    int up = sqrt(n), ph = n;
    for(int i = 2; i <= up; ++i) {
        if (n % i == 0) {
            ph /= i;
            ph *= (i - 1);
            while(n % i == 0) n /= i;
        }
        if (n == 1) break;
    }
    if (n > 1) {
        ph /= n;
        ph *= (n-1);
    }
    return ph;
}

/**
 * 寻找模 p 的最小原根
 * 原理：g 是模 p 的原根，当且仅当对于 phi(p) 的所有质因子 q，
 * 都有 g^(phi(p)/q) ≢ 1 (mod p)
 * 时间复杂度：O(sqrt(p) + g * log^2 p)（g 为最小原根）
 * 空间复杂度：O(log p)
 */
int primitive_root(int p) {
    if (p == 2) return 1;
    vector<int> factors;
    int n = phi(p), tmp = n;
    
    // 1. 分解 phi(p) 的所有质因子
    for(int i = 2; (long long)i * i <= tmp; ++i) {
        if (tmp % i == 0) {
            factors.push_back(i);
            while(tmp % i == 0) tmp /= i;
        }
    }
    if (tmp > 1) factors.push_back(tmp);
    
    // 2. 从 2 开始暴力搜索原根
    for(int i = 2; i < p; ++i) {
        // 原根必须与 p 互质
        if (__gcd(i, p) != 1) continue;
        
        bool done = true;
        for(auto it : factors) {
            // 校验性质：g^(phi(p)/it) 是否全都不等于 1
            if (power(i, n / it, p) == 1) {
                done = false;
                break;
            }
        }
        // 如果通过了所有因子校验，则 i 为原根
        if (done) return i;
    }
    return -1; // 未找到原根
}
```
### Matrices 矩阵
#### Gaussian Elimination 高斯消元
##### gauss_xor_max 线性基(异或高斯消元)
```cpp
// 针对 XOR 问题的线性基实现 (Gaussian elemination problems on XOR)
// 时间复杂度: 插入/查询均 O(LN)
// 空间复杂度: O(LN)

const int GX_LN = 62;          // 等于 ceil(log2(n))，其中 n 是待插入的最大数值

long long gx_basis[GX_LN];     // 存储消元后的线性基

// 初始化与清空
void gx_clear() {
    fill(gx_basis, gx_basis + GX_LN, 0);
}

// 插入元素（在线高斯消元构建线性基）
void gx_insert(long long num) {
    for(int i = GX_LN - 1; i >= 0; --i) {
        if((num >> i) & 1LL) {
            if(gx_basis[i]) {
                num ^= gx_basis[i]; // 利用已有的基向量消除当前位的 1
            }
            else {
                gx_basis[i] = num; // 找到第 i 位的基向量
                return;
            }
        }
    }
}

/**
 * 获取子集异或的最大值 (num 为初始偏移量)
 * num = 0 -> 返回最大子集异或和
 */
long long gx_getmax(long long num = 0) {
    long long res = num;
    for(int i = GX_LN - 1; i >= 0; --i) {
        // 贪心策略：如果异或基向量能让结果变大，就异或它
        if((res ^ gx_basis[i]) > res) {
            res ^= gx_basis[i];
        }
    }
    return res;
}

/**
 * 获取子集异或的最小值 (num 为初始偏移量)
 * num = 0 -> 返回最小非零子集异或和
 */
long long gx_getmin(long long num = 0) {
    if (num == 0) {
        for(int i = 0; i < GX_LN; ++i) {
            if (gx_basis[i]) return gx_basis[i];
        }
        return 0;
    }
    long long res = num;
    for(int i = GX_LN - 1; i >= 0; --i) {
        // 贪心策略：如果异或基向量能让结果变小，就异或它
        if ((res ^ gx_basis[i]) < res) {
            res ^= gx_basis[i];
        }
    }
    return res;
}

/**
 * 判断是否存在子集满足异或和等于 num
 * 原理：如果 num 能被线性基中的向量表示，则最终会变为 0
 */
bool gx_subset(long long num) {
    if (num == 0) return true;
    return (gx_getmin(num) == 0);
}
```
#### Matrix Operations 矩阵运算基础
##### matrix 矩阵类/矩阵模板
```cpp
// 矩阵类及矩阵快速幂实现
// 时间复杂度: 乘法 O(N^3)，快速幂 O(N^3 log x)
// 空间复杂度: O(SZ^2)
#include <bits/stdc++.h>
using namespace std;

const int SZ  = 102;             // 矩阵的最大阶数

int N;                          // 实际输入的矩阵大小

template <typename T> struct Matrix {
    T data[SZ][SZ];
    
    // 默认构造函数：初始化为单位矩阵
    Matrix () {
        init_identity();
    }
    
    // 根据二维数组初始化矩阵
    Matrix (T base[SZ][SZ]) {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                data[i][j] = base[i][j];
            }
        }
    }
    
    // 矩阵赋值运算符重载，复杂度 : O(n^2)
    Matrix& operator =(const Matrix &other) {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                this->data[i][j] = other.data[i][j];
            }
        }
        return *this;
    }
    
    // 矩阵加法重载，复杂度 : O(n^2)
    Matrix<T> operator +(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                res[i][j] = data[i][j] + other[i][j];
            }
        }
        return res;
    }
    
    // 矩阵减法重载，复杂度 : O(n^2)
    Matrix<T> operator -(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                res[i][j] = data[i][j] - other[i][j];
            }
        }
        return res;
    }
    
    // 矩阵乘法重载，核心逻辑，复杂度 : O(n^3)
    Matrix<T> operator *(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                res[i][j] = 0;
                for(int k = 0; k < N; ++k) {
                    res[i][j] = res[i][j] + data[i][k] * other[k][j];
                }
            }
        }
        return res;
    }
    
    // 下标运算符重载（常量版本和普通版本）
    const T* operator[](int i) const {
        return data[i];
    }
    T* operator[](int i) {
        return data[i];
    }
    
    // 初始化为零矩阵
    void init_zero() {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                data[i][j] = 0;
            }
        }
    }
    
    // 初始化为单位矩阵 (Identity Matrix)
    void init_identity() {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                data[i][j] = (i == j);
            }
        }
    }
    
    // 打印矩阵内容
    void print() {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                cout << data[i][j] << " ";
            }
            cout <<"\n";
        }
    }
};

Matrix<long long> base;

// 矩阵快速幂：计算矩阵 a 的 x 次幂，复杂度 : O(N^3 log(x))
Matrix<long long> power(Matrix<long long> a, long long x) {
    Matrix<long long> res;
    while(x) {
        if (x & 1) {
            res = res * a;
        }
        a = a * a;
        x >>= 1;
    }
    return res;
}

// 使用示例
int main() {
    // 示例：计算第 n 个斐波那契数（矩阵形式）
    N = 2;
    int fib_arr[SZ][SZ] = {{1, 1}, {1, 0}};
    
    // 注意：此处需要显式转换或者匹配 Matrix 的构造方式
    for(int i=0; i<N; ++i)
        for(int j=0; j<N; ++j)
            base[i][j] = fib_arr[i][j];
            
    Matrix<long long> ans = power(base, 3); // 计算 base^3
    ans.print();

    return 0;
}
```
##### matrix_modular 矩阵快速幂(模运算)
```cpp
// 矩阵快速幂实现（模运算版本）
// 时间复杂度: 乘法 O(N^3)，快速幂 O(N^3 log n)
// 空间复杂度: O(SZ^2)
#include <bits/stdc++.h>
using namespace std;

const int SZ  = 102;             // 矩阵最大阶数
const int MOD = 1e9 + 7;         // 默认模数

int N;                          // 矩阵实际阶数

template <typename T> struct Matrix {
    T data[SZ][SZ];
    long long UP;               // 用于加速取模的上限因子

    Matrix () {
        init_identity();
        UP = (long long)MOD * MOD;
    }

    Matrix (T base[SZ][SZ]) {
        UP = (long long)MOD * MOD;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                data[i][j] = base[i][j];
            }
        }
    }

    // 矩阵赋值，复杂度: O(n^2)
    Matrix& operator =(const Matrix &other) {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                this->data[i][j] = other.data[i][j];
            }
        }
        return *this;
    }

    // 矩阵加法（带模），复杂度: O(n^2)
    Matrix<T> operator +(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                res[i][j] = data[i][j] + other[i][j];
                if (res[i][j] >= MOD) res[i][j] -= MOD;
            }
        }
        return res;
    }

    // 矩阵减法（带模），复杂度: O(n^2)
    Matrix<T> operator -(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                res[i][j] = data[i][j] - other[i][j];
                if (res[i][j] < 0) res[i][j] += MOD;
            }
        }
        return res;
    }

    /**
     * 核心优化乘法，复杂度: O(n^3)
     * 利用 long long 累加中间结果，减少取模操作
     */
    Matrix<T> operator *(const Matrix<T> &other) const {
        Matrix res;
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) {
                long long val = 0;
                for(int k = 0; k < N; ++k) {
                    val = val + 1ll*data[i][k]*other[k][j];
                    // 只有当累加超过 MOD^2 时才手动减去，减少 % 运算开销
                    if (val >= UP) val -= UP;
                }
                res[i][j] = (val >= MOD ? val % MOD : val);
            }
        }
        return res;
    }

    const T* operator[](int i) const { return data[i]; }
    T* operator[](int i) { return data[i]; }

    void init_zero() {
        for(int i = 0; i < N; ++i)
            for(int j = 0; j < N; ++j) data[i][j] = 0;
    }

    void init_identity() {
        for(int i = 0; i < N; ++i)
            for(int j = 0; j < N; ++j) data[i][j] = (i == j);
    }

    void print() {
        for(int i = 0; i < N; ++i) {
            for(int j = 0; j < N; ++j) cout << data[i][j] << " ";
            cout <<"\n";
        }
    }
};

Matrix<int> base;

// 矩阵快速幂计算 res = a^n，时间复杂度: O(N^3 log(n))
Matrix<int> power(Matrix<int> a, long long n) {
    Matrix<int> res;
    while(n) {
        if (n & 1) {
            res = res * a;
        }
        a = a * a;
        n >>= 1;
    }
    return res;
}
```
### Polynomials 多项式
#### NTT
```cpp
// 时间复杂度: O(n log n)
// 空间复杂度: O(n)（n 为 >= |a| + |b| - 1 的最小 2 的幂）
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;
const int G = 3; // 998244353 的原根为 3

// 快速幂
long long power(long long base, long long exp) {
    long long res = 1;
    base %= MOD;
    while (exp > 0) {
        if (exp % 2 == 1) res = (res * base) % MOD;
        base = (base * base) % MOD;
        exp /= 2;
    }
    return res;
}

// 模逆元
long long modInverse(long long n) {
    return power(n, MOD - 2);
}

// NTT 核心函数 (invert 为 true 时执行 INTT 逆变换)
void ntt(vector<long long>& a, bool invert) {
    int n = a.size();
    
    // 位翻转置换 (Bit-reversal permutation)
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }

    // 蝶形变换
    for (int len = 2; len <= n; len <<= 1) {
        long long wlen = power(G, (MOD - 1) / len);
        if (invert) wlen = modInverse(wlen);
        for (int i = 0; i < n; i += len) {
            long long w = 1;
            for (int j = 0; j < len / 2; j++) {
                long long u = a[i + j];
                long long v = (a[i + j + len / 2] * w) % MOD;
                a[i + j] = (u + v >= MOD ? u + v - MOD : u + v);
                a[i + j + len / 2] = (u - v < 0 ? u - v + MOD : u - v);
                w = (w * wlen) % MOD;
            }
        }
    }

    if (invert) {
        long long n_inv = modInverse(n);
        for (long long& x : a) x = (x * n_inv) % MOD;
    }
}

// 两个多项式乘法入口
vector<long long> multiply(vector<long long> const& a, vector<long long> const& b) {
    if (a.empty() || b.empty()) return {};
    vector<long long> fa(a.begin(), a.end()), fb(b.begin(), b.end());
    for (long long &x : fa) x = (x % MOD + MOD) % MOD;
    for (long long &x : fb) x = (x % MOD + MOD) % MOD;
    int sz = (int)a.size() + (int)b.size() - 1, n = 1;
    while (n < sz) n <<= 1;
    fa.resize(n); fb.resize(n);

    ntt(fa, false);
    ntt(fb, false);
    for (int i = 0; i < n; i++) fa[i] = (fa[i] * fb[i]) % MOD;
    ntt(fa, true);

    fa.resize(sz);
    return fa;
}
```
#### FFT
```cpp
// 时间复杂度: O(n log n)
// 空间复杂度: O(n)（n 为 >= |a| + |b| - 1 的最小 2 的幂）
#include <bits/stdc++.h>
using namespace std;

using cd = complex<double>;
const double PI = acos(-1);

// FFT 核心函数 (invert 为 true 时执行 IFFT 逆变换)
void fft(vector<cd>& a, bool invert) {
    int n = a.size();

    // 位翻转置换
    for (int i = 1, j = 0; i < n; i++) {
        int bit = n >> 1;
        for (; j & bit; bit >>= 1) j ^= bit;
        j ^= bit;
        if (i < j) swap(a[i], a[j]);
    }

    // 蝶形变换
    for (int len = 2; len <= n; len <<= 1) {
        double ang = 2 * PI / len * (invert ? -1 : 1);
        cd wlen(cos(ang), sin(ang));
        for (int i = 0; i < n; i += len) {
            cd w(1);
            for (int j = 0; j < len / 2; j++) {
                cd u = a[i + j];
                cd v = a[i + j + len / 2] * w;
                a[i + j] = u + v;
                a[i + j + len / 2] = u - v;
                w *= wlen;
            }
        }
    }

    if (invert) {
        for (cd& x : a) x /= n;
    }
}

// 两个多项式乘法入口
vector<long long> multiply(vector<long long> const& a, vector<long long> const& b) {
    if (a.empty() || b.empty()) return {};
    vector<cd> fa(a.begin(), a.end()), fb(b.begin(), b.end());
    int sz = (int)a.size() + (int)b.size() - 1, n = 1;
    while (n < sz) n <<= 1;
    fa.resize(n); fb.resize(n);

    fft(fa, false);
    fft(fb, false);
    for (int i = 0; i < n; i++) fa[i] *= fb[i];
    fft(fa, true);

    vector<long long> result(sz);
    for (int i = 0; i < sz; i++) {
        result[i] = llround(fa[i].real()); // 取实部并四舍五入
    }
    return result;
}
```
#### FTT 快速傅里叶变换(通常指FFT)
```cpp
// FFT 实现 (基于 Stanford ACM 模板优化)
// 原理：将多项式从系数表示法转为点值表示法，O(n log n) 完成乘法后再转回
// 时间复杂度: O(n log n)
// 空间复杂度: O(n)

const long double FFT_PI = acosl(-1.0L);

/**
 * 自定义复数结构
 * 相比 C++ 标准库 STL complex 更快，仅包含 FFT 必需的函数
 */
struct FFTComplex {
    double x, y; // x 为实部, y 为虚部
    FFTComplex(double a = 0.0, double b = 0.0) : x(a), y(b) {}
    FFTComplex conj() const { return FFTComplex(x, -y); }
    FFTComplex operator + (const FFTComplex& b) const { return FFTComplex(x + b.x, y + b.y); }
    FFTComplex operator - (const FFTComplex& b) const { return FFTComplex(x - b.x, y - b.y); }
    FFTComplex operator * (double num) const { return FFTComplex(x * num, y * num); }
    FFTComplex operator / (double num) const { return FFTComplex(x / num, y / num); }
    FFTComplex operator * (const FFTComplex& b) const {
        return FFTComplex(x * b.x - y * b.y, y * b.x + x * b.y);
    }
};

vector<int> fft_rev;
vector<FFTComplex> omega_powers; // 预处理单位根幂
int fft_last = -1;

// 位逆序置换 (Bit-reversal permutation) 预处理
void reverse_bits(int n) {
    if (n != fft_last) {
        fft_rev.assign(n, 0);
        for (int i = 1, j = 0; i < n; ++i) {
            int bit = n >> 1;
            for (; j >= bit; bit >>= 1) j -= bit;
            j += bit;
            fft_rev[i] = j;
        }
        fft_last = n;
    }
}

// 离散傅里叶变换核心 (DFT/IDFT)
void dft(vector<FFTComplex> &A, bool inverse = false) {
    int n = (int)A.size();
    reverse_bits(n);
    for(int i = 0; i < n; ++i)
        if (fft_rev[i] > i) swap(A[i], A[fft_rev[i]]);
    
    omega_powers.resize(n);
    // 蝴蝶操作迭代实现
    for (int m = 2; m <= n; m <<= 1) {
        int half = m >> 1;
        // 计算单位根
        long double ang = 2.0L * FFT_PI / m * (inverse ? -1.0L : 1.0L);
        FFTComplex wm((double)cosl(ang), (double)sinl(ang));
        
        omega_powers[0] = FFTComplex(1.0, 0.0);
        for(int k = 1; k < half; ++k) {
            omega_powers[k] = omega_powers[k - 1] * wm;
        }
        
        for (int k = 0; k < n; k += m) {
            for (int j = 0; j < half; j++) {
                FFTComplex t = omega_powers[j] * A[k + j + half];
                FFTComplex u = A[k + j];
                A[k + j] = u + t;
                A[k + j + half] = u - t;
            }
        }
    }
    if (inverse) {
        for (int i = 0; i < n; i++) A[i] = A[i] / n;
    }
}

// 多项式乘法入口：c[k] = sum_{i=0}^k a[i] b[k-i]
vector<long long> fft_multiply(const vector<long long> &a, const vector<long long> &b) {
    if (a.empty() || b.empty()) return {};
    int sa = a.size(), sb = b.size(), sc = sa + sb - 1, n = 1;
    while (n < sc) n <<= 1;
    
    vector<FFTComplex> aa(n), bb(n), cc(n);
    for (int i = 0; i < sa; ++i) aa[i] = FFTComplex(a[i], 0);
    for (int i = 0; i < sb; ++i) bb[i] = FFTComplex(b[i], 0);
    
    dft(aa, false); dft(bb, false);
    for (int i = 0; i < n; ++i) cc[i] = aa[i] * bb[i];
    dft(cc, true);
    
    vector<long long> ans(sc);
    for (int i = 0; i < sc; ++i) ans[i] = llround(cc[i].x); // 四舍五入处理精度
    return ans;
}

// 优化：计算多项式平方，减少一次 DFT 调用
vector<long long> fft_square(const vector<long long> &a) {
    if (a.empty()) return {};
    int sa = a.size(), sc = sa + sa - 1, n = 1;
    while (n < sc) n <<= 1;
    
    vector<FFTComplex> aa(n), cc(n);
    for (int i = 0; i < sa; ++i) aa[i] = FFTComplex(a[i], 0);
    dft(aa, false);
    for (int i = 0; i < n; ++i) cc[i] = aa[i] * aa[i];
    dft(cc, true);
    
    vector<long long> ans(sc);
    for (int i = 0; i < sc; ++i) ans[i] = llround(cc[i].x);
    return ans;
}

int main() {
    // 1. 准备多项式系数，例如：
    // A(x) = 1 + 2x + 3x^2
    // B(x) = 4 + 5x + 6x^2
    vector<long long> a = {1, 2, 3};
    vector<long long> b = {4, 5, 6};

    // 2. 调用乘法接口，直接得到相乘后的系数数组
    vector<long long> c = fft_multiply(a, b);

    // 输出结果：c[i] 即为 x^i 的系数
    // 预期结果：4 + 13x + 28x^2 + 27x^3 + 18x^4
    for (int i = 0; i < (int)c.size(); i++) {
        cout << "c[" << i << "] = " << c[i] << endl;
    }

    // 3. 如果要算 A(x) 的平方，可以调用平方函数（减少一次 FFT 计算）
    vector<long long> a_squared = fft_square(a);

    return 0;
}
```
#### FFTMOD 任意模数多项式乘法(NTT或MTT)
```cpp
// 任意模数 FFT 实现 (MTT)
// 适用于非 NTT 模数 (如 10^9+7)，通过拆分系数降低浮点误差
// 使用 4 次 FFT 调用实现，效率极高
// 时间复杂度: O(n log n)
// 空间复杂度: O(LIM)

const int MTT_MAX = 1e5 + 5;        // 多项式最大长度
const int MTT_MOD = 1e9 + 7;
const double MTT_PI = acos(-1.0);
const int MTT_LIM = 1 << 18;        // 必须是 2 的幂次，>= 2 * MTT_MAX

// 自定义复数结构，优化掉标准库多余的函数
struct MTTComplex {
    double x, y;
    MTTComplex(double a = 0.0, double b = 0.0) : x(a), y(b) {}
    MTTComplex conj() const { return MTTComplex(x, -y); } // 共轭复数
    MTTComplex operator + (const MTTComplex& b) const { return MTTComplex(x + b.x, y + b.y); }
    MTTComplex operator - (const MTTComplex& b) const { return MTTComplex(x - b.x, y - b.y); }
    MTTComplex operator * (double num) const { return MTTComplex(x * num, y * num); }
    MTTComplex operator / (double num) const { return MTTComplex(x / num, y / num); }
    MTTComplex operator * (const MTTComplex& b) const {
        return MTTComplex(x * b.x - y * b.y, y * b.x + x * b.y);
    }
};

MTTComplex mtt_W[MTT_LIM], mtt_invW[MTT_LIM];
MTTComplex mtt_f[MTT_LIM], mtt_g[MTT_LIM], mtt_ff[MTT_LIM], mtt_gg[MTT_LIM];
bool mtt_ready = false;

// 预计算单位根，避免在 FFT 循环内重复调用 sin/cos
void mtt_preCompute() {
    if (mtt_ready) return;
    for(int i = 0; i < MTT_LIM / 2; ++i) {
        double ang = 2.0 * MTT_PI * i / MTT_LIM;
        double _cos = cos(ang), _sin = sin(ang);
        mtt_W[i] = MTTComplex(_cos, _sin);
        mtt_invW[i] = MTTComplex(_cos, -_sin);
    }
    mtt_ready = true;
}

// 蝴蝶变换与位逆序置换
void mtt_fft(MTTComplex *a, int n, bool invert = false) {
    for(int i = 1, j = 0; i < n; ++i) {
        int bit = n >> 1;
        for(; j >= bit; bit >>= 1) j -= bit;
        j += bit;
        if (i < j) swap(a[i], a[j]);
    }
    for(int len = 2; len <= n; len <<= 1) {
        for(int i = 0; i < n; i += len) {
            int ind = 0, add = MTT_LIM / len;
            for(int j = 0; j < len / 2; ++j) {
                MTTComplex u = a[i + j];
                MTTComplex v = a[i + j + len / 2] * (invert ? mtt_invW[ind] : mtt_W[ind]);
                a[i + j] = u + v;
                a[i + j + len / 2] = u - v;
                ind += add;
            }
        }
    }
    if (invert) for(int i = 0; i < n; ++i) a[i] = a[i] / n;
}

/**
 * 任意模数多项式乘法
 * A, B 为输入多项式系数，返回 A * B % MTT_MOD
 */
vector<int> mtt_multiply(const vector<int> &A, const vector<int> &B) {
    if (A.empty() || B.empty()) return {};
    mtt_preCompute();
    int n1 = A.size(), n2 = B.size();
    int final_size = n1 + n2 - 1, N = 1;
    while(N < final_size) N <<= 1;
    vector<int> C(final_size, 0);

    // 将系数拆分为 A = a1 * M + a0, B = b1 * M + b0
    int SQRTMOD = (int)sqrt(MTT_MOD) + 10; 
    for(int i = 0; i < N; ++i) mtt_f[i] = MTTComplex(), mtt_g[i] = MTTComplex();
    for(int i = 0; i < n1; ++i) {
        int v = (A[i] % MTT_MOD + MTT_MOD) % MTT_MOD;
        mtt_f[i] = MTTComplex(v % SQRTMOD, v / SQRTMOD);
    }
    for(int i = 0; i < n2; ++i) {
        int v = (B[i] % MTT_MOD + MTT_MOD) % MTT_MOD;
        mtt_g[i] = MTTComplex(v % SQRTMOD, v / SQRTMOD);
    }

    // 核心：利用共轭性质在 4 次 FFT 内完成
    mtt_fft(mtt_f, N), mtt_fft(mtt_g, N);
    MTTComplex X, Y, a1, a2, b1, b2;
    for(int i = 0; i < N; ++i) {
        X = mtt_f[i], Y = mtt_f[(N - i) % N].conj();
        a1 = (X + Y) * MTTComplex(0.5, 0);
        a2 = (X - Y) * MTTComplex(0, -0.5);
        X = mtt_g[i], Y = mtt_g[(N - i) % N].conj();
        b1 = (X + Y) * MTTComplex(0.5, 0);
        b2 = (X - Y) * MTTComplex(0, -0.5);
        mtt_ff[i] = a1 * b1 + a2 * b2 * MTTComplex(0, 1);
        mtt_gg[i] = a1 * b2 + a2 * b1;
    }
    mtt_fft(mtt_ff, N, 1), mtt_fft(mtt_gg, N, 1);

    // 合并拆分后的结果并取模
    for(int i = 0; i < final_size; ++i) {
        long long x = llround(mtt_ff[i].x) % MTT_MOD;
        long long y = llround(mtt_ff[i].y) % MTT_MOD;
        long long z = llround(mtt_gg[i].x) % MTT_MOD;
        C[i] = (int)(((x + (y * SQRTMOD + z) % MTT_MOD * SQRTMOD) % MTT_MOD + MTT_MOD) % MTT_MOD);
    }
    return C;
}
```
### Strings 字符串
#### Basics 基础
##### kmp KMP 字符串匹配
```cpp
// KMP 模式搜索算法 (Knuth-Morris-Pratt Algorithm)
// 总体时间复杂度 O(n+k)，空间复杂度 O(n+k)，n 为文本长度，k 为模式串长度

/**
 * 在字符串 t 中查找所有模式串 p 的出现位置
 * 返回所有匹配成功的起始下标（基于 0 索引）
 */
vector<int> kmp(string &t, string &p) {
    // 构造辅助字符串：模式串 + 特殊分隔符 + 文本
    // 分隔符 '$' 必须是不在 p 和 t 中出现的字符，保证前缀函数值不会超过 p 的长度
    string s = p + '$' + t;
    int n = s.length(), l = p.length();
    vector<int> prefix(n, 0); // 存储前缀函数（最长相等真前后缀长度）
    
    int k = 0;
    for(int i = 1; i < n; ++i) {
        // 如果当前位不匹配，利用 prefix 数组进行“失配跳转”
        while(k > 0 && s[i] != s[k]) {
            k = prefix[k-1];
        }
        // 匹配成功，k 指针向后移
        if (s[i] == s[k]) ++k;
        prefix[i] = k;
    }
    
    vector<int> pos;
    // 遍历分隔符之后的 prefix 结果
    for(int i = l; i < n; ++i) {
        // 如果前缀函数值等于模式串长度 l，说明匹配成功
        if (prefix[i] == l) {
            // 计算在原文本 t 中的起始位置
            // 索引关系：复合串索引 i 对应原串 t 中的位置为 i - (l + 1)
            // 而起始位置则是 i - (l + 1) - (l - 1) = i - 2*l
            pos.push_back(i - 2 * l); 
        }
    }
    return pos;
}
```
##### polynomial_hashing 字符串哈希
```cpp
#include <bits/stdc++.h>
using namespace std ;

/**
 * 字符串哈希模板
 * 利用自然溢出 (2^64) 模拟哈希过程，默认 0 索引
 * 时间复杂度: 预处理 O(n)，单次查询 O(1)
 * 空间复杂度: O(n)
 */
int hash_N;
unsigned long long hash_prime = 257; // 进制底数，建议选一个稍大的质数 (如 131, 13331, 233 等)
char hash_offset = 0;                // 偏移量，可根据需要设置为 'a' 或 '0'
vector<unsigned long long> fHash, rHash, pk;

/**
 * 初始化正向哈希、反向哈希和进制幂次
 * 建议维护两组不同 base 进行双哈希，以降低碰撞概率
 */
void hash_init(const string &s, unsigned long long pri = 257) {
    hash_prime = pri;
    hash_N = s.size();
    fHash.assign(hash_N, 0);
    rHash.assign(hash_N, 0);
    pk.assign(hash_N, 0);
    if (hash_N == 0) return;

    fHash[0] = (unsigned char)s[0] - hash_offset + 1;
    pk[0] = 1;
    rHash[hash_N - 1] = (unsigned char)s[hash_N - 1] - hash_offset + 1;

    // 复杂度 : O(n) 预处理
    for(int i = 1; i < hash_N; i++) {
        // 正向哈希计算：H(i) = H(i-1) * P + S[i]
        fHash[i] = fHash[i - 1] * hash_prime + (unsigned char)s[i] - hash_offset + 1;
        // 预处理进制幂次：pk[i] = P^i
        pk[i] = pk[i - 1] * hash_prime;
        // 反向哈希计算：用于 O(1) 判断回文
        rHash[hash_N - 1 - i] = rHash[hash_N - i] * hash_prime + (unsigned char)s[hash_N - i - 1] - hash_offset + 1;
    }
}

// 获取子串 [l, r] 的正向哈希值，复杂度 O(1)
unsigned long long getFrontHash(int l, int r) {
    if (l > r || l < 0 || r >= hash_N) return 0;
    if (l == 0) return fHash[r];
    // 公式：H(r) - H(l-1) * P^(r-l+1)
    return fHash[r] - fHash[l - 1] * pk[r - l + 1];
}

// 获取子串 [l, r] 的反向哈希值，复杂度 O(1)
unsigned long long getReverseHash(int l, int r) {
    if (l > r || l < 0 || r >= hash_N) return 0;
    if (r == hash_N - 1) return rHash[l];
    return rHash[l] - rHash[r + 1] * pk[r - l + 1];
}

int main(){
    string s = "akshitchopra" ;
    // 示例：使用 31 作为 base
    hash_init(s, 31) ;
    cout << "Hash of 'akshi': " << getFrontHash(0,4) << endl ;
    return 0 ;
}
```
##### z_function Z 函数(扩展 KMP)
```cpp
// Z-Function 算法实现
// 详情参考：http://e-maxx-eng.github.io/string/z-function.html

/**
 * 计算字符串 s 的 Z 数组
 * z[i] 表示 s[i...n-1] 与 s[0...n-1] 的最长公共前缀长度（约定 z[0] = 0）
 * 时间复杂度 : O(n)，空间复杂度 : O(n)
 */
vector<int> z_function(string &s, int n) {
    vector<int> z(n);
    // l, r 维护当前匹配到的最靠右的窗口 [l, r]
    for (int i = 1, l = 0, r = 0; i < n; ++i) {
        // 如果 i 在当前窗口 [l, r] 内，利用已知信息初始化 z[i]
        if (i <= r) {
            z[i] = min(r - i + 1, z[i - l]);
        }
        // 尝试向外暴力匹配扩展
        while (i + z[i] < n && s[z[i]] == s[i + z[i]]) {
            ++z[i];
        }
        // 如果匹配超出了当前的 r，更新窗口边界
        if (i + z[i] - 1 > r) {
            l = i;
            r = i + z[i] - 1;
        }
    }
    return z;
}
```
#### Suffix Array 后缀数组
##### suffix_array 后缀数组
```cpp
#include <bits/stdc++.h>
using namespace std ;

/**
 * 后缀数组模板 (倍增算法实现)
 * 时间复杂度: 构建 O(n log n)，LCP O(n)
 * 空间复杂度: O(n)
 */
const int SA_MAX = 2e5 + 5;
char sa_str[SA_MAX];

// sa_pos[i]: 排名第 i 的后缀在原串中的起始位置
// sa_rank[i]: 起始位置为 i 的后缀在所有后缀中的排名
int sa_rank[SA_MAX], sa_pos[SA_MAX];

// sa_lcp[i]: 排名第 i 和第 i-1 的后缀的最长公共前缀长度
int sa_lcp[SA_MAX];

// 辅助数组：sa_cnt 用于桶计数，sa_next 用于维护桶边界，sa_bh/sa_b2h 用于标记桶首
int sa_cnt[SA_MAX], sa_next[SA_MAX];
bool sa_bh[SA_MAX], sa_b2h[SA_MAX];

void sa_reset(int n) {
    for (int i = 0; i <= n; ++i) {
        sa_rank[i] = sa_pos[i] = sa_lcp[i] = sa_cnt[i] = sa_next[i] = 0;
        sa_bh[i] = sa_b2h[i] = false;
    }
}

/**
 * 构建后缀数组，复杂度 : O(n log n)
 */
void sa_build(int n) {
    sa_reset(n);
    // 初始排序：按第一个字符排序
    for(int i = 0; i < n; ++i) sa_pos[i] = i;
    sort(sa_pos, sa_pos + n, [](int a, int b) { return sa_str[a] < sa_str[b]; });
    
    // 初始化桶标记
    for(int i = 0; i < n; ++i) {
        sa_bh[i] = (i == 0 || sa_str[sa_pos[i]] != sa_str[sa_pos[i-1]]);
        sa_b2h[i] = false;
    }

    // 倍增阶段：每次处理长度为 h 的前缀排序，推导出 2h 的排序
    for(int h = 1; h < n; h <<= 1) {
        int buckets = 0;
        for(int i = 0, j; i < n; i = j) {
            j = i + 1;
            while(j < n && !sa_bh[j]) ++j;
            sa_next[i] = j;
            ++buckets;
        }
        if(buckets == n) break; // 所有后缀排名已唯一，提前退出

        for(int i = 0; i < n; i = sa_next[i]) {
            sa_cnt[i] = 0;
            for(int j = i; j < sa_next[i]; ++j) sa_rank[sa_pos[j]] = i;
        }

        ++sa_cnt[sa_rank[n-h]];
        sa_b2h[sa_rank[n-h]] = true;
        for(int i = 0; i < n; i = sa_next[i]) {
            for(int j = i; j < sa_next[i]; ++j) {
                int s = sa_pos[j] - h;
                if(s >= 0) {
                    int head = sa_rank[s];
                    sa_rank[s] = head + sa_cnt[head]++;
                    sa_b2h[sa_rank[s]] = true;
                }
            }
            for(int j = i; j < sa_next[i]; ++j) {
                int s = sa_pos[j] - h;
                if(s >= 0 && sa_b2h[sa_rank[s]])
                    for(int k = sa_rank[s] + 1; k < n && !sa_bh[k] && sa_b2h[k]; ++k)
                        sa_b2h[k] = false;
            }
        }
        for(int i = 0; i < n; ++i) {
            sa_pos[sa_rank[i]] = i;
            sa_bh[i] |= sa_b2h[i];
        }
    }
    
    // 最终修正 rank 数组
    for(int i = 0; i < n; ++i) sa_rank[sa_pos[i]] = i;

    /**
     * 使用 Kasai 算法构建 LCP 数组
     * 利用性质: lcp[rank[i]] >= lcp[rank[i-1]] - 1
     * 复杂度 : O(n)
     */
    sa_lcp[0] = 0;
    for(int i = 0, h = 0; i < n; ++i) {
        if (sa_rank[i] > 0) {
            int j = sa_pos[sa_rank[i] - 1];
            while(i + h < n && j + h < n && sa_str[i + h] == sa_str[j + h]) ++h;
            sa_lcp[sa_rank[i]] = h;
            if(h > 0) --h; // 核心优化：下一次匹配从 h-1 开始
        }
    }
}
```
#### Suffix Tree 后缀树
##### suffix_tree 后缀树
```cpp
/**
 * Suffix Tree 实现 (Ukkonen 算法)
 * 复杂度: O(N log(ALPHABET)) 空间复杂度: O(N)
 * 节点数上限为 2 * 字符串长度
 */

const int ST_INF = 1e9, ST_MAX = 5e5 + 10, ST_DOLLAR = 257;
int st_S[ST_MAX];                           // 存储字符序列
map<int, int> st_to[ST_MAX * 2];            // 转移边 (Child pointers)
int st_sz, st_N, st_node, st_pos, st_remain;
int st_len[ST_MAX * 2], st_st[ST_MAX * 2], st_link[ST_MAX * 2], st_suff[ST_MAX * 2], st_par[ST_MAX * 2];

// 重置树结构
void st_reset(int ST = ST_MAX) {
    st_sz = 1;
    st_node = st_pos = st_remain = st_N = 0;
    for(int i = 0; i < 2 * ST; ++i) {
        st_to[i].clear();
        st_len[i] = ST_INF;
        st_st[i] = 0;
        st_link[i] = 0;
        st_suff[i] = 0;
        st_par[i] = 0;
    }
}

// 创建新节点
int st_make_node(int _pos, int _len, int _par){
    st_st[st_sz] = _pos;
    st_len[st_sz] = _len;
    st_par[st_sz] = _par;
    st_suff[st_sz] = st_N - st_remain; // 记录该节点对应的后缀起始位置
    return st_sz++;
}

// 沿边下行 (Edge traversal)
void st_go_edge(){
    while(st_pos > st_len[st_to[st_node][st_S[st_N - st_pos]]]){
        st_node = st_to[st_node][st_S[st_N - st_pos]];
        st_pos -= st_len[st_node];
    }
}

// 增量添加字符
void st_add_letter(int c){
    st_S[st_N++] = c;
    int last = 0;
    for(++st_remain, ++st_pos; st_pos > 0; --st_remain) {
        st_go_edge();
        int edge = st_S[st_N - st_pos];
        int &v = st_to[st_node][edge];
        int t = st_S[st_st[v] + st_pos - 1];

        if (v == 0) {   // 规则 1: 插入新叶子节点
            v = st_make_node(st_N - st_pos, ST_INF, st_node);
            st_link[last] = st_node;
            last = 0;
        }
        else if (t == c) { // 规则 3: 当前路径已存在 (隐式包含)
            st_link[last] = st_node;
            return;
        }
        else {  // 规则 2: 分裂当前边，创建新节点
            int u = st_make_node(st_st[v], st_pos - 1, st_node);
            st_to[u][c] = st_make_node(st_N - 1, ST_INF, u);
            st_to[u][t] = v;
            st_par[v] = u;
            st_st[v] += st_pos - 1;
            st_len[v] -= st_pos - 1;
            v = u;
            st_link[last] = u;
            last = u;
        }

        if(st_node == 0) { // 在根节点处理下一个后缀
            --st_pos;
        }
        else {  // 通过后缀链接跳转
            st_node = st_link[st_node];
        }
    }
}

/**
 * 构建后缀树
 * @param add_dollar 是否添加结束符 (为了让所有后缀都出现在叶子节点)
 */
void st_build(string &s, bool add_dollar = 0) {
    st_reset((int)s.length() + 2);
    for(size_t i = 0; i < s.length(); ++i) {
        st_add_letter((unsigned char)s[i]);
    }
    if (add_dollar) {
        st_add_letter(ST_DOLLAR);
    }
}
```
### DP 动态规划
#### convex_hull_trick 斜率优化/凸包优化
```cpp
/**
 * 动态维护上凸壳 (Maximum Hull)
 * 用于在 O(log N) 时间内插入直线 y = ax + b 并查询最大值
 * 如果需要求最小值 (Minimum Hull)，插入 (-a, -b)，查询结果取负
 * 时间复杂度: 单次插入/查询均摊 O(log N)
 * 空间复杂度: O(N)
 */

const long long CHT_INF = 1LL << 62;
bool cmpA; // 切换比较模式：按斜率排序 vs 按有效区间排序

struct Line {
    long long a, b;          // y = ax + b
    mutable long double xl;  // 该直线在凸壳上的左边界
    bool operator < (const Line &l) const {
        if (cmpA) return a < l.a; // 插入时按斜率排序
        return xl < l.xl;         // 查询时按左边界位置二分
    }
};

multiset<Line> hull;

// 检查直线 y 是否为“无用”直线（被 x 和 z 覆盖）
bool hull_bad(multiset<Line>::iterator y) {
    auto z = next(y);
    if (y == hull.begin()) {
        if (z == hull.end()) return false;
        return y->a == z->a && y->b <= z->b;
    }
    auto x = prev(y);
    if (z == hull.end()) {
        return y->a == x->a && y->b <= x->b;
    }
    // 判断交点位置，看 y 是否完全被 x 和 z 压在下面（用 __int128 防减法与乘法溢出）
    return (__int128)(x->b - y->b) * (z->a - y->a) >= (__int128)(y->b - z->b) * (y->a - x->a);
}

// 插入一条直线 y = ax + b
void hull_add(long long a, long long b) {
    cmpA = true;
    auto y = hull.insert(Line{a, b, -(long double)CHT_INF});
    
    // 如果新插入的直线本身就是无用的，直接删掉
    if (hull_bad(y)) { hull.erase(y); return; }
    
    // 向后和向前维护，删除因为 y 的加入而变无用的直线
    while (next(y) != hull.end() && hull_bad(next(y))) hull.erase(next(y));
    while (y != hull.begin() && hull_bad(prev(y))) hull.erase(prev(y));
    
    // 更新有效区间的左边界
    if (next(y) != hull.end()) next(y)->xl = (long double)((__int128)y->b - next(y)->b) / (next(y)->a - y->a);
    if (y != hull.begin()) y->xl = (long double)((__int128)y->b - prev(y)->b) / (prev(y)->a - y->a);
}

// 查询给定 x 坐标下的最大 y 值
long long hull_eval(long long x) {
    if (hull.empty()) return -CHT_INF;
    cmpA = false;
    // 在 multiset 中根据 xl 查找第一个可能最优的直线
    auto it = hull.lower_bound(Line{0, 0, (long double)x});
    if (it != hull.begin()) --it;
    return it->a * x + it->b;
}
```
#### lis 最长上升子序列
```cpp
const int MAX = 1003;

int dp[MAX], lis_prev[MAX], a[MAX];

// 动态规划方法 - 时间复杂度 O(n^2)，空间复杂度 O(n)
// dp[i] 表示以索引 i 处的元素结尾的最长上升子序列（LIS）的长度
int increasingSubsequence(int n) {
    if (n <= 0) return 0;
    int maxLength = 1, bestEnd = 0;
    dp[0] = 1;
    lis_prev[0] = -1;
    for (int i = 1; i < n; ++i) {
        dp[i] = 1;
        lis_prev[i] = -1;
        for (int j = i-1; j >= 0; --j) {
            if (dp[j] + 1 > dp[i] && a[j] < a[i]) {
                dp[i] = dp[j] + 1;
                lis_prev[i] = j;
            }
        }
        if (dp[i] > maxLength) {
            bestEnd = i;
            maxLength = dp[i];
        }
    }
    // 从 lis_prev[] 数组构造最长上升子序列的具体内容
    /*
        vector <int> lis;
        for (int j = 0; j < maxLength; ++j)
        {
            lis.push_back(a[bestEnd]);
            bestEnd = lis_prev[bestEnd];
        }
        reverse(lis.begin(), lis.end());
        for (int i = 0; i < lis.size(); ++i)
            printf("%d ", lis[i]);
        printf("\n");
    */
    return maxLength;
}

// 二分查找 + 贪心算法 - 时间复杂度 O(n log n)，空间复杂度 O(n)
// 详情参考：wikipedia.org/wiki/Longest_increasing_subsequence
int increasingSubsequence2(int n) {
    if (n <= 0) return 0;
    vector<int> temp;
    vector<int>::iterator v;
    temp.push_back(a[0]);
    for (int i = 1; i < n; ++i) {
        if (a[i] > temp.back()) temp.push_back(a[i]);
        else {
            // 严格上升用 lower_bound（若求最长不下降则上行改 >= 且此处改 upper_bound）
            v = lower_bound(temp.begin(), temp.end(), a[i]);
            *v = a[i];
        }
    }
    // 用于输出当前 temp 数组的内容
    //for (int i=0; i<temp.size(); ++i) printf("%d ", temp[i]);
    return temp.size();
}
```
#### lps_in_O(n) Manacher 算法(线性最长回文子串)
```cpp
// 返回最长回文子串的长度。
// 时间复杂度 O(n)。
// 空间复杂度 O(n)。
int LPSManchers(string input) {
    bool onlyOddPalindrome = false;
    // 如果只需要处理奇数长度的回文，取消下一行的注释。
    // onlyOddPalindrome = true; 
    
    // 通过插入 '$' 字符将原始字符串处理成新字符串
    // 这样做可以将奇数长度和偶数长度的回文统一处理
    string newInput = "$";
    for(size_t i = 0; i < input.length(); i++) {
        newInput += input[i];
        newInput += '$';
    }
    input = newInput;

    int length = input.length();
    vector<int> T(length, 0); // T[i] 存储以 i 为中心的回文半径（包含中心）
    int start = 0;
    int end = 0;
    for(int i = 0; i < length; ) {
        // 以当前 i 为中心，向两边暴力扩展匹配
        while((start > 0) && (end < length - 1) && (input[start-1] == input[end+1])) {
            start--;
            end++;
        }
        T[i] = end - start + 1;
        
        // 如果已经匹配到了字符串末尾，直接跳出
        if(end == length - 1) {
            break;
        }
        
        // 计算下一个中心位置
        int newCenter = end + (i%2 == 0 ? 1 : 0);
        for(int j = i + 1; j <= end; j++) {
            // 利用回文的对称性，计算 j 处可能的回文半径
            T[j] = min(T[i - (j - i)], 2 * (end - j) + 1);
            
            // 如果 j 处的回文正好触及了当前右边界 end，则 j 成为新的中心
            if(j + T[i - (j - i)]/2 == end) {
                newCenter = j;
                break;
            }
        }
        i = newCenter;
        end = i + T[i]/2;
        start = i - T[i]/2;
    }
    
    // 遍历 T 数组寻找最大回文长度
    int maxLen = 0;
    for(int i = 0; i < length; i++) {
        if(!onlyOddPalindrome || (i & 1)) {
            int val;
            // 在填充了 '$' 的字符串中，T[i]/2 恰好是原字符串中的回文长度
            val = T[i]/2;
            if(maxLen < val) {
                maxLen = val;
            }
        }
    }
    return maxLen;
}
```
## Python3
### Maths 数学
#### basics 基础数学(GCD,快速幂等)
```py
# 返回 (a + b) mod c
# 时间复杂度: O(1)，空间复杂度: O(1)
def add(a, b, c):
    return (a + b) % c

# 返回 (a * b) mod c
# 时间复杂度: O(1)，空间复杂度: O(1)
def mod(a, b, c):
    return (a * b) % c

# 时间复杂度: O(max(log2(a), log2(b)))，空间复杂度: O(1)
# 欧几里得算法求最大公约数
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

# 时间复杂度: O(max(log2(a), log2(b)))，空间复杂度: O(1)
# 求最小公倍数
def lcm(a, b):
    if a == 0 or b == 0:
        return 0
    w = a // gcd(a, b)
    return w * b

# 返回 a^b
# 时间复杂度: O(log2(b))，空间复杂度: O(1)
# 快速幂算法
def expo(a, b):
    x, y = 1, a
    while(b > 0):
        if(b & 1):
            x = x * y
        y = y * y
        b >>= 1
    return x

# 返回 (a ^ b) mod m
# 时间复杂度: O(log2(b))，空间复杂度: O(1)
# 模幂运算（快速幂取模）
def power(a, b, m):
    x, y = 1 % m, a % m
    while(b > 0):
        if(b & 1):
            x = mod(x, y, m)
        y = mod(y, y, m)
        b >>= 1
    return x

# 返回 a 的逆元 (a ^ (-1)) mod m
# 仅当 m 为质数时适用（基于费马小定理）
# 时间复杂度: O(log2(m))，空间复杂度: O(1)
def inv(a, m):
    return power(a, m - 2, m)

# 扩展欧几里得算法求逆元
# 适用于 n 不一定是质数的情况（只要 gcd(a, n) == 1，不存在返回 -1）
# 时间复杂度: O(log(min(a, n)))，空间复杂度: O(1)
def mod_inverse(a, n):
    N = n
    xx = 0
    yy = 1
    y = 0
    x = 1
    while(n > 0):
        q = a // n
        t = n
        n = a % n
        a = t
        t = xx
        xx = x - q * xx
        x = t
        t = yy
        yy = y - q * yy
        y = t
    if a != 1:
        return -1
    return x % N
```
#### combinations 组合数学(扩展卢卡斯定理)
```py
# 通用的 nCr 模 m 计算模板
# 其中 m, n, r 可以是任何范围内的整数
# 使用时直接调用 ncr(n, r, m) 即可
# 时间复杂度: O(sqrt(m) + sum(p_i^e_i) + sum(log_{p_i}(n) * log(n)))
# 空间复杂度: O(max(p_i^e_i))

def factorise(m):
    """对模数 m 进行质因数分解"""
    ans = []
    p = 2
    while p * p <= m:
        if m % p == 0:
            e = 0
            while m % p == 0:
                m //= p
                e += 1
            ans.append([p, e])
        p += 1
    if m > 1:
        ans.append([m, 1])
    return ans

def mulmod(a, b, c):
    """防止乘法溢出的取模乘法"""
    res = a * b
    if (res >= c):
        res %= c
    return res

def mod_inverse(a, n):
    """扩展欧几里得算法求逆元"""
    N = n
    xx = 0
    yy = 1
    y = 0
    x = 1
    while(n > 0):
        q = a // n
        t = n
        n = a % n
        a = t
        t = xx
        xx = x - q * xx
        x = t
        t = yy
        yy = y - q * yy
        y = t
    x %= N
    x += N
    x %= N
    return x

def expo(a, b):
    """普通快速幂"""
    x = 1
    y = a
    while(b > 0):
        if (b&1):
            x = x * y
        y = y * y
        b >>= 1
    return x

def power(a, b, c):
    """取模快速幂"""
    x = 1
    y = a
    while(b > 0):
        if (b&1):
            x = mulmod(x, y, c)
        y = mulmod(y, y, c)
        b >>= 1
    return x

def init(p, pk):
    """预处理阶乘，排除所有 p 的倍数"""
    fact = []
    fact.append(1)
    for i in range(1, pk):
        red = i
        if (red % p == 0):
            red = 1
        fact.append(mulmod(fact[i-1], red, pk))
    return fact

def fact_mod(n, p, pk, fact):
    """计算 n! mod p^k，剔除所有 p 的因子"""
    res = 1
    while(n > 0):
        times = n//pk
        res = mulmod(res, power(fact[pk-1], times, pk), pk)
        res = mulmod(res, fact[n%pk], pk)
        n //= p
    return res

def count_fact(n, p):
    """计算 n! 中包含质因子 p 的个数 (勒让德定理)"""
    ans = 0
    while(n > 0):
        ans += n//p
        n //= p
    return ans

def ncr_pk(n, r, p, e):
    """计算 nCr mod p^e"""
    if (r > n or r < 0):
        return 0
    if (r == 0 or n == r):
        return 1
    # 计算 n! / (r! * (n-r)!) 中 p 的总幂次
    _e = count_fact(n, p) - count_fact(r, p) - count_fact(n-r, p)
    assert(_e >= 0)
    if (_e >= e):
        return 0
    pk = expo(p, e)
    fact = init(p, pk)
    # 计算不含 p 因子的组合数部分，再乘回 p^_e
    ans = fact_mod(n, p, pk, fact)
    ans = mulmod(ans, mod_inverse(fact_mod(r, p, pk, fact), pk), pk)
    ans = mulmod(ans, mod_inverse(fact_mod(n-r, p, pk, fact), pk), pk)
    ans = mulmod(ans, expo(p, _e), pk)
    return ans

def pre_process(rem, mods):
    """为中国剩余定理（CRT）预处理系数"""
    crt = []
    a = 1
    b = 1
    m = mods[0]
    crt.append([mods[0], a, b])
    L = len(mods)
    for i in range(1, L):
        a = mod_inverse(m, mods[i])
        b = mod_inverse(mods[i], m)
        crt.append([m, a, b])
        m *= mods[i]
    assert(len(crt) == len(mods))
    return crt

def find_crt(rem, mods, crt):
    """执行中国剩余定理合并结果"""
    assert(len(crt) == len(mods))
    ans = rem[0]
    m = crt[0][0]
    L = len(mods)
    for i in range(1, L):
        a = crt[i][1]
        b = crt[i][2]
        m = crt[i][0]
        _m = m * mods[i]
        ans = mulmod(ans, b * mods[i], _m)
        ans = (ans + mulmod(rem[i], a * m, _m)) % (_m)
    return ans

def ncr(n, r, m):
    """扩展卢卡斯定理入口函数"""
    if m == 1:
        return 0
    pf = factorise(m)
    rem = []
    mods = []
    L = len(pf)
    for i in range(L):
        # 逐个计算 nCr mod p_i^e_i
        get = ncr_pk(n, r, pf[i][0], pf[i][1])
        rem.append(get)
        mods.append(expo(pf[i][0], pf[i][1]))
    # 使用 CRT 合并
    crt = pre_process(rem, mods)
    ans = find_crt(rem, mods, crt)
    return ans
```
#### factorise 整数分解(Pollard-Rho)
```py
# Pollard-Rho-Brent 整数分解算法
# 时间复杂度: O(n^(1/4) * log2(n))
# 空间复杂度: O(10^5 + log n)

import random
from collections import deque

def gcd(a, b):
    """求最大公约数"""
    while b:
        a, b = b, a % b
    return a

def expo(a, b):
    """普通快速幂"""
    x, y = 1, a
    while(b > 0):
        if(b & 1):
            x = x * y
        y = y * y
        b >>= 1
    return x

# 预处理小素数筛，加速 100000 以内的判断
primes = [0] * 100000

def sieve():
    """埃氏筛法预处理"""
    primes[1] = 1
    primes[2] = 2
    j = 4
    while(j < 100000):
        primes[j] = 2
        j += 2
    j = 3
    while(j < 100000):
        if primes[j] == 0:
            primes[j] = j
            i = j * j
            k = j << 1
            while(i < 100000):
                primes[i] = j
                i += k
        j += 2

# 使用 Rabin-Miller 算法检查 p 是否为素数
def rabin_miller(p):
    if p < 2:
        return False
    if(p < 100000):
        if primes[2] == 0:
            sieve()
        return primes[p] == p
    if(p % 2 == 0):
        return False
    s = p - 1
    while(s % 2 == 0):
        s >>= 1
    # 进行 5 次随机测试，足以保证竞赛要求的准确率
    for i in range(5):
        a = random.randrange(p - 1) + 1
        temp = s
        mod = pow(a, temp, p)
        while(temp != p - 1 and mod != 1 and mod != p - 1):
            mod = (mod * mod) % p
            temp = temp * 2
        if(mod != p - 1 and temp % 2 == 0):
            return False
    return True

# Brent 改进版 Pollard's Rho 算法，返回 N 的一个非平凡因子
def brent(N):
    if(N % 2 == 0):
        return 2
    if(N < 100000):
        if primes[2] == 0:
            sieve()
        return primes[N]
    y, c, m = random.randint(1, N - 1), random.randint(1, N - 1), 128
    g, r, q = 1, 1, 1
    while g == 1:
        x = y
        for i in range(r):
            y = ((y * y) % N + c) % N
        k = 0
        while(k < r and g == 1):
            ys = y
            for i in range(min(m, r - k)):
                y = ((y * y) % N + c) % N
                # 累积 abs(x-y) 的乘积，减少 GCD 调用频率
                q = q * (abs(x - y)) % N
            g = gcd(q, N)
            k = k + m
        r = r * 2
    # 如果 g == N，说明步子迈大了，退回去逐步找
    if g == N:
        while True:
            ys = ((ys * ys) % N + c) % N
            g = gcd(abs(x - ys), N)
            if g > 1:
                break
    return g

def factorise(n):
    """利用队列实现递归分解，将 n 分解为全质因数列表"""
    if n <= 1:
        return []
    Q_1 = deque([n])
    Q_2 = []
    while Q_1:
        l = Q_1.popleft()
        if(l <= 1): continue
        if(rabin_miller(l)):
            Q_2.append(l)
            continue
        d = brent(l)
        if(d == l):
            # 如果分解失败（极少见），重新入队再试一次
            Q_1.append(l)
        else:
            Q_1.append(d)
            Q_1.append(l // d)
    return Q_2

# 程序入口
sieve()
try:
    line = input()
    if line:
        t = int(line)
        for _ in range(t):
            n = int(input())
            L = factorise(n)
            L.sort()
            i = 0
            while(i < len(L)):
                cnt = L.count(L[i])
                # 以 p^e 的格式输出
                print(f"{L[i]}^{cnt}", end=" ")
                i += cnt
            print()
except EOFError:
    pass
```
#### mod_inverse 模逆元
```py
# 时间复杂度: O(log(min(a, n)))，空间复杂度: O(1)
def gcd(a, b):
    """
    欧几里得算法：计算 a 和 b 的最大公约数 (GCD)
    原理：gcd(a, b) = gcd(b, a % b)
    """
    while b:
        a, b = b, a % b
    return a

def mod_inverse(a, n):
    """
    扩展欧几里得算法：计算 a 在模 n 意义下的乘法逆元
    即寻找一个 x，使得 (a * x) % n == 1
    注意：只有当 gcd(a, n) == 1 时，逆元才存在
    """
    N = n
    xx = 0
    yy = 1
    y = 0
    x = 1
    while(n > 0):
        # 计算商 q 和余数 n
        q = a // n
        t = n
        n = a % n
        a = t
        
        # 迭代更新 x 和 y，使得 a*x + n*y = gcd(最初的a, 最初的n)
        t = xx
        xx = x - q * xx
        x = t
        
        t = yy
        yy = y - q * yy
        y = t
        
    if a != 1:
        return -1
    # 确保结果为正数
    x %= N
    x += N
    x %= N
    return x
```
#### prime_sieve 质数筛
```py
# 质数筛：primes[i] 存储 i 的一个质因子

primes = [0] * 1000000

# 时间复杂度: O(n * log2(log2(n)))，空间复杂度: O(n)
def sieve():
    # 初始化：1 的质因子设为 1，2 的质因子设为 2
    primes[1] = 1
    primes[2] = 2
    
    # 预处理所有的偶数，它们的最小质因子都是 2
    j = 4
    while(j < 1000000):
        primes[j] = 2
        j += 2
        
    # 从 3 开始筛奇数
    j = 3
    while(j < 1000000):
        if primes[j] == 0:
            # 如果 primes[j] 为 0，说明 j 是质数
            primes[j] = j
            i = j * j
            k = j << 1 # 步长为 2j（跳过偶数）
            while(i < 1000000):
                # 标记 i 的质因子为 j
                primes[i] = j
                i += k
        j += 2
```
### Polynomials 多项式
#### 64bit-fftmod 64 位多项式取模优化 (Kronecker 置换)
```py
# 摘自 min_25 在 HackerRank 上的提交记录。
# 它利用 Python 的大整数乘法模拟 64 位 FFT 效果，速度极快
# 几乎可以与 C++ 代码媲美。
# 使用方法：直接调用 poly_mul(f, g, mod) 传入两个多项式系数列表。
# 时间复杂度: 取决于大整数乘法（CPython Karatsuba 约 O(B^1.585)，B = (|f|+|g|) * shift）
# 空间复杂度: O(B) bits

def ilog2(n):
    """计算 log2(n) 的整数部分"""
    return 0 if n <= 0 else n.bit_length() - 1

def pack(pack, shamt):
    """
    将多项式系数“打包”成一个超大整数。
    shamt: 每个系数占据的位偏移量。
    """
    size = len(pack)
    while size > 1:
        npack = []
        for i in range(0, size - 1, 2):
            # 将相邻的两个系数合并
            npack += [pack[i] | (pack[i+1] << shamt)]
        if size & 1:
            npack += [pack[-1]]
        # 递归打包，偏移量每次翻倍
        pack, size, shamt = npack, (size + 1) >> 1, shamt << 1
    return pack[0]

def unpack(M, size, shamt):
    """
    将大整数“解包”回多项式系数。
    M: 打包后的超大整数，size: 结果长度，shamt: 初始位偏移量。
    """
    s, sizes = size, []
    while s > 1:
        sizes += [s]
        s = (s + 1) >> 1
    ret = [M]
    # 按照打包的逆过程进行位运算提取
    for size in sizes[::-1]:
        mask, nret = (1 << shamt) - 1, []
        for c in ret:
            nret += [c & mask, c >> shamt]
        ret, shamt = nret[:size], shamt >> 1
    return ret

def poly_mul(f, g, mod = 1000000007):
    """
    执行两个多项式的卷积。
    原理：Kronecker Substitution。
    将多项式 A(x) 和 B(x) 转化为大整数 A(2^k) 和 B(2^k)，相乘后再拆分。
    """
    if not f or not g: return []
    f = [x % mod for x in f]
    g = [x % mod for x in g]
    size = min(len(f), len(g))
    # 计算安全的位移长度，防止系数相乘并累加后发生位冲突
    shift = ((mod - 1) ** 2 * size).bit_length()
    rsize = len(f) + len(g) - 1
    # 核心：一次大整数乘法搞定卷积
    h = unpack(pack(f, shift) * pack(g, shift), rsize, shift * (1 << ilog2(rsize - 1)))
    return [int(x % mod) for x in h]
```