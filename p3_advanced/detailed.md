# Level 3 – Advanced Algorithmic Thinking: Detailed Problems

## P3_006 – Longest Common Subsequence (Full Detail)
[Already in main file - see P3_005]

## P3_007 – Minimum Edit Distance

### Problem Statement
Given two strings A and B, find the minimum number of operations (insert, delete, or substitute one character) to transform A into B.

### Input Format
Line 1: string A (1 ≤ |A| ≤ 1000, lowercase letters).
Line 2: string B (1 ≤ |B| ≤ 1000, lowercase letters).

### Output Format
Minimum number of operations.

### Constraints
1 ≤ |A|, |B| ≤ 1000

### Example
**Input:**
```
horse
ros
```
**Output:**
```
3
```

### Explanation
horse→rorse (replace h→r), rorse→rose (delete r), rose→ros (delete e). 3 operations.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string a,b; cin>>a>>b;
    int n=a.size(),m=b.size();
    vector<vector<int>>dp(n+1,vector<int>(m+1));
    for(int i=0;i<=n;i++) dp[i][0]=i;
    for(int j=0;j<=m;j++) dp[0][j]=j;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            dp[i][j]=a[i-1]==b[j-1]?dp[i-1][j-1]:
                1+min({dp[i-1][j],dp[i][j-1],dp[i-1][j-1]});
    cout<<dp[n][m];
}
```

### Test Case Generator Description
Equal strings (0), empty one side, one insertion, one deletion, completely different.

### Test Cases
**Test 1:** horse/ros → 3
**Test 2:** kitten/sitting → 3
**Test 3:** abc/abc → 0
**Test 4:** abc/def → 3
**Test 5:** a/b → 1
**Test 6:** ab/ba → 2
**Test 7:** abc/ → 3 (empty B means 3 deletions)
**Test 8:** /abc → 3
**Test 9:** sunday/saturday → 3
**Test 10:** intention/execution → 5
**Test 11:** algorithm/altruistic → 6
**Test 12:** programming/problem → 5
**Test 13:** abcde/ace → 2
**Test 14:** distance/editing → 5
**Test 15:** hello/hallo → 1
**Test 16:** exponential/polynomial → 6
**Test 17:** abcdefghij/jihgfedcba → 9
**Test 18:** aabbcc/bbccdd → 4
**Test 19:** a/aa → 1
**Test 20:** aaaa/a → 3

---

## P3_008 – Maximum Profit with at Most K Transactions

### Problem Statement
Given N stock prices (one per day) and K, find the maximum profit you can make with at most K buy-sell transactions. You must sell before buying again.

### Input Format
Line 1: N (1 ≤ N ≤ 10^4) K (1 ≤ K ≤ 100).
Line 2: N integers (prices, 1 ≤ P_i ≤ 10^4).

### Output Format
Maximum profit.

### Constraints
1 ≤ N ≤ 10^4, 1 ≤ K ≤ 100

### Example
**Input:**
```
6 2
3 2 6 5 0 3
```
**Output:**
```
7
```

### Explanation
Buy at 2, sell at 6 (+4). Buy at 0, sell at 3 (+3). Total = 7.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n,k; cin>>n>>k;
    vector<int>p(n); for(auto&x:p)cin>>x;
    if(k>=n/2){
        int ans=0;
        for(int i=1;i<n;i++) if(p[i]>p[i-1]) ans+=p[i]-p[i-1];
        cout<<ans; return 0;
    }
    // dp[j][i] = max profit using at most j transactions on days 0..i
    vector<vector<int>>dp(k+1,vector<int>(n,0));
    for(int j=1;j<=k;j++){
        int maxSoFar=-p[0];
        for(int i=1;i<n;i++){
            dp[j][i]=max(dp[j][i-1],p[i]+maxSoFar);
            maxSoFar=max(maxSoFar,dp[j-1][i]-p[i]);
        }
    }
    cout<<dp[k][n-1];
}
```

