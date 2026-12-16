# FHQ Treap 模板

```cpp
const int maxn=1e6+5;  
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());  
struct ele_t{int key,pri,sz;}t[maxn];  
int lc[maxn],rc[maxn],tot,root;  
void calc_t(int p){t[p].sz=t[lc[p]].sz+t[rc[p]].sz+1;}  
int nw(int x){t[++tot]={x,(int)rng(),1},lc[tot]=rc[tot]=0;return tot;}  
//按键值分裂  
void split(int p,int x,int &L,int &R){  
    if(!p){L=R=0;return;}  
    if(t[p].key<=x){L=p;split(rc[p],x,rc[p],R);}  
    else {R=p;split(lc[p],x,L,lc[p]);}  
    calc_t(p);  
}  
//按排名分裂  
//void split(int p,int k,int &L,int &R){  
//    if(!p){L=R=0;return;}  
//    if(t[t[p].lc].sz+1<=k){L=p;split(t[p].rc,k-t[t[p].lc].sz-1,t[p].rc,R);}  
//    else {R=p;split(t[p].lc,k,L,t[p].lc);}  
//    update(p);  
//}  
int merge(int L,int R){  
    if(!L||!R)return L+R;  
    if(t[L].pri<t[R].pri){lc[R]=merge(L,lc[R]);calc_t(R);return R;}  
    else {rc[L]=merge(rc[L],R);calc_t(L);return L;}  
}  
void insert(int x){  
    int L,R;split(root,x,L,R);  
    root=merge(merge(L,nw(x)),R);  
}  
void remove(int x){  
    int L,R;split(root,x,L,R);  
    int p;split(L,x-1,L,p);  
    p=merge(lc[p],rc[p]);  
    root=merge(merge(L,p),R);  
}  
int get_rank(int x){  
    int L,R;split(root,x-1,L,R);  
    int res=t[L].sz+1;  
    root=merge(L,R);  
    return res;  
}  
int get_key(int p,int k){  
    //如果需要可以改成返回指向节点的指针，以得到节点的全部信息  
    if(k==t[lc[p]].sz+1)return t[p].key;  
    else if(t[lc[p]].sz>=k)return get_key(lc[p],k);  
    else return get_key(rc[p],k-1-t[lc[p]].sz);  
}  
int get_pre(int x){  
    int L,R;split(root,x-1,L,R);  
    int res=get_key(L,t[L].sz);  
    root=merge(L,R);  
    return res;  
}  
int get_suc(int x){  
    int L,R;split(root,x,L,R);  
    int res=get_key(R,1);  
    root=merge(L,R);  
    return res;  
}
```
