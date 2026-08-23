#### DFN序+ST表求
```cpp
const int maxn=1e5+5;  
const int maxlg=18;  
  
int head[maxn],tot;  
struct ele_e{int v,to;}e[maxn<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int n;  
int st[maxlg][maxn],dfn[maxn],num,lg[maxn];  
void dfs0(int x,int fu){  
    dfn[x]=++num;  
    for(int i=head[x];i;i=e[i].to){  
        int y=e[i].v;if(y==fu)continue;  
        dfs0(y,x);st[0][dfn[y]]=x;  
    }  
}  
int get_pre(int x,int y){return dfn[x]<dfn[y]?x:y;}  
void init_lca(){  
    lg[0]=-1;for(int i=1;i<=n;i++)lg[i]=lg[i>>1]+1;  
    dfs0(1,0);  
    for(int i=1;i<=lg[n];i++)  
        for(int j=1;j<=n-(1<<i)+1;j++)
	        st[i][j]=get_pre(st[i-1][j],st[i-1][j+(1<<(i-1))]);  
}  
int get_lca(int x,int y){  
    if(x==y)return x;  
    x=dfn[x],y=dfn[y];if(x>y)swap(x,y);x++;  
    int i=lg[y-x+1];  
    return get_pre(st[i][x],st[i][y-(1<<i)+1]);  
}
```
#### Tarjan算法
```cpp
const int maxn=5e5+5;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to;}e[maxn<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int fa[maxn];  
int get(int x){return fa[x]==x?x:fa[x]=get(fa[x]);}  
  
int ans[maxn];vector<pii> qry[maxn];  //相当的情况需要提前处理
bool vis[maxn];  
void tarjan(int x,int fu){  
    for(int i=head[x];i;i=e[i].to){  
        int y=e[i].v;if(y==fu)continue;  
        tarjan(y,x);  
        vis[y]=1,fa[y]=x;  
    }  
    for(int i=0;i<qry[x].size();i++){  
        int y=qry[x][i].fi;if(!vis[y])continue;  
        ans[qry[x][i].se]=get(y);  
    }  
}
```
#### 树链剖分求LCA
```cpp
const int maxn=5e5+5;  
  
int head[maxn],tot=1;  
struct ele_e{int v,to;}e[maxn<<1];  
void add(int u,int v){e[++tot]={v,head[u]};head[u]=tot;}  
  
int sz[maxn],son[maxn],fu[maxn],tp[maxn];  
int d[maxn];  
void dfs0(int x){  
    sz[x]=1;  
    for(int i=head[x];i;i=e[i].to){  
        int y=e[i].v;if(y==fu[x])continue;  
        fu[y]=x,d[y]=d[x]+1;dfs0(y);sz[x]+=sz[y];  
        if(sz[son[x]]<sz[y])son[x]=y;  
    }  
}  
void dfs1(int x,int k){  
    tp[x]=k;  
    if(!son[x])return;  
    dfs1(son[x],k);  
    for(int i=head[x];i;i=e[i].to){  
        int y=e[i].v;if(y==fu[x]||y==son[x])continue;  
        dfs1(y,y);  
    }  
}  
  
int get_lca(int x,int y){  
    while(tp[x]!=tp[y]){  
        if(d[tp[x]]<d[tp[y]])swap(x,y);  
        x=fu[tp[x]];  
    }  
    return d[x]<d[y]?x:y;  
}
```
