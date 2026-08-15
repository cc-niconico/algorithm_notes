```cpp
const int maxn=5e6+5;  
const double pi=acos(-1);  
int bound,rev[maxn];  
complex<double> a[maxn];
void fft(complex<double> x[maxn]){  
    for(int i=0;i<bound;i++)if(i>rev[i])swap(x[i],x[rev[i]]);  
    for(int len=1;len<bound;len<<=1){  
        complex<double> dw{cos(pi/len),sin(pi/len)};  
        for(int l=0;l<bound;l+=len<<1){  
            complex<double> w{1,0};  
            for(int i=l;i<l+len;i++,w*=dw){  
                auto u=x[i]+w*x[i+len],v=x[i]-w*x[i+len];  
                x[i]=u,x[i+len]=v;  
            }  
        }  
    }  
}  
void solve(int n){  
    //预处理  
    bound=0;while(n>>bound)bound++;  
    for(int i=1;i<1<<bound;i++)rev[i]=rev[i>>1]>>1|(i&1)<<(bound-1);  
    bound=1<<bound;  
    //傅里叶变换  
    fft(a);  
    //逆变换  
    fft(a);  
    reverse(a+1,a+bound);  
    for(int i=0;i<bound;i++)  
        cout<<(int)(a[i].real()/bound+0.5)<<' ';  
}
```