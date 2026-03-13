# Level 2 – Intermediate Algorithms: Detailed Problem Set

## P2_001 – Two Sum (Sorted Array) [Already in main file]

## P2_006 – Sliding Window Maximum

### Problem Statement
Given an array of N integers and a window of size K, find the maximum value in each window as it slides from left to right.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5) and K (1 ≤ K ≤ N).
Line 2: N integers (|A_i| ≤ 10^9).

### Output Format
N-K+1 integers (maximums), separated by spaces.

### Constraints
1 ≤ K ≤ N ≤ 10^5, |A_i| ≤ 10^9. Time: O(N).

### Example
**Input:**
```
8 3
1 3 -1 -3 5 3 6 7
```
**Output:**
```
3 3 5 5 6 7
```

### Explanation
Windows: [1,3,-1]→3, [3,-1,-3]→3, [-1,-3,5]→5, [-3,5,3]→5, [5,3,6]→6, [3,6,7]→7.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    int n,k; cin>>n>>k;
    vector<int>a(n); for(auto&x:a)cin>>x;
    deque<int>dq; // stores indices
    for(int i=0;i<n;i++){
        while(!dq.empty()&&dq.front()<i-k+1) dq.pop_front();
        while(!dq.empty()&&a[dq.back()]<=a[i]) dq.pop_back();
        dq.push_back(i);
        if(i>=k-1) cout<<a[dq.front()]<<" 
"[i==n-1];
    }
}
```

### Test Case Generator Description
Random arrays; K=1 (output all), K=N (output max), K=N/2, all same values, sorted ascending/descending.

### Test Cases
**Test 1:**
```
Input: 8 3
1 3 -1 -3 5 3 6 7
Expected: 3 3 5 5 6 7
```
**Test 2:**
```
Input: 5 1
1 2 3 4 5
Expected: 1 2 3 4 5
```
**Test 3:**
```
Input: 5 5
5 4 3 2 1
Expected: 5
```
**Test 4:**
```
Input: 4 2
1 3 2 4
Expected: 3 3 4
```
**Test 5:**
```
Input: 6 3
2 1 5 3 6 4
Expected: 5 5 6 6
```
**Test 6:**
```
Input: 5 2
3 3 3 3 3
Expected: 3 3 3 3
```
**Test 7:**
```
Input: 7 4
1 2 3 4 3 2 1
Expected: 4 4 4 4
```
**Test 8:**
```
Input: 6 2
-1 -2 -3 -4 -5 -6
Expected: -1 -2 -3 -4 -5
```
**Test 9:**
```
Input: 4 3
1 1 1 1
Expected: 1 1
```
**Test 10:**
```
Input: 8 4
2 1 5 3 6 4 8 7
Expected: 5 6 6 8 8
```
**Test 11:**
```
Input: 3 2
10 -10 10
Expected: 10 10
```
**Test 12:**
```
Input: 6 3
1 -1 1 -1 1 -1
Expected: 1 1 1 1
```
**Test 13:**
```
Input: 5 3
100 200 300 200 100
Expected: 300 300 300
```
**Test 14:**
```
Input: 7 2
1 7 3 8 2 9 4
Expected: 7 7 8 8 9 9
```
**Test 15:**
```
Input: 6 4
5 5 5 5 5 5
Expected: 5 5 5
```
**Test 16:**
```
Input: 5 3
-5 -3 -1 -4 -2
Expected: -1 -1 -1
```
**Test 17:**
```
Input: 10 5
3 1 4 1 5 9 2 6 5 3
Expected: 9 9 9 9 9 9
```
**Test 18:**
```
Input: 4 2
1000000000 -1000000000 1000000000 -1000000000
Expected: 1000000000 1000000000 1000000000
```
**Test 19:**
```
Input: 6 3
1 2 3 2 1 0
Expected: 3 3 3 2
```
**Test 20:**
```
Input: 8 3
4 3 5 4 3 5 4 3
Expected: 5 5 5 5 5 5
```
**Test 21:**
```
Input: 9 4
1 2 3 4 5 4 3 2 1
Expected: 4 5 5 5 5 5
```
**Test 22:**
```
Input: 5 4
2 3 4 3 2
Expected: 4 4
```
**Test 23:**
```
Input: 6 2
6 5 4 3 2 1
Expected: 6 5 4 3 2
```
**Test 24:**
```
Input: 7 3
9 8 7 6 5 4 3
Expected: 9 8 7 6 5
```
**Test 25:**
```
Input: 4 4
1 2 3 4
Expected: 4
```

---

## P2_007 – Prefix Sum with 2D Matrix

### Problem Statement
Given an N×M integer matrix, answer Q queries. Each query gives a rectangle (R1,C1) to (R2,C2) and asks for the sum of all elements in that rectangle.

### Input Format
Line 1: N M (1 ≤ N, M ≤ 500).
Next N lines: M integers each (|A[i][j]| ≤ 10^4).
Line N+2: Q (1 ≤ Q ≤ 10^5).
Next Q lines: R1 C1 R2 C2 (1-indexed).

### Output Format
Q lines, each with the rectangle sum.

### Constraints
1 ≤ N, M ≤ 500, 1 ≤ Q ≤ 10^5

### Example
**Input:**
```
3 3
1 2 3
4 5 6
7 8 9
2
1 1 2 2
2 2 3 3
```
**Output:**
```
12
28
```

### Explanation
Rectangle (1,1)-(2,2): 1+2+4+5=12. Rectangle (2,2)-(3,3): 5+6+8+9=28.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    int n,m; cin>>n>>m;
    vector<vector<long long>>pre(n+1,vector<long long>(m+1,0));
    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
        long long x; cin>>x;
        pre[i][j]=x+pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1];
    }
    int q; cin>>q;
    while(q--){
        int r1,c1,r2,c2; cin>>r1>>c1>>r2>>c2;
        cout<<pre[r2][c2]-pre[r1-1][c2]-pre[r2][c1-1]+pre[r1-1][c1-1]<<"\n";
    }
}
```

