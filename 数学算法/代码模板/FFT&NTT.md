# FFT&NTT 模板

## FFT

```cpp
const int maxn=5e6+5;  
const double pi=acos(-1);  
int bound,N,rev[maxn];  
complex<double> a[maxn];  
void fft(complex<double> x[maxn]){  
    for(int i=0;i<N;i++)if(i>rev[i])swap(x[i],x[rev[i]]);  
    for(int M=1;M<N;M<<=1){  
        complex<double> dw{cos(pi/M),sin(pi/M)};  
        for(int l=0;l<N;l+=M<<1){  
            complex<double> w{1,0};  
            for(int i=l;i<l+M;i++,w*=dw){  
                auto u=x[i]+w*x[i+M],v=x[i]-w*x[i+M];  
                x[i]=u,x[i+M]=v;  
            }  
        }  
    }  
}  
void solve(int n){  
    //预处理    
	bound=0;while((n-1)>>bound)bound++;  
	N=1<<bound;  
    for(int i=1;i<N;i++)rev[i]=rev[i>>1]>>1|(i&1)<<(bound-1);  
    //傅里叶变换    
	fft(a);  
    //逆变换    
	fft(a);  
    reverse(a+1,a+N);  
    for(int i=0;i<n;i++)  
        cout<<(int)(a[i].real()/N+0.5)<<' ';  
}
```

## NTT

```cpp
const int maxn=5e6+5;  
const int mod=998244353,g=3;  
//mod必须为素数(求逆)且mod-1有足够大的2次幂(能整除)，998244353=119*2^23+1  
int bound,N,rev[maxn];  
int a[maxn];  
int ksm(int x,int k){  
    int res=1;  
    while(k){  
        if(k&1)res=(ll)res*x%mod;  
        x=(ll)x*x%mod,k>>=1;  
    }  
    return res;  
}  
void ntt(int x[maxn]){  
    for(int i=0;i<N;i++)if(i>rev[i])swap(x[i],x[rev[i]]);  
    for(int M=1;M<N;M<<=1){  
        int dw=ksm(g,(mod-1)/(M<<1));  
        for(int l=0;l<N;l+=M<<1){  
            ll w=1;  
            for(int i=l;i<l+M;i++,w=w*dw%mod){  
                int u=(x[i]+w*x[i+M])%mod,v=(x[i]-w*x[i+M])%mod;  
                if(v<0)v+=mod;  
                x[i]=u,x[i+M]=v;  
            }  
        }  
    }  
}  
void solve(int n){  
    //预处理  
    bound=0;while((n-1)>>bound)bound++;  
    N=1<<bound;  
    for(int i=1;i<N;i++)rev[i]=rev[i>>1]>>1|(i&1)<<(bound-1);  
    //正变换  
    ntt(a);  
    //逆变换  
    ntt(a);  
    reverse(a+1,a+N);  
    int inv=ksm(N,mod-2);  
    for(int i=0;i<N;i++)a[i]=(ll)a[i]*inv%mod;  
    for(int i=0;i<n;i++)cout<<a[i]<<' ';  
}
```
