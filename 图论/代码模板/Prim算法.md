# Prim 算法模板

```cpp
const int maxn=5e3+5;  
const int INF=0x3f3f3f3f;  
int e[maxn][maxn],d[maxn];  //负无穷表示已访问，正无穷表示未更新
int prim(int n){  
    mset(d,0x3f,n);d[1]=0,d[0]=INF;  //方便减少不连通时的判断
    int res=0;  
    for(int i=1;i<=n;i++){  
        int x=0;  
        for(int j=1;j<=n;j++)if(d[j]!=-INF&&(x==0||d[x]>d[j]))x=j;  
        if(d[x]==INF)return INF;  //不连通
        res+=d[x];d[x]=-INF;  
        for(int y=1;y<=n;y++)if(e[x][y]!=INF)d[y]=min(d[y],e[x][y]);  //条件为有边
    }  
    return res;  
}
```

稀疏图也可用堆优化，但就不如直接 Kruskal
