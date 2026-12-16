# 树上 DP

本质：用树的天然递归结构/线性性质完成 dp；

## 1. 利用递归性质

**0）总述**

条件：**限制总是在相邻节点上，或枚举路径**；

经典问题：枚举所有路径（求树的直径），树上独立子集（没有上司的舞会），对于路径计算考虑每条边的贡献（[树上染色](https://www.luogu.com.cn/problem/P3177)）

其他题目： [Gem 气垫车](https://www.luogu.com.cn/problem/P4395)

**1）树上背包问题**

条件：

对总容量/数量有限制；

对物品的选择有先后限制，限制形状呈现森林形；（由树形结构隐含）

解法：对每个点进行分组背包 dp 即可

分类：

1. 节点体积任意：时间复杂度 $O(nV^2)$；
2. 节点体积为 1：时间复杂度 $O(nV)$ (V<n)（上下限优化）

例题： [潜入行动](https://www.luogu.com.cn/problem/P4516) [树上染色](https://www.luogu.com.cn/problem/P3177) [city safety](https://codeforces.com/gym/103428/problem/H)

**2）二次扫描与换根法**

条件：

以每个点为根结果都不一样，相邻的根的结果可以互相利用；

且换根时信息可以快速调整，基本是累加形式；

解法：先 dp 一遍，再进行一遍换根递推，整体时间复杂度 $O(n)$

例题：寻找树的重心 [Nearby Cows G](https://www.luogu.com.cn/problem/P3047)

## 2. 利用线性性质

条件：本质上是线性 dp，但结合了树结构

解法：利用树的线性性质；维护的数据结构需要回溯

例题： [最大子树和](https://www.luogu.com.cn/problem/P1122) （最大子段和的树上版） [括号树](https://www.luogu.com.cn/problem/P5658)
