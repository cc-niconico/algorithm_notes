# pollard-rho 模板

```cpp
vector<int> fac;  
ll gcd(ll a,ll b){return !b?a:gcd(b,a%b);}  
ll pollard_rho(ll n){  
    ll c=rand()%(n-1)+1,x=rand()%n;  
    ll y=x,i=1,k=2;  
    while(1){  
        i++;x=((__int128)x*x+c)%n;  
        ll d=gcd(abs(y-x),n);  
        if(d!=1&&d!=n)return d;  
        if(y==x)return n;  
        if(i==k){y=x;k<<=1;}  
    }  
}  
void find_fac(ll n){  
    if(miller_rabin(n)){fac.push_back(n);return;}  
    ll p=n;while(p>=n)p=pollard_rho(n);  
    find_fac(p),find_fac(n/p);  
}
```
