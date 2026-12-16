# ST 算法模板

```cpp
const int maxn=1e5+5;  
const int maxlg=20;  
int a[maxn];  
int st[maxlg][maxn],lg[maxn],n;  
int get(int x,int y){return a[x]<=a[y]?x:y;}  
//找到最小值的位置；如果只要最小值，get换成min函数即可
void init(){  
    lg[0]=-1;for(int i=1;i<=n;i++)lg[i]=lg[i>>1]+1;  
    for(int i=1;i<=n;i++)st[0][i]=i;  
    for(int i=1;i<=lg[n];i++)  
        for(int j=1;j<=n-(1<<i)+1;j++)
	        st[i][j]=get(st[i-1][j],st[i-1][j+(1<<(i-1))]);  
}  
int ask(int l,int r){  
    int i=lg[r-l+1];  
    return get(st[i][l],st[i][r-(1<<i)+1]);  
}
```
