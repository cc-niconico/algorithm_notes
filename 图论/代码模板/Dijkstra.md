# Dijkstra 模板

邻接矩阵：

```cpp
const int maxn=1000;  
  
int e[maxn][maxn],n;  
int dis[maxn];bool vis[maxn];  
  
void dijkstra(int s){  
    mset(dis,0x3f,n);dis[s]=0;  
    mset(vis,0,n);  
    for(int i=1;i<n;i++){  
        int x=0;  
        for(int j=1;j<=n;j++)if(!vis[j]&&(x==0||dis[j]<dis[x]))x=j;  
        vis[x]=1;  
        for(int j=1;j<=n;j++)if(!vis[j]&&e[x][j]!=-1)
	        dis[j]=min(dis[j],dis[x]+e[x][j]);  
    }  
}
```

邻接表：

```cpp
const int maxn=1e5;  
const int maxm=1e6;  
  
int n;
int head[maxn],tot;  
struct ele_e{int v,to,w;}e[maxm<<1];  
void add(int u,int v,int w){e[++tot]={v,head[u],w};head[u]=tot;}  
  
int dis[maxn];bool vis[maxn];  
void dijkstra(int s){  
    mset(dis,0x3f,n);dis[s]=0;  
    mset(vis,0,n);
    priority_queue<pii> q;q.push({-dis[s],s});  
    while(!q.empty()){  
        int x=q.top().se;q.pop();  
        if(vis[x])continue;  
        vis[x]=1;  
        for(int i=head[x];i;i=e[i].to){  
            int y=e[i].v;if(vis[y]||dis[y]<=dis[x]+e[i].w)continue;  
            dis[y]=dis[x]+e[i].w;q.push({-dis[y],y});  
        }  
    }  
}
```
