# KMP 模板

```cpp
int a[maxn],nxt[maxn];  
void calc_nxt(int num){  
    nxt[0]=-1;  
    for(int i=1,j=-1;i<=num;i++){  
        while(j!=-1&&a[j+1]!=a[i])j=nxt[j];j++;  
        nxt[i]=j;  
    }  
}
```
