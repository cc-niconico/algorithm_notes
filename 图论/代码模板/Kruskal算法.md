# Kruskal 算法模板

```cpp
const int maxn=1e5+5;  
const int maxm=5e5+5;  
int n,m;  
int fa[maxn];  
int get(int x){return fa[x]==x?x:fa[x]=get(fa[x]);}  
struct ele_edge{int u,v,w;}edge[maxm];  
bool cmp(ele_edge x,ele_edge y){return x.w<y.w;}  
int kruskal(){  
    for(int i=1;i<=n;i++)fa[i]=i;  
    sort(edge+1,edge+1+n,cmp);  
    int cnt_edge=0,res=0;  
    for(int i=1;i<=m&&cnt_edge<n-1;i++){  
        int x=edge[i].u,y=edge[i].v;  
        x=get(x),y=get(y);  
        if(x==y)continue;  
        fa[x]=y;res+=edge[i].w;cnt_edge++;  
    }  
    if(cnt_edge<n-1)return 1e9;  
    return res;  
}
```
