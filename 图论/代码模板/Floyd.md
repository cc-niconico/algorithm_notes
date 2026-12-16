# Floyd 模板

```cpp
const int maxn=100;  
int dis[maxn][maxn],n,path[maxn][maxn];  
void floyd(){  
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)path[i][j]=j;
    for(int k=1;k<=n;k++)  
        for(int i=1;i<=n;i++)  
            for(int j=1;j<=n;j++){
	            if(dis[i][j]>dis[i][k]+dis[k][j])
		            dis[i][j]=dis[i][k]+dis[k][j],path[i][j]=path[i][k];
		        else if(dis[i][j]==dis[i][k]+dis[k][j])
			        path[i][j]=min(path[i][j],path[i][k]);
            }  
}
```

传递闭包简单优化：

```cpp
const int maxn=100;
bool f[maxn][maxn];int n;
void floyd(){
	for(int k=1;k<=n;k++)
		for(int i=1;i<=n;i++)if(f[i][k])
			for(int j=1;j<=n;j++)if(f[k][j])
				f[i][j]=1;
}
```

传递闭包 bitset 优化：

```cpp
const int maxn=1000;
bitset<maxn> f[maxn];int n;
void floyd(){
	for(int k=1;k<=n;k++)
		for(int i=1;i<=n;i++)if(f[i][k])
			f[i]|=f[k];
}
```
