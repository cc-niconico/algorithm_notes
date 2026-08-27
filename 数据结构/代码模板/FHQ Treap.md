```cpp
const int maxn=1e6+5;  
struct ele_t{int lc,rc,key,pri,sz;}t[maxn];int tot,root;  
void update(int p){t[p].sz=t[t[p].lc].sz+t[t[p].rc].sz+1;}  
int get_new(int x){t[++tot]={0,0,x,rng(),1};return tot;}  
//按键值分裂
void split(int p,int x,int &L,int &R){  
    if(!p){L=R=0;return;}  
    if(t[p].key<=x){L=p;split(t[p].rc,x,t[p].rc,R);}  
    else {R=p;split(t[p].lc,x,L,t[p].lc);}  
    update(p);  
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
    if(t[L].pri<t[R].pri){t[R].lc=merge(L,t[R].lc);update(R);return R;}  
    else {t[L].rc=merge(t[L].rc,R);update(L);return L;}  
}  
void insert(int x){  
    int L,R;split(root,x,L,R);  
    root=merge(merge(L,get_new(x)),R);  
}  
void remove(int x){  
    int L,R;split(root,x,L,R);  
    int p;split(L,x-1,L,p);  
    p=merge(t[p].lc,t[p].rc);  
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
    if(k==t[t[p].lc].sz+1)return t[p].key;  
    else if(t[t[p].lc].sz>=k)return get_key(t[p].lc,k);  
    else return get_key(t[p].rc,k-1-t[t[p].lc].sz);  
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
    merge(L,R);  
    return res;  
}
```
