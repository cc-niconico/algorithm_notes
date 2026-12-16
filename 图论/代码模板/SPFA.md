# SPFA 模板

```cpp
const int maxn=1000;  
const int maxm=10000;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to,w;}e[maxm];  
void add(int u,int v,int w){e[++tot]={v,head[u],w};head[u]=tot;}  
  
int dis[maxn],n;bool have[maxn];  
void SPFA(int s){  
    mset(dis,0x3f,n);dis[s]=0;  
    queue<int> q;q.push(s);have[s]=1;  
    while(!q.empty()){  
        int x=q.front();q.pop();have[x]=0;  
        for(int i=head[x];i;i=e[i].to){  
            int y=e[i].v;if(dis[y]<=dis[x]+e[i].w)continue;  
            dis[y]=dis[x]+e[i].w;  
            if(!have[y])q.push(y),have[y]=1;  
        }  
    }  
}
```

简单优化：

1. 入队优化，若入对的点距离小于队头点的距离，则从队头压入
2. 出队优化，找到第一个小于队中距离平均值的点进行处理，不满足的扔到队尾
