# Tarjan 算法模板

## e-Dcc

```cpp
const int maxn=1e5+5;  
const int maxm=5e5+5;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to;}e[maxm<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int dfn[maxn],num,low[maxn];  //low数组直接就可以作为dcc标号
bool birdge[maxm<<1];  
int dcc[maxn],cnt_dcc;  
int stk[maxn],top;  //每次根节点所在的边双会留在栈里
void tarjan(int x,int pre){  
    dfn[x]=low[x]=++num;stk[++top]=x;  
    for(int i=head[x];i;i=e[i].to)if((i^1)!=pre){  
            int y=e[i].v;  
            if(!dfn[y]){  
                tarjan(y,i),low[x]=min(low[x],low[y]);  
                if(dfn[x]<low[y]){  
                    birdge[i]=birdge[i^1]=1;  
                    ++cnt_dcc;  
                    for(int z=0;z!=y;top--)z=stk[top],dcc[z]=cnt_dcc;
                }  
            }  
            else low[x]=min(low[x],dfn[y]);  
        }  
}  
int n;  
void solve(){  
    for(int i=1;i<=n;i++)if(!dfn[i]){
	    tarjan(i,0);
	    ++cnt_dcc;
	    while(top)dcc[stk[top--]]=cnt_dcc;
    }  
}
```

## v-Dcc

```cpp
const int maxn=1e5+5;  
const int maxm=5e5+5;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to;}e[maxm<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int dfn[maxn],num,low[maxn];  
bool cut[maxn];int root;  
int stk[maxn],top;  //每次根节点会留在栈里
vector<int> dcc[maxn];int cnt_dcc;  
void tarjan(int x,int pre){  
    dfn[x]=low[x]=++num;stk[++top]=x;  
    if(!head[x]){++cnt_dcc;dcc[cnt_dcc].push_back(x);return;}  //需要保证孤立点无自环
    int cnt_cut=0;  
    for(int i=head[x];i;i=e[i].to)if((i^1)!=pre){  
            int y=e[i].v;  
            if(!dfn[y]){  
                tarjan(y,i),low[x]=min(low[x],low[y]);  
                if(dfn[x]<=low[y]){  
                    cnt_cut++;++cnt_dcc;  
                    for(int z=0;z!=y;top--)z=stk[top],dcc[cnt_dcc].push_back(z); 
                    dcc[cnt_dcc].push_back(x);  
                }  
            }  
            else low[x]=min(low[x],dfn[y]);  
        }  
    if(root==x?cnt_cut>=2:cnt_cut>=1)cut[x]=1;  
}  
int n;  
void solve(){  
    for(int i=1;i<=n;i++)if(!dfn[i]){  
        root=i,top=0;  
        tarjan(i,0);  
    }  
}
```

## 圆方树建图

```cpp
const int maxn=1e5+5;  
const int maxm=5e5+5;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to;}e[maxm<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
vector<int> G[maxn<<1];int cnt_tree;  
int dfn[maxn],low[maxn],num;  
int stk[maxn],top;  
void tarjan(int x,int pre){  
    dfn[x]=low[x]=++num;stk[++top]=x;  
    for(int i=head[x];i;i=e[i].to)if(i!=(pre^1)){  
        int y=e[i].v;  
        if(!dfn[y]){  
            tarjan(y,i);low[x]=min(low[x],low[y]);  
            if(dfn[x]<=low[y]){  
                ++cnt_tree;  
                for(int z=0;z!=y;top--)
	                z=stk[top],G[cnt_tree].push_back(z),G[z].push_back(cnt_tree);  
                G[x].push_back(cnt_tree),G[cnt_tree].push_back(x);  
            }  
        }  
        else low[x]=min(low[x],dfn[y]);  
    }  
}  
void solve(){  
    int n,m;cin>>n>>m;  
    cnt_tree=n;  
    for(int i=1;i<=n;i++)if(!dfn[i])tarjan(i,0);  
}
```

## 有向图-强连通分量

```cpp
const int maxn=1e5+5;  
const int maxm=5e5+5;  
  
int head[maxn],tot;  
struct ele_e{int v,to;}e[maxm];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int dfn[maxn],low[maxn],num;  
int stk[maxn],top;  //have数组用!scc取代
int scc[maxn],cnt_scc;  
void tarjan(int x){  
    dfn[x]=low[x]=++num;  
    stk[++top]=x;
    for(int i=head[x];i;i=e[i].to){  
        int y=e[i].v;  
        if(!dfn[y])tarjan(y),low[x]=min(low[x],low[y]);  
        else if(!scc[y])low[x]=min(low[x],dfn[y]);  
    }  
    if(low[x]==dfn[x]){  
        ++cnt_scc;
        for(int y=0;y!=x;top--)y=stk[top],scc[y]=cnt_scc;
    }  
}

int n;
void solve(){
	for(int i=1;i<=n;i++)if(!dfn[i])tarjan(i);
}
//注意可能有重边
```
