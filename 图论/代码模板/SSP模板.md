# SSP 模板

```cpp
const int maxn=5e3+5;  
const int maxm=5e4+5;  
const int INF=0x3f3f3f3f;  
  
int n,m,s,t;  
int head[maxn],tot=1;  
struct ele_e{int v,to,f,c;}e[maxm<<1];  
void add(int u,int v,int f,int c){e[++tot]={v,head[u],f,c};head[u]=tot;}  
  
int dis[maxn],pre[maxn],incf[maxn];  
bool have[maxn];  
  
bool SPFA(){  
    mset(dis,0x3f,n);  
    dis[s]=0,incf[s]=1e9;  
    queue<int> q;q.push(s);have[s]=1;  
    while(!q.empty()){  
        int x=q.front();q.pop();have[x]=0;  
        for(int i=head[x];i;i=e[i].to)if(e[i].f){  
            int y=e[i].v;if(dis[y]<=dis[x]+e[i].c)continue;  
            dis[y]=dis[x]+e[i].c;pre[y]=i;incf[y]=min(incf[x],e[i].f);  
            if(!have[y])have[y]=1,q.push(y);  
        }  
    }  
    return dis[t]!=INF;  
}  
  
int max_flow,min_cost;  
void aug(){  
    int x=t;  
    while(x!=s){  
        int i=pre[x];  
        e[i].f-=incf[t];  
        e[i^1].f+=incf[t];  
        x=e[i^1].v;  
    }  
    max_flow+=incf[t];  
    min_cost+=incf[t]*dis[t];  
}

void solve(){
	max_flow=min_cost=0;
	while(SPFA())aug();
}
```

## Primal-Dual

```cpp
const int maxn=5e3+5;  
const int maxm=5e4+5;  
const int INF=0x3f3f3f3f;  

int n,m,s,t;
int max_flow,min_cost;
int head[maxn],tot=1;
struct ele_e{int v,to,f,c;}e[maxm<<1];
void add(int u,int v,int f,int c){e[++tot]={v,head[u],f,c};head[u]=tot;}

int dis[maxn],h[maxn],pre[maxn],incf[maxn];
bool have[maxn],vis[maxn];

void SPFA(){
    mset(dis,0x3f,n);dis[s]=0;
    queue<int> q;q.push(s),have[s]=1;
    while(!q.empty()){
        int x=q.front();q.pop(),have[x]=0;
        for(int i=head[x];i;i=e[i].to)if(e[i].f){
            int y=e[i].v;if(dis[y]<=dis[x]+e[i].c)continue;
            dis[y]=dis[x]+e[i].c;
            if(!have[y]){
                q.push(y),have[y]=1;
            }
        }
    }
    for(int i=1;i<=n;i++)h[i]=dis[i];
}

bool dijkstra(){
    mset(dis,0x3f,n),dis[s]=0,mset(vis,0,n),incf[s]=INF;
    priority_queue<pii> q;q.push({-dis[s],s});
    while(!q.empty()){
        int x=q.top().se;q.pop();
        if(vis[x])continue;
        vis[x]=1;
        for(int i=head[x];i;i=e[i].to)if(e[i].f){
            int y=e[i].v;if(vis[y]||dis[y]<=dis[x]+h[x]+e[i].c-h[y])continue;
            dis[y]=dis[x]+h[x]+e[i].c-h[y];
            pre[y]=i,incf[y]=min(incf[x],e[i].f);
            q.push({-dis[y],y});
        }
    }
    for(int i=1;i<=n;i++)if(vis[i])h[i]+=dis[i];
    return vis[t];
}

void aug(){
    int x=t;
    while(x!=s){
        int i=pre[x];
        e[i].f-=incf[t];
        e[i^1].f+=incf[t];
        x=e[i^1].v;
    }
    max_flow+=incf[t];
    min_cost+=incf[t]*h[t];
}

void solve(){
	max_flow=min_cost=0;
    SPFA();
    while(dijkstra())aug();
}
```
