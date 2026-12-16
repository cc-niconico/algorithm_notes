# CDQ 分治模板

```cpp
const int maxn=1e5+5;  
const int maxm=2e5+5;  
struct ele_rec{int a,b,c,ans,cnt;}rec[maxn];  //卫星数据，cnt用于去重（如果需要）
int n,m,tot,p[maxn],temp[maxn];  //用于分治的指针
bool cmp(int x,int y){return rec[x].a==rec[y].a?  
    (rec[x].b==rec[y].b?rec[x].c<rec[y].c:rec[x].b<rec[y].b):rec[x].a<rec[y].a;}  
int c[maxm];  
void add(int x,int k){for(int i=x;i<=m;i+=i&-i)c[i]+=k;}  
int ask(int x){int res=0;for(int i=x;i;i-=i&-i)res+=c[i];return res;}  
void solve(int l,int r){  
    if(l==r){rec[p[l]].ans+=rec[p[l]].cnt-1;return;}  
    int mid=(l+r)>>1;  
    solve(l,mid);solve(mid+1,r);  
    memcpy(temp+l,p+l,(r-l+1)*sizeof(int));  
    for(int k=l,i=l,j=mid+1;k<=r;k++){  //类似归并排序
        if(j>r||i<=mid&&rec[temp[i]].b<=rec[temp[j]].b)
        p[k]=temp[i],add(rec[p[k]].c,rec[p[k]].cnt),i++;  
        else p[k]=temp[j],rec[p[k]].ans+=ask(rec[p[k]].c),j++;  
    }  
    for(int i=l;i<=mid;i++)add(rec[temp[i]].c,-rec[temp[i]].cnt);  
}
void solve(){  
    for(int i=1;i<=n;i++)p[i]=i,rec[i].cnt=1;  
    sort(p+1,p+1+n,cmp);  
    for(int i=1;i<=n;i++){  //去重，如果需要
        if(rec[p[i]].a==rec[p[i-1]].a&&rec[p[i]].b==rec[p[i-1]].b&&
        rec[p[i]].c==rec[p[i-1]].c)rec[p[tot]].cnt++;  
        else p[++tot]=p[i];  
    }  
    solve(1,tot);  
}
```
