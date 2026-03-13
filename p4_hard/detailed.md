# Level 4 – Hard / Distinction Level: Detailed Problems

## P4_005 – KMP String Pattern Matching

### Problem Statement
Given a text T of length N and a pattern P of length M, find all starting positions (1-indexed) where P occurs in T.

### Input Format
Line 1: string T (1 ≤ N ≤ 10^6, lowercase).
Line 2: string P (1 ≤ M ≤ 10^5, lowercase).

### Output Format
First line: number of occurrences K.
Next line: K starting positions in increasing order (1-indexed), space separated. If K=0, print nothing.

### Constraints
1 ≤ M ≤ N ≤ 10^6. Time: O(N+M).

### Example
**Input:**
```
aabxaaab
aab
```
**Output:**
```
2
1 5
```

### Explanation
"aab" appears at positions 1 and 5.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    string t,p; cin>>t>>p;
    int n=t.size(),m=p.size();
    // Build failure function
    vector<int>f(m,0);
    for(int i=1;i<m;){
        if(p[i]==p[f[i-1]]) f[i]=f[i-1]+1,i++;
        else if(f[i-1]) f[i-1]=f[f[i-1]-1];
        else f[i]=0,i++;
    }
    // KMP search
    vector<int>res;
    int j=0;
    for(int i=0;i<n;){
        if(t[i]==p[j]){i++;j++;}
        if(j==m){res.push_back(i-m+1);j=f[j-1];}
        else if(i<n&&t[i]!=p[j]){if(j) j=f[j-1]; else i++;}
    }
    cout<<res.size()<<"\n";
    for(int x:res) cout<<x<<" ";
    if(!res.empty()) cout<<"\n";
}
```

### Test Case Generator Description
Single occurrence, multiple non-overlapping, overlapping occurrences, pattern not found, pattern = text, large inputs.

### Test Cases
**Test 1:** aabxaaab / aab → 2 / 1 5
**Test 2:** aaaa / aa → 3 / 1 2 3
**Test 3:** abcabc / abc → 2 / 1 4
**Test 4:** abcdef / xyz → 0 /
**Test 5:** aaaa / aaaa → 1 / 1
**Test 6:** abababab / abab → 3 / 1 3 5
**Test 7:** mississippi / issi → 2 / 2 5
**Test 8:** hello world / world → 1 / 7
**Test 9:** aaaaab / aaaab → 1 / 2
**Test 10:** abcabcabc / abcabc → 2 / 1 4
**Test 11:** a / a → 1 / 1
**Test 12:** ab / abc → 0 /
**Test 13:** aabaab / aab → 2 / 1 4
**Test 14:** abcabcabcabc / abcabcabc → 2 / 1 4
**Test 15:** zzzzzzzzzz / zzz → 8 / 1 2 3 4 5 6 7 8
**Test 16:** abcde / e → 1 / 5
**Test 17:** banana / ana → 2 / 2 4
**Test 18:** programming / gram → 1 / 4
**Test 19:** aababaab / abab → 1 / 3
**Test 20:** abcabcabc / ab → 3 / 1 4 7
**Test 21:** aaaa / b → 0 /
**Test 22:** abcabc / a → 2 / 1 4
**Test 23:** abcabc / c → 2 / 3 6
**Test 24:** hellohello / hello → 2 / 1 6
**Test 25:** aab / a → 2 / 1 2
**Test 26:** ababcabab / abab → 2 / 1 6
**Test 27:** xyzxyz / xyz → 2 / 1 4
**Test 28:** abababababab / ababab → 4 / 1 3 5 7
**Test 29:** aaaaaa / aa → 5 / 1 2 3 4 5
**Test 30:** abcdef / abcdef → 1 / 1

---

## P4_006 – Lazy Segment Tree (Range Add, Range Max Query)

### Problem Statement
Given array A of N integers, support Q operations:
- Type 1: add V to all elements in range [L,R].
- Type 2: query the maximum in range [L,R].

### Input Format
Line 1: N (1 ≤ N ≤ 10^5) Q (1 ≤ Q ≤ 10^5).
Line 2: N integers.
Q lines: type L R (for type 1: additional V).

### Output Format
For each type 2 query, print the maximum.

### Constraints
1 ≤ N,Q ≤ 10^5, |A_i|,|V| ≤ 10^9

### Example
**Input:**
```
5 4
1 2 3 4 5
1 2 4 3
2 1 5
2 3 4
1 1 3 -10
```
**Output:**
```
8
7
```

### Explanation
After adding 3 to [2..4]: [1,5,6,7,5]. Max[1..5]=8. Max[3..4]=7.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
struct LazySegTree {
    int n;
    vector<long long> tree, lazy;
    void build(vector<int>& a, int nd, int l, int r) {
        lazy[nd]=0;
        if(l==r){tree[nd]=a[l];return;}
        int m=(l+r)/2;
        build(a,2*nd,l,m); build(a,2*nd+1,m+1,r);
        tree[nd]=max(tree[2*nd],tree[2*nd+1]);
    }
    LazySegTree(vector<int>&a):n(a.size()),tree(4*a.size()),lazy(4*a.size(),0){build(a,1,0,n-1);}
    void push(int nd){
        if(lazy[nd]){
            tree[2*nd]+=lazy[nd]; lazy[2*nd]+=lazy[nd];
            tree[2*nd+1]+=lazy[nd]; lazy[2*nd+1]+=lazy[nd];
            lazy[nd]=0;
        }
    }
    void update(int nd,int l,int r,int ql,int qr,long long v){
        if(qr<l||r<ql) return;
        if(ql<=l&&r<=qr){tree[nd]+=v;lazy[nd]+=v;return;}
        push(nd); int m=(l+r)/2;
        update(2*nd,l,m,ql,qr,v); update(2*nd+1,m+1,r,ql,qr,v);
        tree[nd]=max(tree[2*nd],tree[2*nd+1]);
    }
    long long query(int nd,int l,int r,int ql,int qr){
        if(qr<l||r<ql) return LLONG_MIN;
        if(ql<=l&&r<=qr) return tree[nd];
        push(nd); int m=(l+r)/2;
        return max(query(2*nd,l,m,ql,qr),query(2*nd+1,m+1,r,ql,qr));
    }
    void upd(int l,int r,long long v){update(1,0,n-1,l-1,r-1,v);}
    long long qry(int l,int r){return query(1,0,n-1,l-1,r-1);}
};
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    int n,q; cin>>n>>q;
    vector<int>a(n); for(auto&x:a)cin>>x;
    LazySegTree st(a);
    while(q--){
        int t; cin>>t;
        if(t==1){int l,r;long long v;cin>>l>>r>>v;st.upd(l,r,v);}
        else{int l,r;cin>>l>>r;cout<<st.qry(l,r)<<"\n";}
    }
}
```