### Test Case Generator Description
1×1 matrix, full matrix queries, row/column queries, corner queries, large N×M.

### Test Cases
**Test 1:**
```
Input: 3 3
1 2 3
4 5 6
7 8 9
2
1 1 2 2
2 2 3 3
Expected: 12
28
```
**Test 2:**
```
Input: 1 1
42
1
1 1 1 1
Expected: 42
```
**Test 3:**
```
Input: 2 2
1 2
3 4
4
1 1 2 2
1 1 1 1
2 2 2 2
1 2 2 2
Expected: 10
1
4
6
```
**Test 4:**
```
Input: 3 4
1 2 3 4
5 6 7 8
9 10 11 12
3
1 1 3 4
2 2 3 3
1 3 3 4
Expected: 78
34
42
```
**Test 5:**
```
Input: 4 4
0 0 0 0
0 5 5 0
0 5 5 0
0 0 0 0
2
2 2 3 3
1 1 4 4
Expected: 20
20
```
**Test 6:**
```
Input: 2 3
-1 -2 -3
-4 -5 -6
1
1 1 2 3
Expected: -21
```
**Test 7:**
```
Input: 3 3
1 0 1
0 1 0
1 0 1
3
1 1 3 3
1 1 2 2
2 2 3 3
Expected: 5
2
2
```
**Test 8:**
```
Input: 4 4
1 2 3 4
5 6 7 8
9 10 11 12
13 14 15 16
2
1 1 4 4
2 2 4 4
Expected: 136
99
```
**Test 9:**
```
Input: 2 4
100 200 300 400
500 600 700 800
3
1 1 1 4
2 1 2 4
1 1 2 4
Expected: 1000
2600
3600
```
**Test 10:**
```
Input: 3 3
10 10 10
10 10 10
10 10 10
4
1 1 3 3
1 1 1 3
1 1 3 1
2 2 2 2
Expected: 90
30
30
10
```

---

