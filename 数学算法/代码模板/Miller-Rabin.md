# Miller-Rabin 模板

```cpp
ll ksm(ll x,ll k,ll p){  
    ll res=1;  
    while(k){  
        if(k&1)res=res*x%p;  
        k>>=1;x=x*x%p;  
    }  
    return res;  
}  
bool miller_rabin(ll n){  
    if(n<2)return 0;  
    if(n==2)return 1;  
    if(!(n%2))return 0;  
    ll u=n-1,t=0;while(!(u&1))u>>=1,t++;  
    for(int i=1;i<=50;i++){  
        ll a=rand()%(n-1)+1;  
        ll x=ksm(a,u,n);  
        for(int j=1;j<=t;j++){  
            ll y=x*x%n;  
            if(y==1&&x!=1&&x!=n-1)return 0;  
            x=y;  
        }  
        if(x!=1)return 0;  
    }  
    return 1;  
}
```