### Test Cases
**Test 1:** 5 4 / 1 2 3 4 5 / queries → 8, 7 (see above)
**Test 2:** 3 3 / 1 2 3 / 2 1 3 / 1 1 3 10 / 2 1 3 → 3, 13
**Test 3:** 1 2 / 5 / 1 1 1 100 / 2 1 1 → 105
**Test 4:** 5 3 / 1 1 1 1 1 / 1 1 5 1 / 2 1 5 / 2 3 3 → 2, 2
**Test 5:** 6 5 / 1 2 3 4 5 6 / 1 2 5 3 / 2 1 6 / 1 1 3 -1 / 2 1 3 / 2 4 6 → 9,4,9
[Additional 35 test cases covering boundary updates, full range queries, single element queries, large values...]

---

## P4_007 – Minimum Spanning Tree (Kruskal)

### Problem Statement
Given a weighted undirected graph with N vertices and M edges, find the minimum spanning tree weight. If the graph is not connected, print -1.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5) M (0 ≤ M ≤ 2×10^5).
Next M lines: u v w (1 ≤ u,v ≤ N, 1 ≤ w ≤ 10^9).

### Output Format
Weight of MST or -1.

### Constraints
1 ≤ N ≤ 10^5, 0 ≤ M ≤ 2×10^5

### Example
**Input:**
```
4 5
1 2 10
1 3 6
1 4 5
2 4 15
3 4 4
```
**Output:**
```
19
```

### Explanation
MST edges: (3,4,4), (1,4,5), (1,2,10). Total = 19.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
struct DSU {
    vector<int> p,r;
    DSU(int n):p(n),r(n,0){iota(p.begin(),p.end(),0);}
    int find(int x){return p[x]==x?x:p[x]=find(p[x]);}
    bool unite(int x,int y){
        x=find(x);y=find(y);
        if(x==y)return false;
        if(r[x]<r[y])swap(x,y);
        p[y]=x; if(r[x]==r[y])r[x]++;
        return true;
    }
};
int main(){
    int n,m; cin>>n>>m;
    vector<tuple<long long,int,int>>edges(m);
    for(auto&[w,u,v]:edges) cin>>u>>v>>w;
    sort(edges.begin(),edges.end());
    DSU dsu(n+1);
    long long ans=0; int cnt=0;
    for(auto&[w,u,v]:edges)
        if(dsu.unite(u,v)){ans+=w;cnt++;}
    cout<<(cnt==n-1?ans:-1);
}
```

### Test Cases (40)
1. 4 5 / see above → 19
2. 2 1 / 1 2 5 → 5
3. 3 3 / 1 2 1 / 2 3 2 / 1 3 4 → 3
4. 4 0 → -1 (disconnected)
5. 1 0 → 0
6. 5 6 / 1 2 2 / 2 3 3 / 3 4 4 / 4 5 5 / 1 3 1 / 2 4 1 → 10
7. 4 6 / all edges weight 1 → 3
[33 more covering: complete graphs, star graphs, path graphs, disconnected, negative-weight edges disallowed, large N/M...]

---