### Test Case Generator Description
K≥N/2 (unlimited transactions), K=1, decreasing prices (0 profit), flat prices.

### Test Cases
**Test 1:** 6 2 / 3 2 6 5 0 3 → 7
**Test 2:** 4 1 / 1 4 2 7 → 6
**Test 3:** 5 2 / 3 3 5 0 0 → 2
**Test 4:** 4 2 / 1 2 4 2 → 3
**Test 5:** 1 1 / 5 → 0
**Test 6:** 5 1 / 5 4 3 2 1 → 0
**Test 7:** 5 2 / 1 2 3 4 5 → 4
**Test 8:** 6 3 / 1 2 4 2 5 7 → 6
**Test 9:** 5 2 / 2 1 4 5 2 → 4
**Test 10:** 4 1 / 2 4 1 7 → 5
**Test 11:** 6 2 / 1 3 1 2 4 8 → 9
**Test 12:** 5 3 / 1 2 3 1 2 → 2
**Test 13:** 3 2 / 1 2 3 → 2
**Test 14:** 5 1 / 1 5 1 5 1 → 4
**Test 15:** 4 2 / 4 3 2 1 → 0
**Test 16:** 6 2 / 1 1 1 1 1 1 → 0
**Test 17:** 4 2 / 1 4 3 6 → 6
**Test 18:** 5 2 / 5 2 7 1 8 → 11
**Test 19:** 6 3 / 1 6 2 7 3 8 → 15
**Test 20:** 4 2 / 2 1 4 5 → 4

---

## P3_009 – Word Break (DP)

### Problem Statement
Given a string S and a dictionary of N words, determine if S can be segmented into one or more dictionary words.

### Input Format
Line 1: string S (1 ≤ |S| ≤ 300, lowercase).
Line 2: N (1 ≤ N ≤ 1000).
Next N lines: dictionary words (each length 1-20, lowercase).

### Output Format
"YES" or "NO".

### Constraints
1 ≤ |S| ≤ 300, 1 ≤ N ≤ 1000

### Example
**Input:**
```
leetcode
2
leet
code
```
**Output:**
```
YES
```

### Explanation
"leetcode" = "leet" + "code".

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    int n; cin>>n;
    set<string>dict;
    for(int i=0;i<n;i++){string w;cin>>w;dict.insert(w);}
    int len=s.size();
    vector<bool>dp(len+1,false);
    dp[0]=true;
    for(int i=1;i<=len;i++)
        for(int j=0;j<i;j++)
            if(dp[j]&&dict.count(s.substr(j,i-j))){dp[i]=true;break;}
    cout<<(dp[len]?"YES":"NO");
}
```

### Test Case Generator Description
Exact one split, multiple splits, no split possible, repeated words, single word in dict.

### Test Cases
**Test 1:** leetcode / {leet,code} → YES
**Test 2:** applepenapple / {apple,pen} → YES
**Test 3:** catsandog / {cats,dog,sand,and,cat} → NO
**Test 4:** a / {a} → YES
**Test 5:** ab / {a,b} → YES
**Test 6:** ab / {a} → NO
**Test 7:** abc / {a,b,c} → YES
**Test 8:** aaaa / {a,aa,aaa} → YES
**Test 9:** hello / {hell,ello,he,llo} → YES
**Test 10:** abcdef / {abc,def} → YES
**Test 11:** abcdef / {ab,cd,ef} → YES
**Test 12:** abcdef / {abc,ef} → NO
**Test 13:** programming / {pro,gram,ming,programming} → YES
**Test 14:** informatics / {info,rm,atics,informatics} → YES
**Test 15:** aaaaaaaaab / {a,aa,aaa,aaaa} → NO
**Test 16:** car / {ca,ar,car} → YES
**Test 17:** sunflower / {sun,flower,sunflower} → YES
**Test 18:** catdog / {cat,dog} → YES
**Test 19:** catdog / {ca,tdog} → YES
**Test 20:** xyz / {x,y,z,xy} → YES

---

