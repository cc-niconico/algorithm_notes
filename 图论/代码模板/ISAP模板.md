# ISAP 模板

```cpp

const int maxn=1e3+5;  
const int maxm=1e6+5;  
const int INF=1e9;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to,f;}e[maxm<<1];  
void add(int u,int v,int f){e[++tot]={v,head[u],f};head[u]=tot;}  
  
int N,s,t;  
  
int nw[maxn],h[maxn],gap[maxn];  
bool bfs(){
	memset(h,0,sizeof h);
	memset(gap,0,sizeof gap);  
    h[t]=1;
    queue<int> q;q.push(t);  
    while(!q.empty()){  
        int x=q.front();q.pop();  
        ++gap[h[x]];  
        for(int i=head[x];i;i=e[i].to)if(e[i^1].f){  
            int y=e[i].v;if(h[y])continue;  
            h[y]=h[x]+1;q.push(y);  
        }  
    }
    return h[s];  
}  
  
int dfs(int x,int sum){  
    if(x==t)return sum;  
    int flow=0;  
    for(int i=nw[x];i;nw[x]=i=e[i].to)if(e[i].f){  
        int y=e[i].v;if(h[x]!=h[y]+1)continue;  
        int k=dfs(y,min(e[i].f,sum-flow));  
        flow+=k,e[i].f-=k,e[i^1].f+=k;  
        if(sum==flow||h[s]>N)return flow;  
    }  
    if(!--gap[h[x]])h[s]=N+1;  
    ++h[x],++gap[h[x]];nw[x]=head[x];  
    return flow;  
}  
  
int ISAP(){  
    memcpy(nw,head,sizeof nw);  
    int max_flow=0;  
    if(!bfs())return max_flow;  
    while(h[s]<=N) max_flow+=dfs(s,INF);  
    return max_flow;  
}
```