## P2_008 – Count Subarrays with Sum = K

### Problem Statement
Given an array of N integers and a value K, count the number of contiguous subarrays whose sum equals K.

### Input Format
Line 1: N (1 ≤ N ≤ 2×10^5) and K (|K| ≤ 10^9).
Line 2: N integers (|A_i| ≤ 10^4).

### Output Format
Count of subarrays with sum K.

### Constraints
1 ≤ N ≤ 2×10^5, |K|,|A_i| ≤ 10^4

### Example
**Input:**
```
5 2
1 1 1 1 1
```
**Output:**
```
4
```

### Explanation
Subarrays: [1,1] starting at index 1,2,3,4 → four subarrays.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    int n; long long k; cin>>n>>k;
    map<long long,long long>cnt; cnt[0]=1;
    long long prefix=0, ans=0;
    for(int i=0;i<n;i++){
        int x; cin>>x; prefix+=x;
        if(cnt.count(prefix-k)) ans+=cnt[prefix-k];
        cnt[prefix]++;
    }
    cout<<ans;
}
```

### Test Case Generator Description
All zeros with K=0, single element equal to K, negative numbers, K=0 with mixed signs.

### Test Cases
**Test 1:**
```
Input: 5 2
1 1 1 1 1
Expected: 4
```
**Test 2:**
```
Input: 3 3
1 2 3
Expected: 2
```
**Test 3:**
```
Input: 3 0
-1 1 0
Expected: 3
```
**Test 4:**
```
Input: 1 5
5
Expected: 1
```
**Test 5:**
```
Input: 4 4
1 2 3 4
Expected: 2
```
**Test 6:**
```
Input: 5 0
0 0 0 0 0
Expected: 15
```
**Test 7:**
```
Input: 4 -1
-1 -1 1 -1
Expected: 3
```
**Test 8:**
```
Input: 6 3
1 2 1 2 1 2
Expected: 5
```
**Test 9:**
```
Input: 3 6
2 2 2
Expected: 1
```
**Test 10:**
```
Input: 5 5
1 2 3 -1 4
Expected: 3
```
**Test 11:**
```
Input: 4 100
1 2 3 4
Expected: 0
```
**Test 12:**
```
Input: 6 7
3 4 7 2 -3 1
Expected: 4
```
**Test 13:**
```
Input: 5 1
1 0 0 0 1
Expected: 7
```
**Test 14:**
```
Input: 4 2
-2 2 2 -2
Expected: 3
```
**Test 15:**
```
Input: 7 0
1 -1 2 -2 3 -3 0
Expected: 7
```
**Test 16:**
```
Input: 3 6
3 3 3
Expected: 2
```
**Test 17:**
```
Input: 5 10
2 4 6 8 10
Expected: 1
```
**Test 18:**
```
Input: 6 5
1 -1 5 1 -1 5
Expected: 4
```
**Test 19:**
```
Input: 4 3
1 2 3 0
Expected: 3
```
**Test 20:**
```
Input: 5 4
4 0 0 0 4
Expected: 7
```
**Test 21:**
```
Input: 8 6
3 1 2 4 -1 5 1 1
Expected: 5
```
**Test 22:**
```
Input: 3 -3
-3 -3 -3
Expected: 2
```
**Test 23:**
```
Input: 6 3
1 1 1 1 1 1
Expected: 4
```
**Test 24:**
```
Input: 5 5
5 5 5 5 5
Expected: 1
```
**Test 25:**
```
Input: 7 3
1 2 -3 4 -1 3 2
Expected: 5
```
**Test 26:**
```
Input: 4 8
2 2 2 2
Expected: 1
```
**Test 27:**
```
Input: 5 0
1 2 -3 0 1
Expected: 4
```
**Test 28:**
```
Input: 6 1
1 0 1 0 1 0
Expected: 9
```
**Test 29:**
```
Input: 3 100
-1 1 100
Expected: 1
```
**Test 30:**
```
Input: 4 2
0 2 0 2
Expected: 4
```

---

