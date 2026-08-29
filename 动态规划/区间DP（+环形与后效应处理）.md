1.特征：
	1）有明显的关于区间包含/并列不相关关系的最优子结构
	2）线性左端点不变不足以满足dp的转移
2.题型：
	1）一维区间DP [涂色](https://www.luogu.com.cn/problem/P4170) 
	2）二维区间DP [翻转逆序对](https://www.luogu.com.cn/problem/P16920) 
	3）环形区间DP：断环复制二倍
	4）一些非标准区间DP，转移方程与区间DP一致
3.后效应处理：
	1）断环强制选中，二次线性DP（后效应处理）
	2）断环复制二倍转成线性DP
	3）同层转移相互依赖，用线性代数求解方程组；尤其是涉及概率期望的问题；
	例题：[小玲的烦恼](https://www.luogu.com.cn/problem/P5516) [Broken robot](https://www.luogu.com.cn/problem/CF24D) 
