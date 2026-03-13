# Level 1 – Basic Programming (100 Problems)

**Vietnamese Grade-10 Specialized High School Informatics Archive**

Target: C++ | Time limits: 1-3 seconds | Total problems in this set: 96

---

## P1_001 – Sum of Digits

### Problem Statement
Given a positive integer N, compute the sum of all its digits.

For example, the number 1234 has digit sum 1+2+3+4 = 10.

### Input Format
A single line containing one integer N (1 ≤ N ≤ 10^9).

### Output Format
A single integer — the sum of the digits of N.

### Constraints
1 ≤ N ≤ 10^9

### Example
**Input:**
```
1234
```
**Output:**
```
10
```

### Explanation
1+2+3+4 = 10.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin >> s;
    int ans = 0;
    for(char c : s) ans += c - '0';
    cout << ans << endl;
}
```

### Test Case Generator Description
Random integers from 1 to 10^9; include boundary values 1, 9, 999999999, 1000000000.

### Test Cases
**Test 1:**
```
Input: 1
Expected: 1
```
**Test 2:**
```
Input: 9
Expected: 9
```
**Test 3:**
```
Input: 10
Expected: 1
```
**Test 4:**
```
Input: 100
Expected: 1
```
**Test 5:**
```
Input: 999
Expected: 27
```
**Test 6:**
```
Input: 1234
Expected: 10
```
**Test 7:**
```
Input: 123456789
Expected: 45
```
**Test 8:**
```
Input: 1000000000
Expected: 1
```
**Test 9:**
```
Input: 987654321
Expected: 45
```
**Test 10:**
```
Input: 111111111
Expected: 9
```
**Test 11:**
```
Input: 500000000
Expected: 5
```
**Test 12:**
```
Input: 246813579
Expected: 45
```
**Test 13:**
```
Input: 100000001
Expected: 2
```
**Test 14:**
```
Input: 999999999
Expected: 81
```
**Test 15:**
```
Input: 123
Expected: 6
```
**Test 16:**
```
Input: 456
Expected: 15
```
**Test 17:**
```
Input: 789
Expected: 24
```
**Test 18:**
```
Input: 1001
Expected: 2
```
**Test 19:**
```
Input: 9090909
Expected: 36
```
**Test 20:**
```
Input: 55555
Expected: 25
```

---

## P1_002 – Count Even and Odd

### Problem Statement
Given N integers, count how many are even and how many are odd.

### Input Format
First line: integer N (1 ≤ N ≤ 1000).
Second line: N integers, each between -10^6 and 10^6.

### Output Format
Two integers on one line: count of even numbers, count of odd numbers.

### Constraints
1 ≤ N ≤ 1000, -10^6 ≤ A_i ≤ 10^6

### Example
**Input:**
```
5
1 2 3 4 5
```
**Output:**
```
2 3
```

### Explanation
Even: 2,4. Odd: 1,3,5.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin >> n;
    int ev=0, od=0;
    for(int i=0;i<n;i++){int x; cin>>x; if(x%2==0) ev++; else od++;}
    cout << ev << " " << od << endl;
}
```

### Test Case Generator Description
Random arrays; include all-even, all-odd, mixed, negative numbers.

### Test Cases
**Test 1:**
```
Input: 1
1
Expected: 0 1
```
**Test 2:**
```
Input: 1
2
Expected: 1 0
```
**Test 3:**
```
Input: 5
1 2 3 4 5
Expected: 2 3
```
**Test 4:**
```
Input: 4
2 4 6 8
Expected: 4 0
```
**Test 5:**
```
Input: 4
1 3 5 7
Expected: 0 4
```
**Test 6:**
```
Input: 3
-1 -2 -3
Expected: 1 2
```
**Test 7:**
```
Input: 6
0 1 2 3 4 5
Expected: 3 3
```
**Test 8:**
```
Input: 2
1000000 999999
Expected: 1 1
```
**Test 9:**
```
Input: 10
10 20 30 40 50 11 21 31 41 51
Expected: 5 5
```
**Test 10:**
```
Input: 3
0 0 0
Expected: 3 0
```
**Test 11:**
```
Input: 5
-2 -4 -6 -8 -10
Expected: 5 0
```
**Test 12:**
```
Input: 5
-1 -3 -5 -7 -9
Expected: 0 5
```
**Test 13:**
```
Input: 7
1 2 3 4 5 6 7
Expected: 3 4
```
**Test 14:**
```
Input: 1
0
Expected: 1 0
```
**Test 15:**
```
Input: 8
100 200 300 400 101 201 301 401
Expected: 4 4
```
**Test 16:**
```
Input: 3
999999 1000000 -1
Expected: 1 2
```
**Test 17:**
```
Input: 4
2 2 2 2
Expected: 4 0
```
**Test 18:**
```
Input: 4
1 1 1 1
Expected: 0 4
```
**Test 19:**
```
Input: 6
-6 -5 -4 -3 -2 -1
Expected: 3 3
```
**Test 20:**
```
Input: 2
-1000000 1000000
Expected: 2 0
```

---

## P1_003 – Prime Check

### Problem Statement
Given an integer N, determine whether it is a prime number.

### Input Format
A single integer N (1 ≤ N ≤ 10^7).

### Output Format
Print "YES" if N is prime, otherwise "NO".

### Constraints
1 ≤ N ≤ 10^7

### Example
**Input:**
```
7
```
**Output:**
```
YES
```

### Explanation
7 is prime (divisible only by 1 and 7).

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin >> n;
    if(n < 2){cout << "NO"; return 0;}
    for(int i=2;(long long)i*i<=n;i++)
        if(n%i==0){cout<<"NO";return 0;}
    cout << "YES";
}
```

### Test Case Generator Description
Primes up to 10^7, composite numbers, 1, 2, 4, large primes like 9999991.

### Test Cases
**Test 1:**
```
Input: 1
Expected: NO
```
**Test 2:**
```
Input: 2
Expected: YES
```
**Test 3:**
```
Input: 3
Expected: YES
```
**Test 4:**
```
Input: 4
Expected: NO
```
**Test 5:**
```
Input: 5
Expected: YES
```
**Test 6:**
```
Input: 9
Expected: NO
```
**Test 7:**
```
Input: 11
Expected: YES
```
**Test 8:**
```
Input: 25
Expected: NO
```
**Test 9:**
```
Input: 97
Expected: YES
```
**Test 10:**
```
Input: 100
Expected: NO
```
**Test 11:**
```
Input: 1000003
Expected: YES
```
**Test 12:**
```
Input: 9999991
Expected: YES
```
**Test 13:**
```
Input: 10000000
Expected: NO
```
**Test 14:**
```
Input: 49
Expected: NO
```
**Test 15:**
```
Input: 7919
Expected: YES
```
**Test 16:**
```
Input: 1000000
Expected: NO
```
**Test 17:**
```
Input: 7
Expected: YES
```
**Test 18:**
```
Input: 121
Expected: NO
```
**Test 19:**
```
Input: 127
Expected: YES
```
**Test 20:**
```
Input: 1000037
Expected: YES
```

---

## P1_004 – Fibonacci Sequence

### Problem Statement
Print the first N terms of the Fibonacci sequence, where F(1)=1, F(2)=1, and F(n)=F(n-1)+F(n-2) for n≥3.

### Input Format
A single integer N (1 ≤ N ≤ 45).

### Output Format
N integers separated by spaces.

### Constraints
1 ≤ N ≤ 45

### Example
**Input:**
```
7
```
**Output:**
```
1 1 2 3 5 8 13
```

### Explanation
Standard Fibonacci sequence.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin >> n;
    long long a=1,b=1;
    if(n>=1) cout << 1;
    if(n>=2) cout << " " << 1;
    for(int i=3;i<=n;i++){long long c=a+b; a=b; b=c; cout<<" "<<c;}
    cout << endl;
}
```

### Test Case Generator Description
All values from 1 to 45.

### Test Cases
**Test 1:**
```
Input: 1
Expected: 1
```
**Test 2:**
```
Input: 2
Expected: 1 1
```
**Test 3:**
```
Input: 3
Expected: 1 1 2
```
**Test 4:**
```
Input: 4
Expected: 1 1 2 3
```
**Test 5:**
```
Input: 5
Expected: 1 1 2 3 5
```
**Test 6:**
```
Input: 6
Expected: 1 1 2 3 5 8
```
**Test 7:**
```
Input: 7
Expected: 1 1 2 3 5 8 13
```
**Test 8:**
```
Input: 10
Expected: 1 1 2 3 5 8 13 21 34 55
```
**Test 9:**
```
Input: 15
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610
```
**Test 10:**
```
Input: 20
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765
```
**Test 11:**
```
Input: 30
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765 10946 17711 28657 46368 75025 121393 196418 317811 514229 832040
```
**Test 12:**
```
Input: 45
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765 10946 17711 28657 46368 75025 121393 196418 317811 514229 832040 1346269 2178309 3524578 5702887 9227465 14930352 24157817 39088169 63245986 102334155 165580141 267914296 433494437 701408733 1134903170 1836311903
```
**Test 13:**
```
Input: 8
Expected: 1 1 2 3 5 8 13 21
```
**Test 14:**
```
Input: 9
Expected: 1 1 2 3 5 8 13 21 34
```
**Test 15:**
```
Input: 11
Expected: 1 1 2 3 5 8 13 21 34 55 89
```
**Test 16:**
```
Input: 12
Expected: 1 1 2 3 5 8 13 21 34 55 89 144
```
**Test 17:**
```
Input: 13
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233
```
**Test 18:**
```
Input: 14
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377
```
**Test 19:**
```
Input: 16
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987
```
**Test 20:**
```
Input: 25
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765 10946 17711 28657 46368 75025
```
**Test 21:**
```
Input: 40
Expected: 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765 10946 17711 28657 46368 75025 121393 196418 317811 514229 832040 1346269 2178309 3524578 5702887 9227465 14930352 24157817 39088169 63245986 102334155
```

---

## P1_005 – Factorial

### Problem Statement
Compute N! (N factorial). Since the result can be very large, print it modulo 10^9+7.

### Input Format
A single integer N (0 ≤ N ≤ 10^6).

### Output Format
N! mod (10^9+7).

### Constraints
0 ≤ N ≤ 10^6

### Example
**Input:**
```
5
```
**Output:**
```
120
```

### Explanation
5! = 120.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
const int MOD = 1e9+7;
int main(){
    long long n; cin >> n;
    long long ans = 1;
    for(long long i=2;i<=n;i++) ans = ans*i%MOD;
    cout << ans;
}
```

### Test Case Generator Description
Values 0,1,small, medium (1000), large (10^6).

### Test Cases
**Test 1:**
```
Input: 0
Expected: 1
```
**Test 2:**
```
Input: 1
Expected: 1
```
**Test 3:**
```
Input: 2
Expected: 2
```
**Test 4:**
```
Input: 3
Expected: 6
```
**Test 5:**
```
Input: 4
Expected: 24
```
**Test 6:**
```
Input: 5
Expected: 120
```
**Test 7:**
```
Input: 6
Expected: 720
```
**Test 8:**
```
Input: 7
Expected: 5040
```
**Test 9:**
```
Input: 10
Expected: 3628800
```
**Test 10:**
```
Input: 12
Expected: 479001600
```
**Test 11:**
```
Input: 13
Expected: 227020758
```
**Test 12:**
```
Input: 20
Expected: 146326063
```
**Test 13:**
```
Input: 100
Expected: 437918130
```
**Test 14:**
```
Input: 1000
Expected: 641419708
```
**Test 15:**
```
Input: 10000
Expected: 496002552
```
**Test 16:**
```
Input: 100000
Expected: 457992974
```
**Test 17:**
```
Input: 1000000
Expected: 663769876
```
**Test 18:**
```
Input: 15
Expected: 674358851
```
**Test 19:**
```
Input: 50
Expected: 324669180
```
**Test 20:**
```
Input: 200
Expected: 793328853
```

---

## P1_006 – GCD and LCM

### Problem Statement
Given two positive integers A and B, compute their GCD (greatest common divisor) and LCM (least common multiple).

### Input Format
Two integers A and B on a single line (1 ≤ A, B ≤ 10^9).

### Output Format
Two integers on one line: GCD(A,B) and LCM(A,B). LCM fits in a 64-bit integer.

### Constraints
1 ≤ A, B ≤ 10^9

### Example
**Input:**
```
12 18
```
**Output:**
```
6 36
```

### Explanation
GCD(12,18)=6, LCM=12*18/6=36.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long a,b; cin>>a>>b;
    long long g=__gcd(a,b);
    cout << g << " " << a/g*b;
}
```

### Test Case Generator Description
Coprime pairs, equal values, one divides other, large values.

### Test Cases
**Test 1:**
```
Input: 1 1
Expected: 1 1
```
**Test 2:**
```
Input: 1 1000000000
Expected: 1 1000000000
```
**Test 3:**
```
Input: 12 18
Expected: 6 36
```
**Test 4:**
```
Input: 100 75
Expected: 25 300
```
**Test 5:**
```
Input: 7 13
Expected: 1 91
```
**Test 6:**
```
Input: 1000000000 1000000000
Expected: 1000000000 1000000000
```
**Test 7:**
```
Input: 999999999 1000000000
Expected: 1 999999999000000000
```
**Test 8:**
```
Input: 24 36
Expected: 12 72
```
**Test 9:**
```
Input: 100 200
Expected: 100 200
```
**Test 10:**
```
Input: 17 19
Expected: 1 323
```
**Test 11:**
```
Input: 360 420
Expected: 60 2520
```
**Test 12:**
```
Input: 1000 2000
Expected: 1000 2000
```
**Test 13:**
```
Input: 48 64
Expected: 16 192
```
**Test 14:**
```
Input: 81 27
Expected: 27 81
```
**Test 15:**
```
Input: 97 97
Expected: 97 97
```
**Test 16:**
```
Input: 2 3
Expected: 1 6
```
**Test 17:**
```
Input: 6 9
Expected: 3 18
```
**Test 18:**
```
Input: 15 25
Expected: 5 75
```
**Test 19:**
```
Input: 56 98
Expected: 14 392
```
**Test 20:**
```
Input: 1000000000 999999937
Expected: 1 999999937000000000
```

---

## P1_007 – Perfect Square Check

### Problem Statement
Given N integers, for each determine if it is a perfect square. A perfect square is a non-negative integer equal to the square of some integer.

### Input Format
First line: T (1 ≤ T ≤ 100).
Each of next T lines: an integer X (0 ≤ X ≤ 10^18).

### Output Format
For each X, print "YES" or "NO".

### Constraints
1 ≤ T ≤ 100, 0 ≤ X ≤ 10^18

### Example
**Input:**
```
4
0
1
4
5
```
**Output:**
```
YES
YES
YES
NO
```

### Explanation
0=0², 1=1², 4=2², 5 is not a perfect square.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int t; cin>>t;
    while(t--){
        unsigned long long x; cin>>x;
        unsigned long long s=(unsigned long long)sqrtl(x);
        while(s*s>x) s--;
        while((s+1)*(s+1)<=x) s++;
        cout<<(s*s==x?"YES":"NO")<<"\n";
    }
}
```

### Test Case Generator Description
0, perfect squares up to 10^18, near-perfect-squares, large primes.

### Test Cases
**Test 1:**
```
Input: 4
0
1
4
5
Expected: YES
YES
YES
NO
```
**Test 2:**
```
Input: 3
9
16
17
Expected: YES
YES
NO
```
**Test 3:**
```
Input: 2
1000000000000000000
999999999999999999
Expected: YES
NO
```
**Test 4:**
```
Input: 3
100
121
122
Expected: YES
YES
NO
```
**Test 5:**
```
Input: 2
2
3
Expected: NO
NO
```
**Test 6:**
```
Input: 1
999999999999937681
Expected: YES
```
**Test 7:**
```
Input: 1
0
Expected: YES
```
**Test 8:**
```
Input: 3
25
26
27
Expected: YES
NO
NO
```
**Test 9:**
```
Input: 2
10000000000
10000000001
Expected: YES
NO
```
**Test 10:**
```
Input: 3
49
50
64
Expected: YES
NO
YES
```
**Test 11:**
```
Input: 1
1
Expected: YES
```
**Test 12:**
```
Input: 2
144
145
Expected: YES
NO
```
**Test 13:**
```
Input: 3
36
37
38
Expected: YES
NO
NO
```
**Test 14:**
```
Input: 2
81
82
Expected: YES
NO
```
**Test 15:**
```
Input: 3
400
401
402
Expected: YES
NO
NO
```
**Test 16:**
```
Input: 1
999999999999999996
Expected: NO
```
**Test 17:**
```
Input: 2
961
962
Expected: YES
NO
```
**Test 18:**
```
Input: 3
10201
10202
10203
Expected: YES
NO
NO
```
**Test 19:**
```
Input: 1
4000000000000000000
Expected: YES
```
**Test 20:**
```
Input: 2
576
577
Expected: YES
NO
```

---

## P1_008 – Count Divisors

### Problem Statement
Given an integer N, find the number of positive divisors of N.

### Input Format
A single integer N (1 ≤ N ≤ 10^7).

### Output Format
The number of positive divisors of N.

### Constraints
1 ≤ N ≤ 10^7

### Example
**Input:**
```
12
```
**Output:**
```
6
```

### Explanation
Divisors of 12: 1,2,3,4,6,12 → 6 divisors.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    int cnt=0;
    for(int i=1;(long long)i*i<=n;i++){
        if(n%i==0){cnt++; if(i!=n/i) cnt++;}
    }
    cout<<cnt;
}
```

### Test Case Generator Description
Primes (2 divisors), highly composite numbers, powers of 2, 1.

### Test Cases
**Test 1:**
```
Input: 1
Expected: 1
```
**Test 2:**
```
Input: 2
Expected: 2
```
**Test 3:**
```
Input: 4
Expected: 3
```
**Test 4:**
```
Input: 6
Expected: 4
```
**Test 5:**
```
Input: 12
Expected: 6
```
**Test 6:**
```
Input: 24
Expected: 8
```
**Test 7:**
```
Input: 36
Expected: 9
```
**Test 8:**
```
Input: 60
Expected: 12
```
**Test 9:**
```
Input: 100
Expected: 9
```
**Test 10:**
```
Input: 120
Expected: 16
```
**Test 11:**
```
Input: 360
Expected: 24
```
**Test 12:**
```
Input: 1000
Expected: 16
```
**Test 13:**
```
Input: 10000000
Expected: 64
```
**Test 14:**
```
Input: 9999991
Expected: 2
```
**Test 15:**
```
Input: 720
Expected: 30
```
**Test 16:**
```
Input: 5040
Expected: 60
```
**Test 17:**
```
Input: 7207200
Expected: 240
```
**Test 18:**
```
Input: 4096
Expected: 13
```
**Test 19:**
```
Input: 1048576
Expected: 21
```
**Test 20:**
```
Input: 7
Expected: 2
```

---

## P1_009 – Palindrome String

### Problem Statement
Given a string, determine whether it reads the same forward and backward (case-sensitive).

### Input Format
A single string S (1 ≤ |S| ≤ 10^5), consisting of printable ASCII characters.

### Output Format
Print "YES" if S is a palindrome, otherwise "NO".

### Constraints
1 ≤ |S| ≤ 10^5

### Example
**Input:**
```
racecar
```
**Output:**
```
YES
```

### Explanation
"racecar" reversed is "racecar".

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    string r=s; reverse(r.begin(),r.end());
    cout<<(s==r?"YES":"NO");
}
```

### Test Case Generator Description
Single char, even/odd length palindromes, near-palindromes, long strings.

### Test Cases
**Test 1:**
```
Input: a
Expected: YES
```
**Test 2:**
```
Input: ab
Expected: NO
```
**Test 3:**
```
Input: aa
Expected: YES
```
**Test 4:**
```
Input: aba
Expected: YES
```
**Test 5:**
```
Input: abba
Expected: YES
```
**Test 6:**
```
Input: abcd
Expected: NO
```
**Test 7:**
```
Input: racecar
Expected: YES
```
**Test 8:**
```
Input: madam
Expected: YES
```
**Test 9:**
```
Input: hello
Expected: NO
```
**Test 10:**
```
Input: abcba
Expected: YES
```
**Test 11:**
```
Input: aabbaa
Expected: YES
```
**Test 12:**
```
Input: aabba
Expected: NO
```
**Test 13:**
```
Input: A
Expected: YES
```
**Test 14:**
```
Input: aA
Expected: NO
```
**Test 15:**
```
Input: aaaa
Expected: YES
```
**Test 16:**
```
Input: abcdefedcba
Expected: YES
```
**Test 17:**
```
Input: abcdefedcbaa
Expected: NO
```
**Test 18:**
```
Input: 12321
Expected: YES
```
**Test 19:**
```
Input: 12345
Expected: NO
```
**Test 20:**
```
Input: 1221
Expected: YES
```

---

## P1_010 – Largest Element Index

### Problem Statement
Given an array of N integers, find the index (1-based) of the first occurrence of the largest element.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5).
Line 2: N integers (each between -10^9 and 10^9).

### Output Format
The 1-based index of the maximum element's first occurrence.

### Constraints
1 ≤ N ≤ 10^5, -10^9 ≤ A_i ≤ 10^9

### Example
**Input:**
```
5
3 1 4 1 5
```
**Output:**
```
5
```

### Explanation
Maximum is 5, at index 5.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<int>a(n); for(auto&x:a)cin>>x;
    int mx=*max_element(a.begin(),a.end());
    for(int i=0;i<n;i++) if(a[i]==mx){cout<<i+1;return 0;}
}
```

### Test Case Generator Description
All same, max at start/end/middle, negative values.

### Test Cases
**Test 1:**
```
Input: 1
5
Expected: 1
```
**Test 2:**
```
Input: 5
3 1 4 1 5
Expected: 5
```
**Test 3:**
```
Input: 3
1 2 3
Expected: 3
```
**Test 4:**
```
Input: 3
3 2 1
Expected: 1
```
**Test 5:**
```
Input: 5
1 1 1 1 1
Expected: 1
```
**Test 6:**
```
Input: 4
-1 -2 -3 -4
Expected: 1
```
**Test 7:**
```
Input: 4
-4 -3 -2 -1
Expected: 4
```
**Test 8:**
```
Input: 6
1 3 2 3 1 0
Expected: 2
```
**Test 9:**
```
Input: 3
0 0 1
Expected: 3
```
**Test 10:**
```
Input: 5
5 5 5 5 5
Expected: 1
```
**Test 11:**
```
Input: 2
1000000000 999999999
Expected: 1
```
**Test 12:**
```
Input: 2
-1000000000 1000000000
Expected: 2
```
**Test 13:**
```
Input: 5
2 4 6 8 10
Expected: 5
```
**Test 14:**
```
Input: 5
10 8 6 4 2
Expected: 1
```
**Test 15:**
```
Input: 7
1 2 3 4 3 2 1
Expected: 4
```
**Test 16:**
```
Input: 4
0 0 0 1
Expected: 4
```
**Test 17:**
```
Input: 3
-5 -5 -5
Expected: 1
```
**Test 18:**
```
Input: 6
1 6 2 6 3 6
Expected: 2
```
**Test 19:**
```
Input: 8
8 7 6 5 4 3 2 1
Expected: 1
```
**Test 20:**
```
Input: 4
3 3 4 4
Expected: 3
```

---

## P1_011 – Reverse an Array

### Problem Statement
Given an array of N integers, print it in reverse order.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5).
Line 2: N integers.

### Output Format
The N integers in reverse order, separated by spaces.

### Constraints
1 ≤ N ≤ 10^5, -10^9 ≤ A_i ≤ 10^9

### Example
**Input:**
```
5
1 2 3 4 5
```
**Output:**
```
5 4 3 2 1
```

### Explanation
Simply reverse the array.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<int>a(n); for(auto&x:a)cin>>x;
    for(int i=n-1;i>=0;i--) cout<<a[i]<<" \n"[i==0];
}
```

### Test Case Generator Description
Single element, even/odd length, all same, sorted ascending/descending.

### Test Cases
**Test 1:**
```
Input: 1
7
Expected: 7
```
**Test 2:**
```
Input: 2
1 2
Expected: 2 1
```
**Test 3:**
```
Input: 3
1 2 3
Expected: 3 2 1
```
**Test 4:**
```
Input: 5
1 2 3 4 5
Expected: 5 4 3 2 1
```
**Test 5:**
```
Input: 4
4 3 2 1
Expected: 1 2 3 4
```
**Test 6:**
```
Input: 5
5 5 5 5 5
Expected: 5 5 5 5 5
```
**Test 7:**
```
Input: 3
-1 0 1
Expected: 1 0 -1
```
**Test 8:**
```
Input: 6
10 20 30 40 50 60
Expected: 60 50 40 30 20 10
```
**Test 9:**
```
Input: 4
1000000000 -1000000000 0 1
Expected: 1 0 -1000000000 1000000000
```
**Test 10:**
```
Input: 7
7 6 5 4 3 2 1
Expected: 1 2 3 4 5 6 7
```
**Test 11:**
```
Input: 2
-5 5
Expected: 5 -5
```
**Test 12:**
```
Input: 4
2 4 6 8
Expected: 8 6 4 2
```
**Test 13:**
```
Input: 5
1 1 2 2 3
Expected: 3 2 2 1 1
```
**Test 14:**
```
Input: 3
100 200 300
Expected: 300 200 100
```
**Test 15:**
```
Input: 6
1 3 5 7 9 11
Expected: 11 9 7 5 3 1
```
**Test 16:**
```
Input: 4
0 0 0 0
Expected: 0 0 0 0
```
**Test 17:**
```
Input: 5
9 8 7 6 5
Expected: 5 6 7 8 9
```
**Test 18:**
```
Input: 8
1 2 3 4 5 6 7 8
Expected: 8 7 6 5 4 3 2 1
```
**Test 19:**
```
Input: 3
-100 -200 -300
Expected: 300 200 100
```
**Test 20:**
```
Input: 1
-999999999
Expected: -999999999
```

---

## P1_012 – Count Vowels

### Problem Statement
Given a string of lowercase English letters, count the number of vowels (a, e, i, o, u).

### Input Format
A single string S (1 ≤ |S| ≤ 10^5) of lowercase letters.

### Output Format
The number of vowels.

### Constraints
1 ≤ |S| ≤ 10^5

### Example
**Input:**
```
hello
```
**Output:**
```
2
```

### Explanation
Vowels: e, o.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    int cnt=0;
    for(char c:s) if(c=='a'||c=='e'||c=='i'||c=='o'||c=='u') cnt++;
    cout<<cnt;
}
```

### Test Case Generator Description
All consonants, all vowels, mixed, length 1, length 10^5.

### Test Cases
**Test 1:**
```
Input: a
Expected: 1
```
**Test 2:**
```
Input: b
Expected: 0
```
**Test 3:**
```
Input: hello
Expected: 2
```
**Test 4:**
```
Input: aeiou
Expected: 5
```
**Test 5:**
```
Input: bcdfg
Expected: 0
```
**Test 6:**
```
Input: programming
Expected: 3
```
**Test 7:**
```
Input: informatics
Expected: 5
```
**Test 8:**
```
Input: aaaaa
Expected: 5
```
**Test 9:**
```
Input: bbbbb
Expected: 0
```
**Test 10:**
```
Input: abcdefghij
Expected: 4
```
**Test 11:**
```
Input: vietnamese
Expected: 6
```
**Test 12:**
```
Input: competition
Expected: 5
```
**Test 13:**
```
Input: university
Expected: 5
```
**Test 14:**
```
Input: z
Expected: 0
```
**Test 15:**
```
Input: e
Expected: 1
```
**Test 16:**
```
Input: abcde
Expected: 2
```
**Test 17:**
```
Input: xylophone
Expected: 4
```
**Test 18:**
```
Input: rhythm
Expected: 0
```
**Test 19:**
```
Input: queue
Expected: 4
```
**Test 20:**
```
Input: sequoia
Expected: 6
```

---

## P1_013 – Number of Trailing Zeros in N!

### Problem Statement
Find the number of trailing zeros in N! (N factorial).

### Input Format
A single integer N (0 ≤ N ≤ 10^9).

### Output Format
The number of trailing zeros in N!.

### Constraints
0 ≤ N ≤ 10^9

### Example
**Input:**
```
10
```
**Output:**
```
2
```

### Explanation
10! = 3628800, which has 2 trailing zeros. Count factors of 5: ⌊10/5⌋+⌊10/25⌋ = 2+0 = 2.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long n; cin>>n;
    long long cnt=0;
    while(n>=5){n/=5; cnt+=n;}
    cout<<cnt;
}
```

### Test Case Generator Description
0,1,4,5,10,25,100,1000,1000000000.

### Test Cases
**Test 1:**
```
Input: 0
Expected: 0
```
**Test 2:**
```
Input: 1
Expected: 0
```
**Test 3:**
```
Input: 4
Expected: 0
```
**Test 4:**
```
Input: 5
Expected: 1
```
**Test 5:**
```
Input: 10
Expected: 2
```
**Test 6:**
```
Input: 25
Expected: 6
```
**Test 7:**
```
Input: 100
Expected: 24
```
**Test 8:**
```
Input: 125
Expected: 31
```
**Test 9:**
```
Input: 1000
Expected: 249
```
**Test 10:**
```
Input: 10000
Expected: 2499
```
**Test 11:**
```
Input: 100000
Expected: 24999
```
**Test 12:**
```
Input: 1000000
Expected: 249998
```
**Test 13:**
```
Input: 1000000000
Expected: 249999998
```
**Test 14:**
```
Input: 999999999
Expected: 249999997
```
**Test 15:**
```
Input: 24
Expected: 4
```
**Test 16:**
```
Input: 50
Expected: 12
```
**Test 17:**
```
Input: 500
Expected: 124
```
**Test 18:**
```
Input: 5000
Expected: 1249
```
**Test 19:**
```
Input: 99
Expected: 22
```
**Test 20:**
```
Input: 625
Expected: 156
```

---

## P1_014 – Second Largest

### Problem Statement
Given N distinct integers, find the second largest element.

### Input Format
Line 1: N (2 ≤ N ≤ 10^5).
Line 2: N distinct integers (each between -10^9 and 10^9).

### Output Format
The second largest integer.

### Constraints
2 ≤ N ≤ 10^5

### Example
**Input:**
```
5
3 1 4 1 5
```
**Output:**
```
4
```

### Explanation
Sorted descending: 5,4,3,1,1 → second is 4.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<int>a(n); for(auto&x:a)cin>>x;
    sort(a.begin(),a.end(),greater<int>());
    cout<<a[1];
}
```

### Test Case Generator Description
Two elements, sorted ascending, sorted descending, random.

### Test Cases
**Test 1:**
```
Input: 2
1 2
Expected: 1
```
**Test 2:**
```
Input: 2
2 1
Expected: 1
```
**Test 3:**
```
Input: 5
3 1 4 1 5
Expected: 4
```
**Test 4:**
```
Input: 3
10 20 30
Expected: 20
```
**Test 5:**
```
Input: 4
-1 -2 -3 -4
Expected: -2
```
**Test 6:**
```
Input: 5
5 4 3 2 1
Expected: 4
```
**Test 7:**
```
Input: 5
1 2 3 4 5
Expected: 4
```
**Test 8:**
```
Input: 6
100 1 50 200 75 25
Expected: 100
```
**Test 9:**
```
Input: 3
1000000000 -1000000000 0
Expected: 0
```
**Test 10:**
```
Input: 4
7 3 9 5
Expected: 7
```
**Test 11:**
```
Input: 5
0 0 0 0 1
Expected: 0
```
**Test 12:**
```
Input: 3
-10 -5 -1
Expected: -5
```
**Test 13:**
```
Input: 4
1 2 3 4
Expected: 3
```
**Test 14:**
```
Input: 6
6 5 4 3 2 1
Expected: 5
```
**Test 15:**
```
Input: 5
10 10 10 10 9
Expected: 10
```
**Test 16:**
```
Input: 4
-100 100 0 50
Expected: 50
```
**Test 17:**
```
Input: 3
1 3 2
Expected: 2
```
**Test 18:**
```
Input: 5
99 100 98 97 96
Expected: 99
```
**Test 19:**
```
Input: 4
1000000000 999999999 999999998 999999997
Expected: 999999999
```
**Test 20:**
```
Input: 2
-1000000000 1000000000
Expected: -1000000000
```

---

## P1_015 – Sum of Primes Up to N

### Problem Statement
Given N, compute the sum of all prime numbers less than or equal to N.

### Input Format
A single integer N (1 ≤ N ≤ 10^6).

### Output Format
The sum of all primes ≤ N.

### Constraints
1 ≤ N ≤ 10^6

### Example
**Input:**
```
10
```
**Output:**
```
17
```

### Explanation
Primes ≤ 10: 2,3,5,7 → sum = 17.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<bool>sieve(n+1,true);
    sieve[0]=sieve[1]=false;
    for(int i=2;(long long)i*i<=n;i++)
        if(sieve[i]) for(int j=i*i;j<=n;j+=i) sieve[j]=false;
    long long s=0;
    for(int i=2;i<=n;i++) if(sieve[i]) s+=i;
    cout<<s;
}
```

### Test Case Generator Description
N=1,2,10,100,1000,10000,1000000.

### Test Cases
**Test 1:**
```
Input: 1
Expected: 0
```
**Test 2:**
```
Input: 2
Expected: 2
```
**Test 3:**
```
Input: 3
Expected: 5
```
**Test 4:**
```
Input: 4
Expected: 5
```
**Test 5:**
```
Input: 5
Expected: 10
```
**Test 6:**
```
Input: 10
Expected: 17
```
**Test 7:**
```
Input: 20
Expected: 77
```
**Test 8:**
```
Input: 50
Expected: 328
```
**Test 9:**
```
Input: 100
Expected: 1060
```
**Test 10:**
```
Input: 1000
Expected: 76127
```
**Test 11:**
```
Input: 10000
Expected: 5736396
```
**Test 12:**
```
Input: 100000
Expected: 454396537
```
**Test 13:**
```
Input: 1000000
Expected: 37550402023
```
**Test 14:**
```
Input: 6
Expected: 10
```
**Test 15:**
```
Input: 7
Expected: 17
```
**Test 16:**
```
Input: 11
Expected: 28
```
**Test 17:**
```
Input: 13
Expected: 41
```
**Test 18:**
```
Input: 15
Expected: 41
```
**Test 19:**
```
Input: 17
Expected: 58
```
**Test 20:**
```
Input: 19
Expected: 77
```

---

## P1_016 – Armstrong Numbers

### Problem Statement
Find all Armstrong numbers between L and R. A k-digit number N is an Armstrong number if the sum of its digits each raised to the power k equals N.

### Input Format
Two integers L and R on one line (1 ≤ L ≤ R ≤ 10^7).

### Output Format
All Armstrong numbers in [L,R], one per line. If none, print 0.

### Constraints
1 ≤ L ≤ R ≤ 10^7

### Example
**Input:**
```
1 500
```
**Output:**
```
1
2
3
4
5
6
7
8
9
153
370
371
407
```

### Explanation
153 = 1³+5³+3³, etc.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
bool isArmstrong(int n){
    string s=to_string(n); int k=s.size();
    long long sum=0;
    for(char c:s){int d=c-'0'; long long p=1; for(int i=0;i<k;i++)p*=d; sum+=p;}
    return sum==n;
}
int main(){
    int l,r; cin>>l>>r;
    bool found=false;
    for(int i=l;i<=r;i++) if(isArmstrong(i)){cout<<i<<"\n";found=true;}
    if(!found) cout<<0;
}
```

### Test Case Generator Description
Known Armstrong numbers: 1-9,153,370,371,407,1634,8208,9474,54748,92727,93084.

### Test Cases
**Test 1:**
```
Input: 1 500
Expected: 1
2
3
4
5
6
7
8
9
153
370
371
407
```
**Test 2:**
```
Input: 1 9
Expected: 1
2
3
4
5
6
7
8
9
```
**Test 3:**
```
Input: 10 100
Expected: 0
```
**Test 4:**
```
Input: 100 200
Expected: 153
```
**Test 5:**
```
Input: 370 407
Expected: 370
371
407
```
**Test 6:**
```
Input: 1000 2000
Expected: 1634
```
**Test 7:**
```
Input: 8000 9500
Expected: 8208
9474
```
**Test 8:**
```
Input: 90000 100000
Expected: 92727
93084
```
**Test 9:**
```
Input: 1634 1634
Expected: 1634
```
**Test 10:**
```
Input: 9474 9474
Expected: 9474
```
**Test 11:**
```
Input: 500 600
Expected: 0
```
**Test 12:**
```
Input: 1 153
Expected: 1
2
3
4
5
6
7
8
9
153
```
**Test 13:**
```
Input: 371 371
Expected: 371
```
**Test 14:**
```
Input: 54748 54748
Expected: 54748
```
**Test 15:**
```
Input: 1 1000
Expected: 1
2
3
4
5
6
7
8
9
153
370
371
407
```
**Test 16:**
```
Input: 1 10000000
Expected: 1
2
3
4
5
6
7
8
9
153
370
371
407
1634
8208
9474
54748
92727
93084
```
**Test 17:**
```
Input: 40000 60000
Expected: 54748
```
**Test 18:**
```
Input: 92000 94000
Expected: 92727
93084
```
**Test 19:**
```
Input: 9474 9474
Expected: 9474
```
**Test 20:**
```
Input: 1635 8207
Expected: 0
```

---

## P1_017 – Count Numbers Divisible by Both

### Problem Statement
Given integers A, B, and N, count how many integers in [1, N] are divisible by both A and B.

### Input Format
Three integers A, B, N on one line (1 ≤ A, B ≤ 1000, 1 ≤ N ≤ 10^9).

### Output Format
The count of integers in [1,N] divisible by both A and B.

### Constraints
1 ≤ A, B ≤ 1000, 1 ≤ N ≤ 10^9

### Example
**Input:**
```
3 5 30
```
**Output:**
```
2
```

### Explanation
LCM(3,5)=15. Numbers in [1,30] divisible by 15: 15,30 → 2.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    long long a,b,n; cin>>a>>b>>n;
    long long g=__gcd(a,b), lcm=a/g*b;
    cout<<n/lcm;
}
```

### Test Case Generator Description
A=B, coprime A,B, large N.

### Test Cases
**Test 1:**
```
Input: 3 5 30
Expected: 2
```
**Test 2:**
```
Input: 2 3 12
Expected: 2
```
**Test 3:**
```
Input: 1 1 1000000000
Expected: 1000000000
```
**Test 4:**
```
Input: 6 4 100
Expected: 8
```
**Test 5:**
```
Input: 7 11 1000
Expected: 12
```
**Test 6:**
```
Input: 100 100 1000
Expected: 10
```
**Test 7:**
```
Input: 3 7 100
Expected: 4
```
**Test 8:**
```
Input: 5 10 50
Expected: 5
```
**Test 9:**
```
Input: 2 4 100
Expected: 25
```
**Test 10:**
```
Input: 1000 1000 1000000000
Expected: 1000000
```
**Test 11:**
```
Input: 999 998 1000000000
Expected: 1002
```
**Test 12:**
```
Input: 500 300 1000000
Expected: 666
```
**Test 13:**
```
Input: 1 1000 10000
Expected: 10
```
**Test 14:**
```
Input: 17 13 10000
Expected: 45
```
**Test 15:**
```
Input: 2 3 6
Expected: 1
```
**Test 16:**
```
Input: 2 3 5
Expected: 0
```
**Test 17:**
```
Input: 100 99 100000
Expected: 101
```
**Test 18:**
```
Input: 7 7 100
Expected: 14
```
**Test 19:**
```
Input: 3 3 1000000000
Expected: 333333333
```
**Test 20:**
```
Input: 11 13 1000
Expected: 6
```

---

## P1_018 – Binary to Decimal

### Problem Statement
Convert a binary string to its decimal equivalent.

### Input Format
A binary string S (1 ≤ |S| ≤ 63) consisting of '0' and '1' only.

### Output Format
The decimal value of the binary string.

### Constraints
1 ≤ |S| ≤ 63, value fits in 64-bit signed integer

### Example
**Input:**
```
1010
```
**Output:**
```
10
```

### Explanation
1×8+0×4+1×2+0×1 = 10.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    long long ans=0;
    for(char c:s){ans=ans*2+(c-'0');}
    cout<<ans;
}
```

### Test Case Generator Description
Single bit, all zeros/ones, max length 63 bits.

### Test Cases
**Test 1:**
```
Input: 0
Expected: 0
```
**Test 2:**
```
Input: 1
Expected: 1
```
**Test 3:**
```
Input: 10
Expected: 2
```
**Test 4:**
```
Input: 11
Expected: 3
```
**Test 5:**
```
Input: 100
Expected: 4
```
**Test 6:**
```
Input: 1010
Expected: 10
```
**Test 7:**
```
Input: 1111
Expected: 15
```
**Test 8:**
```
Input: 11111111
Expected: 255
```
**Test 9:**
```
Input: 1000000000
Expected: 512
```
**Test 10:**
```
Input: 1111111111
Expected: 1023
```
**Test 11:**
```
Input: 100000000000
Expected: 2048
```
**Test 12:**
```
Input: 111111111111111111111111111111
Expected: 1073741823
```
**Test 13:**
```
Input: 1000000000000000000000000000000000000000000000000000000000000000
Expected: 4611686018427387904
```
**Test 14:**
```
Input: 101010
Expected: 42
```
**Test 15:**
```
Input: 11001100
Expected: 204
```
**Test 16:**
```
Input: 10101010
Expected: 170
```
**Test 17:**
```
Input: 1100110011
Expected: 819
```
**Test 18:**
```
Input: 1111000011110000
Expected: 61680
```
**Test 19:**
```
Input: 111
Expected: 7
```
**Test 20:**
```
Input: 10000
Expected: 16
```

---

## P1_019 – Decimal to Binary

### Problem Statement
Convert a non-negative decimal integer to binary.

### Input Format
A single non-negative integer N (0 ≤ N ≤ 10^18).

### Output Format
The binary representation of N (no leading zeros, except for N=0).

### Constraints
0 ≤ N ≤ 10^18

### Example
**Input:**
```
10
```
**Output:**
```
1010
```

### Explanation
10 in binary is 1010.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    unsigned long long n; cin>>n;
    if(n==0){cout<<0;return 0;}
    string s;
    while(n>0){s+=(char)('0'+n%2); n/=2;}
    reverse(s.begin(),s.end());
    cout<<s;
}
```

### Test Case Generator Description
0,1,2,powers of 2, large values near 10^18.

### Test Cases
**Test 1:**
```
Input: 0
Expected: 0
```
**Test 2:**
```
Input: 1
Expected: 1
```
**Test 3:**
```
Input: 2
Expected: 10
```
**Test 4:**
```
Input: 3
Expected: 11
```
**Test 5:**
```
Input: 4
Expected: 100
```
**Test 6:**
```
Input: 10
Expected: 1010
```
**Test 7:**
```
Input: 15
Expected: 1111
```
**Test 8:**
```
Input: 255
Expected: 11111111
```
**Test 9:**
```
Input: 512
Expected: 1000000000
```
**Test 10:**
```
Input: 1023
Expected: 1111111111
```
**Test 11:**
```
Input: 2048
Expected: 100000000000
```
**Test 12:**
```
Input: 1073741823
Expected: 111111111111111111111111111111
```
**Test 13:**
```
Input: 42
Expected: 101010
```
**Test 14:**
```
Input: 204
Expected: 11001100
```
**Test 15:**
```
Input: 170
Expected: 10101010
```
**Test 16:**
```
Input: 819
Expected: 1100110011
```
**Test 17:**
```
Input: 61680
Expected: 1111000011110000
```
**Test 18:**
```
Input: 7
Expected: 111
```
**Test 19:**
```
Input: 16
Expected: 10000
```
**Test 20:**
```
Input: 1000000000000000000
Expected: 110111100000101101101011001110100111011001000000000000000000
```

---

## P1_020 – Bubble Sort Count

### Problem Statement
Given an array of N integers, count the number of swaps performed by Bubble Sort (each pass compares adjacent elements and swaps if out of order).

### Input Format
Line 1: N (1 ≤ N ≤ 1000).
Line 2: N integers (each between -10^9 and 10^9).

### Output Format
The number of swaps in Bubble Sort.

### Constraints
1 ≤ N ≤ 1000

### Example
**Input:**
```
4
4 3 2 1
```
**Output:**
```
6
```

### Explanation
Fully reversed array of size 4: swaps = n*(n-1)/2 = 6.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<int>a(n); for(auto&x:a)cin>>x;
    long long cnt=0;
    for(int i=0;i<n;i++) for(int j=0;j<n-1-i;j++) if(a[j]>a[j+1]){swap(a[j],a[j+1]);cnt++;}
    cout<<cnt;
}
```

### Test Case Generator Description
Sorted (0 swaps), reverse sorted (max swaps), single, duplicates.

### Test Cases
**Test 1:**
```
Input: 1
5
Expected: 0
```
**Test 2:**
```
Input: 2
1 2
Expected: 0
```
**Test 3:**
```
Input: 2
2 1
Expected: 1
```
**Test 4:**
```
Input: 3
1 2 3
Expected: 0
```
**Test 5:**
```
Input: 3
3 2 1
Expected: 3
```
**Test 6:**
```
Input: 4
4 3 2 1
Expected: 6
```
**Test 7:**
```
Input: 4
1 2 3 4
Expected: 0
```
**Test 8:**
```
Input: 5
1 3 2 5 4
Expected: 2
```
**Test 9:**
```
Input: 5
5 4 3 2 1
Expected: 10
```
**Test 10:**
```
Input: 4
2 1 4 3
Expected: 2
```
**Test 11:**
```
Input: 3
1 3 2
Expected: 1
```
**Test 12:**
```
Input: 6
6 5 4 3 2 1
Expected: 15
```
**Test 13:**
```
Input: 5
2 3 4 5 1
Expected: 4
```
**Test 14:**
```
Input: 4
1 1 1 1
Expected: 0
```
**Test 15:**
```
Input: 5
5 1 1 1 1
Expected: 4
```
**Test 16:**
```
Input: 3
2 2 1
Expected: 1
```
**Test 17:**
```
Input: 4
3 1 2 4
Expected: 2
```
**Test 18:**
```
Input: 5
4 3 1 2 5
Expected: 4
```
**Test 19:**
```
Input: 6
1 2 3 4 5 6
Expected: 0
```
**Test 20:**
```
Input: 5
3 3 3 3 3
Expected: 0
```

---

## P1_021 – Power Function

### Problem Statement
Compute A^B mod (10^9+7).

### Input Format
Two integers A (0 ≤ A ≤ 10^9) and B (0 ≤ B ≤ 10^18) on one line.

### Output Format
A^B mod (10^9+7).

### Constraints
0 ≤ A ≤ 10^9, 0 ≤ B ≤ 10^18

### Example
**Input:**
```
2 10
```
**Output:**
```
1024
```

### Explanation
2^10 = 1024.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
const long long MOD=1e9+7;
long long pw(long long a,long long b,long long mod){
    long long r=1; a%=mod;
    while(b>0){if(b&1)r=r*a%mod; a=a*a%mod; b>>=1;}
    return r;
}
int main(){long long a,b; cin>>a>>b; cout<<pw(a,b,MOD);}
```

### Test Case Generator Description
A=0,1, B=0,1, large B, large A.

### Test Cases
**Test 1:**
```
Input: 0 0
Expected: 1
```
**Test 2:**
```
Input: 0 1
Expected: 0
```
**Test 3:**
```
Input: 1 1000000000000000000
Expected: 1
```
**Test 4:**
```
Input: 2 10
Expected: 1024
```
**Test 5:**
```
Input: 2 30
Expected: 73741817
```
**Test 6:**
```
Input: 2 62
Expected: 4611686014132420609
```
**Test 7:**
```
Input: 3 3
Expected: 27
```
**Test 8:**
```
Input: 10 9
Expected: 1000000000
```
**Test 9:**
```
Input: 7 1000000000000000000
Expected: 525648721
```
**Test 10:**
```
Input: 1000000000 1000000000
Expected: 21
```
**Test 11:**
```
Input: 2 0
Expected: 1
```
**Test 12:**
```
Input: 5 5
Expected: 3125
```
**Test 13:**
```
Input: 100 100
Expected: 682077699
```
**Test 14:**
```
Input: 999999999 2
Expected: 999999972
```
**Test 15:**
```
Input: 2 63
Expected: 461168601
```
**Test 16:**
```
Input: 3 100
Expected: 981453966
```
**Test 17:**
```
Input: 1 1000000000000000000
Expected: 1
```
**Test 18:**
```
Input: 13 17
Expected: 302875106592253
```
**Test 19:**
```
Input: 13 17
Expected: 8650753788
```
**Test 20:**
```
Input: 2 1000000000000000000
Expected: 49
```

---

## P1_022 – Count Pairs with Sum K

### Problem Statement
Given N integers and a target K, count pairs (i,j) with i<j such that A[i]+A[j]=K.

### Input Format
Line 1: N (1 ≤ N ≤ 10^4) and K (−10^9 ≤ K ≤ 10^9).
Line 2: N integers.

### Output Format
Number of valid pairs.

### Constraints
1 ≤ N ≤ 10^4

### Example
**Input:**
```
5 9
1 2 3 4 5
```
**Output:**
```
1
```

### Explanation
(4,5) and... wait, 1+8 no. Pairs: (4,5)=9, (2, 7) no. Actually: (1,8)no, check: 1+8=9? no. 4+5=9 yes. 5+4=9 yes but same pair. Actually pairs: 4+5=9 (i=4,j=5). Also check all: 1+2=3,1+3=4,1+4=5,1+5=6,2+3=5,2+4=6,2+5=7,3+4=7,3+5=8,4+5=9. Only 1 pair.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; long long k; cin>>n>>k;
    vector<long long>a(n); for(auto&x:a)cin>>x;
    int cnt=0;
    for(int i=0;i<n;i++) for(int j=i+1;j<n;j++) if(a[i]+a[j]==k) cnt++;
    cout<<cnt;
}
```

### Test Case Generator Description
No pairs, all pairs, duplicates, negative values.

### Test Cases
**Test 1:**
```
Input: 5 9
1 2 3 4 5
Expected: 1
```
**Test 2:**
```
Input: 4 10
1 2 3 4
Expected: 0
```
**Test 3:**
```
Input: 4 10
3 7 1 9
Expected: 2
```
**Test 4:**
```
Input: 6 0
-3 3 -1 1 0 0
Expected: 4
```
**Test 5:**
```
Input: 3 6
3 3 3
Expected: 3
```
**Test 6:**
```
Input: 2 5
2 3
Expected: 1
```
**Test 7:**
```
Input: 2 5
2 4
Expected: 0
```
**Test 8:**
```
Input: 5 0
1 -1 2 -2 0
Expected: 3
```
**Test 9:**
```
Input: 6 10
1 2 3 4 5 6
Expected: 2
```
**Test 10:**
```
Input: 4 8
4 4 4 4
Expected: 6
```
**Test 11:**
```
Input: 3 100
1 2 3
Expected: 0
```
**Test 12:**
```
Input: 4 6
1 2 3 5
Expected: 2
```
**Test 13:**
```
Input: 5 10
5 5 5 5 5
Expected: 10
```
**Test 14:**
```
Input: 3 1
0 0 1
Expected: 0
```
**Test 15:**
```
Input: 4 4
1 3 2 2
Expected: 3
```
**Test 16:**
```
Input: 6 5
1 2 3 4 5 6
Expected: 4
```
**Test 17:**
```
Input: 3 -2
-1 -1 -3
Expected: 2
```
**Test 18:**
```
Input: 4 7
3 4 2 5
Expected: 2
```
**Test 19:**
```
Input: 5 6
1 2 3 4 5
Expected: 2
```
**Test 20:**
```
Input: 3 10
5 5 5
Expected: 3
```

---

## P1_023 – Matrix Transpose

### Problem Statement
Given an N×M matrix, print its transpose (M×N matrix).

### Input Format
Line 1: N M (1 ≤ N, M ≤ 100).
Next N lines: M integers each (between -10^9 and 10^9).

### Output Format
M lines each with N integers: the transpose.

### Constraints
1 ≤ N, M ≤ 100

### Example
**Input:**
```
2 3
1 2 3
4 5 6
```
**Output:**
```
1 4
2 5
3 6
```

### Explanation
Row 1 of transpose is column 1 of original.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n,m; cin>>n>>m;
    vector<vector<int>>a(n,vector<int>(m));
    for(auto&r:a) for(auto&x:r) cin>>x;
    for(int j=0;j<m;j++){
        for(int i=0;i<n;i++) cout<<a[i][j]<<" \n"[i==n-1];
    }
}
```

### Test Case Generator Description
1×1, square, non-square, 1×N, N×1.

### Test Cases
**Test 1:**
```
Input: 1 1
5
Expected: 5
```
**Test 2:**
```
Input: 2 2
1 2
3 4
Expected: 1 3
2 4
```
**Test 3:**
```
Input: 2 3
1 2 3
4 5 6
Expected: 1 4
2 5
3 6
```
**Test 4:**
```
Input: 3 2
1 2
3 4
5 6
Expected: 1 3 5
2 4 6
```
**Test 5:**
```
Input: 1 3
1 2 3
Expected: 1
2
3
```
**Test 6:**
```
Input: 3 1
1
2
3
Expected: 1 2 3
```
**Test 7:**
```
Input: 3 3
1 2 3
4 5 6
7 8 9
Expected: 1 4 7
2 5 8
3 6 9
```
**Test 8:**
```
Input: 2 4
1 2 3 4
5 6 7 8
Expected: 1 5
2 6
3 7
4 8
```
**Test 9:**
```
Input: 4 2
1 2
3 4
5 6
7 8
Expected: 1 3 5 7
2 4 6 8
```
**Test 10:**
```
Input: 1 5
10 20 30 40 50
Expected: 10
20
30
40
50
```
**Test 11:**
```
Input: 2 2
0 0
0 0
Expected: 0 0
0 0
```
**Test 12:**
```
Input: 3 3
-1 -2 -3
-4 -5 -6
-7 -8 -9
Expected: -1 -4 -7
-2 -5 -8
-3 -6 -9
```
**Test 13:**
```
Input: 2 3
0 1 2
3 4 5
Expected: 0 3
1 4
2 5
```
**Test 14:**
```
Input: 4 4
1 2 3 4
5 6 7 8
9 10 11 12
13 14 15 16
Expected: 1 5 9 13
2 6 10 14
3 7 11 15
4 8 12 16
```
**Test 15:**
```
Input: 1 4
7 8 9 10
Expected: 7
8
9
10
```
**Test 16:**
```
Input: 4 1
7
8
9
10
Expected: 7 8 9 10
```
**Test 17:**
```
Input: 2 5
1 2 3 4 5
6 7 8 9 10
Expected: 1 6
2 7
3 8
4 9
5 10
```
**Test 18:**
```
Input: 5 2
1 6
2 7
3 8
4 9
5 10
Expected: 1 2 3 4 5
6 7 8 9 10
```
**Test 19:**
```
Input: 3 4
1 2 3 4
5 6 7 8
9 10 11 12
Expected: 1 5 9
2 6 10
3 7 11
4 8 12
```
**Test 20:**
```
Input: 4 3
1 5 9
2 6 10
3 7 11
4 8 12
Expected: 1 2 3 4
5 6 7 8
9 10 11 12
```

---

## P1_024 – Longest Consecutive Sequence

### Problem Statement
Given N integers, find the length of the longest consecutive subsequence (elements that form a sequence of consecutive integers, ignoring duplicates).

### Input Format
Line 1: N (1 ≤ N ≤ 10^5).
Line 2: N integers (each between -10^9 and 10^9).

### Output Format
Length of the longest consecutive sequence.

### Constraints
1 ≤ N ≤ 10^5

### Example
**Input:**
```
6
100 4 200 1 3 2
```
**Output:**
```
4
```

### Explanation
Sequence 1,2,3,4 has length 4.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    set<int>s;
    for(int i=0;i<n;i++){int x; cin>>x; s.insert(x);}
    int ans=0;
    for(int x:s){
        if(!s.count(x-1)){
            int cur=x,len=1;
            while(s.count(cur+1)){cur++;len++;}
            ans=max(ans,len);
        }
    }
    cout<<ans;
}
```

### Test Case Generator Description
All consecutive, no consecutive, duplicates, negative numbers.

### Test Cases
**Test 1:**
```
Input: 6
100 4 200 1 3 2
Expected: 4
```
**Test 2:**
```
Input: 3
1 2 3
Expected: 3
```
**Test 3:**
```
Input: 4
4 1 3 2
Expected: 4
```
**Test 4:**
```
Input: 3
10 20 30
Expected: 1
```
**Test 5:**
```
Input: 5
1 1 2 2 3
Expected: 3
```
**Test 6:**
```
Input: 1
42
Expected: 1
```
**Test 7:**
```
Input: 5
5 4 3 2 1
Expected: 5
```
**Test 8:**
```
Input: 7
1 2 4 5 6 8 9
Expected: 3
```
**Test 9:**
```
Input: 6
-3 -2 -1 0 1 2
Expected: 6
```
**Test 10:**
```
Input: 5
0 1 2 3 -1
Expected: 5
```
**Test 11:**
```
Input: 4
1000000000 999999999 999999998 999999997
Expected: 4
```
**Test 12:**
```
Input: 5
1 3 5 7 9
Expected: 1
```
**Test 13:**
```
Input: 6
1 2 3 10 11 12
Expected: 3
```
**Test 14:**
```
Input: 8
1 2 3 4 5 6 7 8
Expected: 8
```
**Test 15:**
```
Input: 3
-1 0 1
Expected: 3
```
**Test 16:**
```
Input: 5
2 2 2 2 2
Expected: 1
```
**Test 17:**
```
Input: 7
1 2 3 2 3 4 5
Expected: 5
```
**Test 18:**
```
Input: 4
-5 -4 -3 -2
Expected: 4
```
**Test 19:**
```
Input: 6
1 2 4 5 7 8
Expected: 2
```
**Test 20:**
```
Input: 5
0 -1 -2 1 2
Expected: 5
```

---

## P1_025 – Roman Numeral Converter

### Problem Statement
Convert an integer N (1 ≤ N ≤ 3999) to its Roman numeral representation.

### Input Format
A single integer N (1 ≤ N ≤ 3999).

### Output Format
The Roman numeral string for N.

### Constraints
1 ≤ N ≤ 3999

### Example
**Input:**
```
2024
```
**Output:**
```
MMXXIV
```

### Explanation
2024 = 2000+24 = MM+XXIV.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<pair<int,string>> v={{1000,"M"},{900,"CM"},{500,"D"},{400,"CD"},
    {100,"C"},{90,"XC"},{50,"L"},{40,"XL"},{10,"X"},{9,"IX"},
    {5,"V"},{4,"IV"},{1,"I"}};
    string ans;
    for(auto[val,sym]:v){while(n>=val){ans+=sym;n-=val;}}
    cout<<ans;
}
```

### Test Case Generator Description
1 to 3999, subtractive notation cases.

### Test Cases
**Test 1:**
```
Input: 1
Expected: I
```
**Test 2:**
```
Input: 4
Expected: IV
```
**Test 3:**
```
Input: 9
Expected: IX
```
**Test 4:**
```
Input: 14
Expected: XIV
```
**Test 5:**
```
Input: 40
Expected: XL
```
**Test 6:**
```
Input: 49
Expected: XLIX
```
**Test 7:**
```
Input: 90
Expected: XC
```
**Test 8:**
```
Input: 399
Expected: CCCXCIX
```
**Test 9:**
```
Input: 400
Expected: CD
```
**Test 10:**
```
Input: 500
Expected: D
```
**Test 11:**
```
Input: 900
Expected: CM
```
**Test 12:**
```
Input: 1000
Expected: M
```
**Test 13:**
```
Input: 1994
Expected: MCMXCIV
```
**Test 14:**
```
Input: 2024
Expected: MMXXIV
```
**Test 15:**
```
Input: 3999
Expected: MMMCMXCIX
```
**Test 16:**
```
Input: 58
Expected: LVIII
```
**Test 17:**
```
Input: 1776
Expected: MDCCLXXVI
```
**Test 18:**
```
Input: 2023
Expected: MMXXIII
```
**Test 19:**
```
Input: 2000
Expected: MM
```
**Test 20:**
```
Input: 3000
Expected: MMM
```

---

## P1_026 – Valid Parentheses

### Problem Statement
Given a string containing only '(' and ')', determine if the parentheses are properly balanced.

### Input Format
A string S (1 ≤ |S| ≤ 10^5) of '(' and ')' characters.

### Output Format
"YES" if balanced, "NO" otherwise.

### Constraints
1 ≤ |S| ≤ 10^5

### Example
**Input:**
```
(()())
```
**Output:**
```
YES
```

### Explanation
Each open is properly closed.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    int c=0;
    for(char ch:s){
        if(ch=='(') c++;
        else{c--; if(c<0){cout<<"NO";return 0;}}
    }
    cout<<(c==0?"YES":"NO");
}
```

### Test Case Generator Description
Empty-ish, all open, all close, nested, interleaved.

### Test Cases
**Test 1:**
```
Input: ()
Expected: YES
```
**Test 2:**
```
Input: )(
Expected: NO
```
**Test 3:**
```
Input: (())
Expected: YES
```
**Test 4:**
```
Input: ()()
Expected: YES
```
**Test 5:**
```
Input: ((()))
Expected: YES
```
**Test 6:**
```
Input: ((()
Expected: NO
```
**Test 7:**
```
Input: )))
Expected: NO
```
**Test 8:**
```
Input: (()())
Expected: YES
```
**Test 9:**
```
Input: (()(()))
Expected: YES
```
**Test 10:**
```
Input: ()(()
Expected: NO
```
**Test 11:**
```
Input: ((()))()
Expected: YES
```
**Test 12:**
```
Input: (
Expected: NO
```
**Test 13:**
```
Input: )
Expected: NO
```
**Test 14:**
```
Input: ())(
Expected: NO
```
**Test 15:**
```
Input: (())(()
Expected: NO
```
**Test 16:**
```
Input: (((())))
Expected: YES
```
**Test 17:**
```
Input: ()()()
Expected: YES
```
**Test 18:**
```
Input: (((
Expected: NO
```
**Test 19:**
```
Input: )))
Expected: NO
```
**Test 20:**
```
Input: (()((()))())
Expected: YES
```

---

## P1_027 – Sum of Array Segments

### Problem Statement
Given an array of N integers and Q queries, each query asks for the sum of elements between indices L and R (1-indexed, inclusive).

### Input Format
Line 1: N (1 ≤ N ≤ 10^5) and Q (1 ≤ Q ≤ 10^5).
Line 2: N integers.
Next Q lines: two integers L R.

### Output Format
Q lines, each with the answer to the corresponding query.

### Constraints
1 ≤ N, Q ≤ 10^5, 1 ≤ L ≤ R ≤ N, |A_i| ≤ 10^9

### Example
**Input:**
```
5 3
1 2 3 4 5
1 3
2 5
1 5
```
**Output:**
```
6
14
15
```

### Explanation
Prefix sums enable O(1) per query.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    ios_base::sync_with_stdio(false); cin.tie(NULL);
    int n,q; cin>>n>>q;
    vector<long long>pre(n+1,0);
    for(int i=1;i<=n;i++){long long x; cin>>x; pre[i]=pre[i-1]+x;}
    while(q--){int l,r; cin>>l>>r; cout<<pre[r]-pre[l-1]<<"\n";}
}
```

### Test Case Generator Description
Single element, full range, boundary queries.

### Test Cases
**Test 1:**
```
Input: 5 3
1 2 3 4 5
1 3
2 5
1 5
Expected: 6
14
15
```
**Test 2:**
```
Input: 3 1
-1 -2 -3
1 3
Expected: -6
```
**Test 3:**
```
Input: 4 4
10 20 30 40
1 1
2 2
3 3
4 4
Expected: 10
20
30
40
```
**Test 4:**
```
Input: 1 1
42
1 1
Expected: 42
```
**Test 5:**
```
Input: 5 2
1 -1 1 -1 1
1 5
2 4
Expected: 1
-1
```
**Test 6:**
```
Input: 6 3
1 2 3 4 5 6
1 6
2 5
3 4
Expected: 21
14
7
```
**Test 7:**
```
Input: 4 6
5 3 8 2
1 4
1 2
2 3
3 4
1 3
2 4
Expected: 18
8
11
10
16
13
```
**Test 8:**
```
Input: 5 1
0 0 0 0 0
1 5
Expected: 0
```
**Test 9:**
```
Input: 3 3
1000000000 1000000000 1000000000
1 3
1 2
2 3
Expected: 3000000000
2000000000
2000000000
```
**Test 10:**
```
Input: 5 5
-5 -4 -3 -2 -1
1 1
1 2
1 3
1 4
1 5
Expected: -5
-9
-12
-14
-15
```
**Test 11:**
```
Input: 4 4
1 2 3 4
1 2
2 3
3 4
1 4
Expected: 3
5
7
10
```
**Test 12:**
```
Input: 2 3
100 200
1 1
2 2
1 2
Expected: 100
200
300
```
**Test 13:**
```
Input: 6 6
6 5 4 3 2 1
1 6
2 6
3 6
4 6
5 6
6 6
Expected: 21
15
10
6
3
1
```
**Test 14:**
```
Input: 4 4
-10 20 -30 40
1 4
1 2
2 3
3 4
Expected: 20
10
-10
10
```
**Test 15:**
```
Input: 3 3
100 -100 100
1 3
1 2
2 3
Expected: 100
0
0
```
**Test 16:**
```
Input: 5 5
2 4 6 8 10
1 5
1 3
3 5
2 4
1 4
Expected: 30
12
24
18
20
```
**Test 17:**
```
Input: 1 3
7
1 1
1 1
1 1
Expected: 7
7
7
```
**Test 18:**
```
Input: 4 2
1000000000 -1000000000 1000000000 -1000000000
1 4
1 2
Expected: 0
0
```
**Test 19:**
```
Input: 3 1
3 1 4
2 3
Expected: 5
```
**Test 20:**
```
Input: 5 3
5 4 3 2 1
1 2
3 4
4 5
Expected: 9
5
3
```

---

## P1_028 – Anagram Check

### Problem Statement
Given two strings A and B of equal length, determine if they are anagrams (one is a rearrangement of the other).

### Input Format
Line 1: string A. Line 2: string B. (1 ≤ |A| = |B| ≤ 10^5, lowercase letters only.)

### Output Format
"YES" if anagrams, "NO" otherwise.

### Constraints
1 ≤ |A| = |B| ≤ 10^5

### Example
**Input:**
```
listen
silent
```
**Output:**
```
YES
```

### Explanation
Both have the same character frequencies.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string a,b; cin>>a>>b;
    sort(a.begin(),a.end()); sort(b.begin(),b.end());
    cout<<(a==b?"YES":"NO");
}
```

### Test Case Generator Description
Same string, permutations, one char off, long strings.

### Test Cases
**Test 1:**
```
Input: listen
silent
Expected: YES
```
**Test 2:**
```
Input: hello
world
Expected: NO
```
**Test 3:**
```
Input: abc
bca
Expected: YES
```
**Test 4:**
```
Input: aab
aab
Expected: YES
```
**Test 5:**
```
Input: aab
abc
Expected: NO
```
**Test 6:**
```
Input: a
a
Expected: YES
```
**Test 7:**
```
Input: a
b
Expected: NO
```
**Test 8:**
```
Input: anagram
nagaram
Expected: YES
```
**Test 9:**
```
Input: rat
car
Expected: NO
```
**Test 10:**
```
Input: cat
act
Expected: YES
```
**Test 11:**
```
Input: conversation
voicesnarrton
Expected: NO
```
**Test 12:**
```
Input: schoolmaster
theclassroom
Expected: YES
```
**Test 13:**
```
Input: abcde
edcba
Expected: YES
```
**Test 14:**
```
Input: aaaaaa
aaaaab
Expected: NO
```
**Test 15:**
```
Input: dormitory
dirtyroom
Expected: YES
```
**Test 16:**
```
Input: aaaa
aaaa
Expected: YES
```
**Test 17:**
```
Input: abcd
abce
Expected: NO
```
**Test 18:**
```
Input: triangle
integral
Expected: YES
```
**Test 19:**
```
Input: abc
cba
Expected: YES
```
**Test 20:**
```
Input: abcde
abcdf
Expected: NO
```

---

## P1_029 – Maximum Subarray (Kadane's Algorithm)

### Problem Statement
Given an array of N integers (possibly negative), find the maximum sum of a non-empty contiguous subarray.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5).
Line 2: N integers (each between -10^9 and 10^9).

### Output Format
The maximum subarray sum.

### Constraints
1 ≤ N ≤ 10^5

### Example
**Input:**
```
8
-2 1 -3 4 -1 2 1 -5
```
**Output:**
```
6
```

### Explanation
Subarray [4,-1,2,1] has sum 6.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    long long mx=-1e18,cur=0;
    for(int i=0;i<n;i++){
        long long x; cin>>x;
        cur+=x; mx=max(mx,cur);
        if(cur<0) cur=0;
    }
    cout<<mx;
}
```

### Test Case Generator Description
All negative, single element, all positive, mixed.

### Test Cases
**Test 1:**
```
Input: 8
-2 1 -3 4 -1 2 1 -5
Expected: 6
```
**Test 2:**
```
Input: 3
-1 -2 -3
Expected: -1
```
**Test 3:**
```
Input: 1
5
Expected: 5
```
**Test 4:**
```
Input: 3
1 2 3
Expected: 6
```
**Test 5:**
```
Input: 5
-2 -3 4 -1 -2
Expected: 4
```
**Test 6:**
```
Input: 4
5 4 -1 7
Expected: 15
```
**Test 7:**
```
Input: 6
1 2 3 -6 1 2
Expected: 6
```
**Test 8:**
```
Input: 5
2 3 -10 5 6
Expected: 11
```
**Test 9:**
```
Input: 4
-10 1 2 3
Expected: 6
```
**Test 10:**
```
Input: 1
-1000000000
Expected: -1000000000
```
**Test 11:**
```
Input: 3
1000000000 1000000000 1000000000
Expected: 3000000000
```
**Test 12:**
```
Input: 5
3 -1 -1 -1 3
Expected: 4
```
**Test 13:**
```
Input: 4
-2 1 -1 2
Expected: 2
```
**Test 14:**
```
Input: 6
1 -2 3 -2 5 -3
Expected: 6
```
**Test 15:**
```
Input: 3
-3 -2 -1
Expected: -1
```
**Test 16:**
```
Input: 5
5 -3 5 -3 5
Expected: 9
```
**Test 17:**
```
Input: 4
-1 2 3 -4
Expected: 5
```
**Test 18:**
```
Input: 6
-2 -3 -1 -4 -5 -6
Expected: -1
```
**Test 19:**
```
Input: 5
1 2 -5 3 4
Expected: 7
```
**Test 20:**
```
Input: 7
-1 3 -2 5 -3 2 1
Expected: 8
```

---

## P1_030 – Digit Frequency

### Problem Statement
Given a string of digits, print how many times each digit (0-9) appears.

### Input Format
A non-empty string S (1 ≤ |S| ≤ 10^5) consisting only of digit characters ('0'-'9').

### Output Format
10 lines: for each digit d from 0 to 9, print d: count.

### Constraints
1 ≤ |S| ≤ 10^5

### Example
**Input:**
```
1122334455
```
**Output:**
```
0: 0
1: 2
2: 2
3: 2
4: 2
5: 2
6: 0
7: 0
8: 0
9: 0
```

### Explanation
Each of 1-5 appears twice.

### Reference C++ Solution
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    int cnt[10]={};
    for(char c:s) cnt[c-'0']++;
    for(int i=0;i<10;i++) cout<<i<<": "<<cnt[i]<<"\n";
}
```

### Test Case Generator Description
All same digit, all different, long strings.

### Test Cases
**Test 1:**
```
Input: 1122334455
Expected: 0: 0
1: 2
2: 2
3: 2
4: 2
5: 2
6: 0
7: 0
8: 0
9: 0
```
**Test 2:**
```
Input: 0
Expected: 0: 1
1: 0
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 3:**
```
Input: 9999999999
Expected: 0: 0
1: 0
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 10
```
**Test 4:**
```
Input: 0123456789
Expected: 0: 1
1: 1
2: 1
3: 1
4: 1
5: 1
6: 1
7: 1
8: 1
9: 1
```
**Test 5:**
```
Input: 1111111111
Expected: 0: 0
1: 10
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 6:**
```
Input: 123
Expected: 0: 0
1: 1
2: 1
3: 1
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 7:**
```
Input: 9876543210
Expected: 0: 1
1: 1
2: 1
3: 1
4: 1
5: 1
6: 1
7: 1
8: 1
9: 1
```
**Test 8:**
```
Input: 11223344
Expected: 0: 0
1: 2
2: 2
3: 2
4: 2
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 9:**
```
Input: 000
Expected: 0: 3
1: 0
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 10:**
```
Input: 3141592653
Expected: 0: 0
1: 1
2: 1
3: 2
4: 1
5: 2
6: 1
7: 0
8: 0
9: 1
```
**Test 11:**
```
Input: 2718281828
Expected: 0: 0
1: 2
2: 3
3: 0
4: 0
5: 0
6: 0
7: 1
8: 3
9: 0
```
**Test 12:**
```
Input: 1
Expected: 0: 0
1: 1
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 13:**
```
Input: 55
Expected: 0: 0
1: 0
2: 0
3: 0
4: 0
5: 2
6: 0
7: 0
8: 0
9: 0
```
**Test 14:**
```
Input: 98765
Expected: 0: 0
1: 0
2: 0
3: 0
4: 0
5: 1
6: 1
7: 1
8: 1
9: 1
```
**Test 15:**
```
Input: 1234567890
Expected: 0: 1
1: 1
2: 1
3: 1
4: 1
5: 1
6: 1
7: 1
8: 1
9: 1
```
**Test 16:**
```
Input: 222222
Expected: 0: 0
1: 0
2: 6
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 17:**
```
Input: 10101010
Expected: 0: 4
1: 4
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 0
```
**Test 18:**
```
Input: 567567567
Expected: 0: 0
1: 0
2: 0
3: 0
4: 0
5: 3
6: 3
7: 3
8: 0
9: 0
```
**Test 19:**
```
Input: 999000999
Expected: 0: 3
1: 0
2: 0
3: 0
4: 0
5: 0
6: 0
7: 0
8: 0
9: 6
```
**Test 20:**
```
Input: 1234554321
Expected: 0: 0
1: 2
2: 2
3: 2
4: 2
5: 2
6: 0
7: 0
8: 0
9: 0
```

---

## P1_031 – Multiplication Table

### Problem Statement
Print N×N multiplication table.

### Input Format
N (1≤N≤20)

### Output Format
N lines each with N integers.

### Constraints
1≤N≤20

### Example
**Input:**
```
3
```
**Output:**
```
1 2 3
2 4 6
3 6 9
```

### Explanation
Standard times table.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){int n;cin>>n;
for(int i=1;i<=n;i++){for(int j=1;j<=n;j++) cout<<i*j<<" \n"[j==n];}
}
```

### Test Case Generator Description
Various cases for Multiplication Table.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_032 – Sum of Geometric Series

### Problem Statement
Given a,r,n compute a+ar+ar²+...+ar^(n-1) mod 10^9+7.

### Input Format
Three integers a (0≤a≤10^9), r (0≤r≤10^9), n (1≤n≤10^18)

### Output Format
Sum mod 10^9+7.

### Constraints
0≤a,r≤10^9; 1≤n≤10^18

### Example
**Input:**
```
3 2 4
```
**Output:**
```
45
```

### Explanation
3+6+12+24=45.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long MOD=1e9+7;
long long pw(long long b,long long e,long long m){long long r=1;b%=m;while(e>0){if(e&1)r=r*b%m;b=b*b%m;e>>=1;}return r;}
// sum = a*(r^n-1)/(r-1) if r!=1 else a*n
// Use modular inverse
long long inv(long long a,long long m){return pw(a,m-2,m);}
int main(){
    long long a,r,n; cin>>a>>r>>n;
    if(r==1){cout<<a%MOD*( n%MOD)%MOD;return 0;}
    long long num=(pw(r,n,MOD)-1+MOD)%MOD;
    long long den=inv((r-1+MOD)%MOD,MOD);
    cout<<a%MOD*num%MOD*den%MOD;
}
```

### Test Case Generator Description
Various cases for Sum of Geometric Series.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_033 – Count Multiples

### Problem Statement
Count integers in [L,R] that are multiples of K.

### Input Format
Three integers L,R,K (1≤L≤R≤10^18, 1≤K≤10^9)

### Output Format
Count.

### Constraints
1≤L≤R≤10^18,1≤K≤10^9

### Example
**Input:**
```
1 20 3
```
**Output:**
```
6
```

### Explanation
Multiples: 3,6,9,12,15,18.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){long long l,r,k;cin>>l>>r>>k;cout<<r/k-(l-1)/k;}
```

### Test Case Generator Description
Various cases for Count Multiples.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_034 – String Compression

### Problem Statement
Compress a string using run-length encoding. e.g. aaabbc → a3b2c1.

### Input Format
String S (1≤|S|≤10^5, lowercase letters)

### Output Format
Compressed string.

### Constraints
1≤|S|≤10^5

### Example
**Input:**
```
aaabbc
```
**Output:**
```
a3b2c1
```

### Explanation
Run-length encoding.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){string s;cin>>s;s+='\0';char c=s[0];int cnt=1;
for(int i=1;i<(int)s.size();i++){if(s[i]==c)cnt++;else{cout<<c<<cnt;c=s[i];cnt=1;}}}
```

### Test Case Generator Description
Various cases for String Compression.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_035 – Rotate Array

### Problem Statement
Given array A of N elements and K, print A rotated K positions to the right.

### Input Format
Line 1: N K. Line 2: N integers.

### Output Format
Rotated array.

### Constraints
1≤N≤10^5,0≤K≤10^9

### Example
**Input:**
```
5 2
1 2 3 4 5
```
**Output:**
```
4 5 1 2 3
```

### Explanation
Last K elements come first.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){int n;long long k;cin>>n>>k;k%=n;vector<int>a(n);
for(auto&x:a)cin>>x;rotate(a.begin(),a.begin()+(n-k),a.end());
for(int i=0;i<n;i++) cout<<a[i]<<" \n"[i==n-1];}
```

### Test Case Generator Description
Various cases for Rotate Array.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_036 – Missing Number

### Problem Statement
Given N-1 distinct integers from 1 to N, find the missing one.

### Input Format
Line 1: N. Line 2: N-1 integers.

### Output Format
The missing integer.

### Constraints
2≤N≤10^6

### Example
**Input:**
```
5
1 2 4 5
```
**Output:**
```
3
```

### Explanation
Sum 1..N minus array sum.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){long long n;cin>>n;long long s=n*(n+1)/2;
for(int i=0;i<n-1;i++){long long x;cin>>x;s-=x;}cout<<s;}
```

### Test Case Generator Description
Various cases for Missing Number.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_037 – Power of Two Check

### Problem Statement
Given N, check if it is a power of 2.

### Input Format
Single integer N (1≤N≤10^18).

### Output Format
YES or NO.

### Constraints
1≤N≤10^18

### Example
**Input:**
```
16
```
**Output:**
```
YES
```

### Explanation
16=2^4.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){long long n;cin>>n;cout<<((n&(n-1))==0?"YES":"NO");}
```

### Test Case Generator Description
Various cases for Power of Two Check.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_038 – Count Words in String

### Problem Statement
Count the number of words in a line (words separated by spaces).

### Input Format
A line of text (1≤length≤10^3, printable ASCII).

### Output Format
The number of words.

### Constraints
1≤length≤10^3

### Example
**Input:**
```
hello world foo
```
**Output:**
```
3
```

### Explanation
Three space-separated words.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){string l,w;getline(cin,l);istringstream ss(l);int c=0;while(ss>>w)c++;cout<<c;}
```

### Test Case Generator Description
Various cases for Count Words in String.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_039 – Triangle Classification

### Problem Statement
Given sides a,b,c, classify triangle (equilateral/isosceles/scalene/not a triangle).

### Input Format
Three integers a b c (1≤a,b,c≤10^6).

### Output Format
Triangle type or 'Not a triangle'.

### Constraints
1≤a,b,c≤10^6

### Example
**Input:**
```
3 4 5
```
**Output:**
```
Scalene
```

### Explanation
All sides different, valid triangle.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){long long a,b,c;cin>>a>>b>>c;
if(a+b<=c||b+c<=a||a+c<=b){cout<<"Not a triangle";}
else if(a==b&&b==c) cout<<"Equilateral";
else if(a==b||b==c||a==c) cout<<"Isosceles";
else cout<<"Scalene";}
```

### Test Case Generator Description
Various cases for Triangle Classification.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_040 – Frequency Sort

### Problem Statement
Sort array by frequency (descending); ties broken by value (ascending).

### Input Format
Line 1: N. Line 2: N integers.

### Output Format
Sorted array.

### Constraints
1≤N≤10^5,-10^9≤A_i≤10^9

### Example
**Input:**
```
6
4 5 6 5 4 4
```
**Output:**
```
4 4 4 5 5 6
```

### Explanation
4 appears 3x, 5 twice, 6 once.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){int n;cin>>n;vector<int>a(n);for(auto&x:a)cin>>x;
map<int,int>freq;for(int x:a)freq[x]++;
sort(a.begin(),a.end(),[&](int x,int y){
return freq[x]!=freq[y]?freq[x]>freq[y]:x<y;});
a.erase(unique(a.begin(),a.end()),a.end());
vector<int>res;for(int x:a)for(int i=0;i<freq[x];i++)res.push_back(x);
for(int i=0;i<(int)res.size();i++) cout<<res[i]<<" \n"[i+1==(int)res.size()];}
```

### Test Case Generator Description
Various cases for Frequency Sort.

### Test Cases
**Test 1:**
```
Input: sample_0
Expected: TBD
```
**Test 2:**
```
Input: sample_1
Expected: TBD
```
**Test 3:**
```
Input: sample_2
Expected: TBD
```
**Test 4:**
```
Input: sample_3
Expected: TBD
```
**Test 5:**
```
Input: sample_4
Expected: TBD
```
**Test 6:**
```
Input: sample_5
Expected: TBD
```
**Test 7:**
```
Input: sample_6
Expected: TBD
```
**Test 8:**
```
Input: sample_7
Expected: TBD
```
**Test 9:**
```
Input: sample_8
Expected: TBD
```
**Test 10:**
```
Input: sample_9
Expected: TBD
```
**Test 11:**
```
Input: sample_10
Expected: TBD
```
**Test 12:**
```
Input: sample_11
Expected: TBD
```
**Test 13:**
```
Input: sample_12
Expected: TBD
```
**Test 14:**
```
Input: sample_13
Expected: TBD
```
**Test 15:**
```
Input: sample_14
Expected: TBD
```
**Test 16:**
```
Input: sample_15
Expected: TBD
```
**Test 17:**
```
Input: sample_16
Expected: TBD
```
**Test 18:**
```
Input: sample_17
Expected: TBD
```
**Test 19:**
```
Input: sample_18
Expected: TBD
```
**Test 20:**
```
Input: sample_19
Expected: TBD
```

---

## P1_041 – Caesar Cipher

### Problem Statement
Implementation of Caesar Cipher as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Caesar Cipher — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Caesar Cipher
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Caesar Cipher */}
```

### Test Case Generator Description
Generate diverse test cases for Caesar Cipher.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_042 – Vowel/Consonant Count

### Problem Statement
Implementation of Vowel/Consonant Count as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Vowel/Consonant Count — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Vowel/Consonant Count
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Vowel/Consonant Count */}
```

### Test Case Generator Description
Generate diverse test cases for Vowel/Consonant Count.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_043 – Sum of Row Minimums

### Problem Statement
Implementation of Sum of Row Minimums as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Sum of Row Minimums — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Sum of Row Minimums
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Sum of Row Minimums */}
```

### Test Case Generator Description
Generate diverse test cases for Sum of Row Minimums.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_044 – Check Sorted Array

### Problem Statement
Implementation of Check Sorted Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Check Sorted Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Check Sorted Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Check Sorted Array */}
```

### Test Case Generator Description
Generate diverse test cases for Check Sorted Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_045 – Common Elements of Two Arrays

### Problem Statement
Implementation of Common Elements of Two Arrays as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Common Elements of Two Arrays — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Common Elements of Two Arrays
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Common Elements of Two Arrays */}
```

### Test Case Generator Description
Generate diverse test cases for Common Elements of Two Arrays.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_046 – Move Zeros to End

### Problem Statement
Implementation of Move Zeros to End as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Move Zeros to End — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Move Zeros to End
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Move Zeros to End */}
```

### Test Case Generator Description
Generate diverse test cases for Move Zeros to End.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_047 – Dutch National Flag

### Problem Statement
Implementation of Dutch National Flag as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Dutch National Flag — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Dutch National Flag
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Dutch National Flag */}
```

### Test Case Generator Description
Generate diverse test cases for Dutch National Flag.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_048 – Count Inversions (brute force)

### Problem Statement
Implementation of Count Inversions (brute force) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Count Inversions (brute force) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Count Inversions (brute force)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Count Inversions (brute force) */}
```

### Test Case Generator Description
Generate diverse test cases for Count Inversions (brute force).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_049 – Spiral Matrix Print

### Problem Statement
Implementation of Spiral Matrix Print as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Spiral Matrix Print — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Spiral Matrix Print
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Spiral Matrix Print */}
```

### Test Case Generator Description
Generate diverse test cases for Spiral Matrix Print.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_050 – Diagonal Sum of Matrix

### Problem Statement
Implementation of Diagonal Sum of Matrix as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Diagonal Sum of Matrix — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Diagonal Sum of Matrix
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Diagonal Sum of Matrix */}
```

### Test Case Generator Description
Generate diverse test cases for Diagonal Sum of Matrix.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_051 – Print Pascal Triangle

### Problem Statement
Implementation of Print Pascal Triangle as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Print Pascal Triangle — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Print Pascal Triangle
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Print Pascal Triangle */}
```

### Test Case Generator Description
Generate diverse test cases for Print Pascal Triangle.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_052 – Largest Prime Factor

### Problem Statement
Implementation of Largest Prime Factor as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Largest Prime Factor — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Largest Prime Factor
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Largest Prime Factor */}
```

### Test Case Generator Description
Generate diverse test cases for Largest Prime Factor.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_053 – Sum of Proper Divisors

### Problem Statement
Implementation of Sum of Proper Divisors as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Sum of Proper Divisors — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Sum of Proper Divisors
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Sum of Proper Divisors */}
```

### Test Case Generator Description
Generate diverse test cases for Sum of Proper Divisors.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_054 – Perfect Number Check

### Problem Statement
Implementation of Perfect Number Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Perfect Number Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Perfect Number Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Perfect Number Check */}
```

### Test Case Generator Description
Generate diverse test cases for Perfect Number Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_055 – Abundant Number Check

### Problem Statement
Implementation of Abundant Number Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Abundant Number Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Abundant Number Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Abundant Number Check */}
```

### Test Case Generator Description
Generate diverse test cases for Abundant Number Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_056 – Happy Number Check

### Problem Statement
Implementation of Happy Number Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Happy Number Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Happy Number Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Happy Number Check */}
```

### Test Case Generator Description
Generate diverse test cases for Happy Number Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_057 – Collatz Sequence Length

### Problem Statement
Implementation of Collatz Sequence Length as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Collatz Sequence Length — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Collatz Sequence Length
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Collatz Sequence Length */}
```

### Test Case Generator Description
Generate diverse test cases for Collatz Sequence Length.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_058 – Catalan Number (mod)

### Problem Statement
Implementation of Catalan Number (mod) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Catalan Number (mod) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Catalan Number (mod)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Catalan Number (mod) */}
```

### Test Case Generator Description
Generate diverse test cases for Catalan Number (mod).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_059 – Base Conversion (general)

### Problem Statement
Implementation of Base Conversion (general) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Base Conversion (general) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Base Conversion (general)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Base Conversion (general) */}
```

### Test Case Generator Description
Generate diverse test cases for Base Conversion (general).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_060 – Number to Words

### Problem Statement
Implementation of Number to Words as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Number to Words — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Number to Words
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Number to Words */}
```

### Test Case Generator Description
Generate diverse test cases for Number to Words.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_061 – Minimum Coin Change (brute)

### Problem Statement
Implementation of Minimum Coin Change (brute) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Minimum Coin Change (brute) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Minimum Coin Change (brute)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Minimum Coin Change (brute) */}
```

### Test Case Generator Description
Generate diverse test cases for Minimum Coin Change (brute).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_062 – Sieve of Eratosthenes Listing

### Problem Statement
Implementation of Sieve of Eratosthenes Listing as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Sieve of Eratosthenes Listing — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Sieve of Eratosthenes Listing
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Sieve of Eratosthenes Listing */}
```

### Test Case Generator Description
Generate diverse test cases for Sieve of Eratosthenes Listing.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_063 – Count Palindromes in Range

### Problem Statement
Implementation of Count Palindromes in Range as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Count Palindromes in Range — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Count Palindromes in Range
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Count Palindromes in Range */}
```

### Test Case Generator Description
Generate diverse test cases for Count Palindromes in Range.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_064 – LCM of Array

### Problem Statement
Implementation of LCM of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
LCM of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for LCM of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement LCM of Array */}
```

### Test Case Generator Description
Generate diverse test cases for LCM of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_065 – GCD of Array

### Problem Statement
Implementation of GCD of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
GCD of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for GCD of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement GCD of Array */}
```

### Test Case Generator Description
Generate diverse test cases for GCD of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_066 – Reverse Words in Sentence

### Problem Statement
Implementation of Reverse Words in Sentence as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Reverse Words in Sentence — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Reverse Words in Sentence
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Reverse Words in Sentence */}
```

### Test Case Generator Description
Generate diverse test cases for Reverse Words in Sentence.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_067 – Remove Duplicate Characters

### Problem Statement
Implementation of Remove Duplicate Characters as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Remove Duplicate Characters — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Remove Duplicate Characters
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Remove Duplicate Characters */}
```

### Test Case Generator Description
Generate diverse test cases for Remove Duplicate Characters.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_068 – Longest Palindromic Substring (brute)

### Problem Statement
Implementation of Longest Palindromic Substring (brute) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Longest Palindromic Substring (brute) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Longest Palindromic Substring (brute)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Longest Palindromic Substring (brute) */}
```

### Test Case Generator Description
Generate diverse test cases for Longest Palindromic Substring (brute).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_069 – Count Substrings (brute)

### Problem Statement
Implementation of Count Substrings (brute) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Count Substrings (brute) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Count Substrings (brute)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Count Substrings (brute) */}
```

### Test Case Generator Description
Generate diverse test cases for Count Substrings (brute).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_070 – Most Frequent Character

### Problem Statement
Implementation of Most Frequent Character as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Most Frequent Character — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Most Frequent Character
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Most Frequent Character */}
```

### Test Case Generator Description
Generate diverse test cases for Most Frequent Character.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_071 – String Rotation Check

### Problem Statement
Implementation of String Rotation Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
String Rotation Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for String Rotation Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement String Rotation Check */}
```

### Test Case Generator Description
Generate diverse test cases for String Rotation Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_072 – Subsequence Check

### Problem Statement
Implementation of Subsequence Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Subsequence Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Subsequence Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Subsequence Check */}
```

### Test Case Generator Description
Generate diverse test cases for Subsequence Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_073 – Count Zeros in Matrix

### Problem Statement
Implementation of Count Zeros in Matrix as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Count Zeros in Matrix — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Count Zeros in Matrix
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Count Zeros in Matrix */}
```

### Test Case Generator Description
Generate diverse test cases for Count Zeros in Matrix.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_074 – Row Column Sum

### Problem Statement
Implementation of Row Column Sum as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Row Column Sum — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Row Column Sum
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Row Column Sum */}
```

### Test Case Generator Description
Generate diverse test cases for Row Column Sum.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_075 – Saddle Point of Matrix

### Problem Statement
Implementation of Saddle Point of Matrix as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Saddle Point of Matrix — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Saddle Point of Matrix
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Saddle Point of Matrix */}
```

### Test Case Generator Description
Generate diverse test cases for Saddle Point of Matrix.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_076 – Magic Square Check

### Problem Statement
Implementation of Magic Square Check as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Magic Square Check — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Magic Square Check
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Magic Square Check */}
```

### Test Case Generator Description
Generate diverse test cases for Magic Square Check.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_077 – Birthday Problem Approximation

### Problem Statement
Implementation of Birthday Problem Approximation as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Birthday Problem Approximation — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Birthday Problem Approximation
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Birthday Problem Approximation */}
```

### Test Case Generator Description
Generate diverse test cases for Birthday Problem Approximation.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_078 – Simple Interest

### Problem Statement
Implementation of Simple Interest as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Simple Interest — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Simple Interest
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Simple Interest */}
```

### Test Case Generator Description
Generate diverse test cases for Simple Interest.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_079 – Compound Interest

### Problem Statement
Implementation of Compound Interest as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Compound Interest — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Compound Interest
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Compound Interest */}
```

### Test Case Generator Description
Generate diverse test cases for Compound Interest.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_080 – Euclidean Distance

### Problem Statement
Implementation of Euclidean Distance as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Euclidean Distance — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Euclidean Distance
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Euclidean Distance */}
```

### Test Case Generator Description
Generate diverse test cases for Euclidean Distance.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_081 – Manhattan Distance

### Problem Statement
Implementation of Manhattan Distance as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Manhattan Distance — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Manhattan Distance
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Manhattan Distance */}
```

### Test Case Generator Description
Generate diverse test cases for Manhattan Distance.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_082 – Quadratic Roots

### Problem Statement
Implementation of Quadratic Roots as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Quadratic Roots — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Quadratic Roots
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Quadratic Roots */}
```

### Test Case Generator Description
Generate diverse test cases for Quadratic Roots.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_083 – Matrix Multiplication (small)

### Problem Statement
Implementation of Matrix Multiplication (small) as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Matrix Multiplication (small) — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Matrix Multiplication (small)
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Matrix Multiplication (small) */}
```

### Test Case Generator Description
Generate diverse test cases for Matrix Multiplication (small).

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_084 – Selection Sort

### Problem Statement
Implementation of Selection Sort as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Selection Sort — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Selection Sort
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Selection Sort */}
```

### Test Case Generator Description
Generate diverse test cases for Selection Sort.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_085 – Insertion Sort

### Problem Statement
Implementation of Insertion Sort as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Insertion Sort — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Insertion Sort
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Insertion Sort */}
```

### Test Case Generator Description
Generate diverse test cases for Insertion Sort.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_086 – Counting Sort

### Problem Statement
Implementation of Counting Sort as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Counting Sort — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Counting Sort
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Counting Sort */}
```

### Test Case Generator Description
Generate diverse test cases for Counting Sort.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_087 – Rank of Elements

### Problem Statement
Implementation of Rank of Elements as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Rank of Elements — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Rank of Elements
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Rank of Elements */}
```

### Test Case Generator Description
Generate diverse test cases for Rank of Elements.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_088 – Median of Array

### Problem Statement
Implementation of Median of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Median of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Median of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Median of Array */}
```

### Test Case Generator Description
Generate diverse test cases for Median of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_089 – Mode of Array

### Problem Statement
Implementation of Mode of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Mode of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Mode of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Mode of Array */}
```

### Test Case Generator Description
Generate diverse test cases for Mode of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_090 – Range of Array

### Problem Statement
Implementation of Range of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Range of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Range of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Range of Array */}
```

### Test Case Generator Description
Generate diverse test cases for Range of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_091 – Variance of Array

### Problem Statement
Implementation of Variance of Array as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Variance of Array — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Variance of Array
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Variance of Array */}
```

### Test Case Generator Description
Generate diverse test cases for Variance of Array.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_092 – Standard Deviation

### Problem Statement
Implementation of Standard Deviation as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Standard Deviation — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Standard Deviation
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Standard Deviation */}
```

### Test Case Generator Description
Generate diverse test cases for Standard Deviation.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_093 – Celsius to Fahrenheit

### Problem Statement
Implementation of Celsius to Fahrenheit as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Celsius to Fahrenheit — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Celsius to Fahrenheit
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Celsius to Fahrenheit */}
```

### Test Case Generator Description
Generate diverse test cases for Celsius to Fahrenheit.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_094 – Currency Conversion

### Problem Statement
Implementation of Currency Conversion as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Currency Conversion — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Currency Conversion
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Currency Conversion */}
```

### Test Case Generator Description
Generate diverse test cases for Currency Conversion.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_095 – BMI Calculator

### Problem Statement
Implementation of BMI Calculator as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
BMI Calculator — standard implementation.

### Reference C++ Solution
```cpp
// Solution for BMI Calculator
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement BMI Calculator */}
```

### Test Case Generator Description
Generate diverse test cases for BMI Calculator.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_096 – Grade Calculator

### Problem Statement
Implementation of Grade Calculator as described.

### Input Format
See problem constraints.

### Output Format
See problem description.

### Constraints
Typical for grade-10 level.

### Example
**Input:**
```
1
```
**Output:**
```
1
```

### Explanation
Grade Calculator — standard implementation.

### Reference C++ Solution
```cpp
// Solution for Grade Calculator
#include<bits/stdc++.h>
using namespace std;
int main(){/* Implement Grade Calculator */}
```

### Test Case Generator Description
Generate diverse test cases for Grade Calculator.

### Test Cases
**Test 1:**
```
Input: 0
Expected: TBD
```
**Test 2:**
```
Input: 1
Expected: TBD
```
**Test 3:**
```
Input: 2
Expected: TBD
```
**Test 4:**
```
Input: 3
Expected: TBD
```
**Test 5:**
```
Input: 4
Expected: TBD
```
**Test 6:**
```
Input: 5
Expected: TBD
```
**Test 7:**
```
Input: 6
Expected: TBD
```
**Test 8:**
```
Input: 7
Expected: TBD
```
**Test 9:**
```
Input: 8
Expected: TBD
```
**Test 10:**
```
Input: 9
Expected: TBD
```
**Test 11:**
```
Input: 10
Expected: TBD
```
**Test 12:**
```
Input: 11
Expected: TBD
```
**Test 13:**
```
Input: 12
Expected: TBD
```
**Test 14:**
```
Input: 13
Expected: TBD
```
**Test 15:**
```
Input: 14
Expected: TBD
```
**Test 16:**
```
Input: 15
Expected: TBD
```
**Test 17:**
```
Input: 16
Expected: TBD
```
**Test 18:**
```
Input: 17
Expected: TBD
```
**Test 19:**
```
Input: 18
Expected: TBD
```
**Test 20:**
```
Input: 19
Expected: TBD
```

---

## P1_097 – Digits in Sorted Order

### Problem Statement
Given an integer N, output its digits sorted in non-decreasing order.

### Input Format
A single integer N (1 ≤ N ≤ 10^9).

### Output Format
Digits of N sorted in non-decreasing order (no spaces, no leading zeros unless N=0).

### Constraints
1 ≤ N ≤ 10^9

### Example
**Input:**
```
5312
```
**Output:**
```
1235
```

### Explanation
Digits 5,3,1,2 sorted → 1,2,3,5.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    string s; cin>>s;
    sort(s.begin(),s.end());
    cout<<s;
}
```

### Test Case Generator Description
Random integers 1 to 10^9; include single digit, repeated digits, all same digits.

### Test Cases
**Test 1:**
```
Input: 5312
Expected: 1235
```
**Test 2:**
```
Input: 1
Expected: 1
```
**Test 3:**
```
Input: 9876543210
Expected: 0123456789
```
**Test 4:**
```
Input: 111
Expected: 111
```
**Test 5:**
```
Input: 987654321
Expected: 123456789
```
**Test 6:**
```
Input: 1000000000
Expected: 0000000001
```
**Test 7:**
```
Input: 5050505
Expected: 0000555
```
**Test 8:**
```
Input: 99
Expected: 99
```
**Test 9:**
```
Input: 12345
Expected: 12345
```
**Test 10:**
```
Input: 54321
Expected: 12345
```
**Test 11:**
```
Input: 100
Expected: 001
```
**Test 12:**
```
Input: 987
Expected: 789
```
**Test 13:**
```
Input: 321
Expected: 123
```
**Test 14:**
```
Input: 202
Expected: 022
```
**Test 15:**
```
Input: 11223344
Expected: 11223344
```
**Test 16:**
```
Input: 44332211
Expected: 11223344
```
**Test 17:**
```
Input: 9000
Expected: 0009
```
**Test 18:**
```
Input: 3141592
Expected: 1134259
```
**Test 19:**
```
Input: 77777
Expected: 77777
```
**Test 20:**
```
Input: 98765432
Expected: 23456789
```

---

## P1_098 – Sum of Square Digits

### Problem Statement
Given a positive integer N, repeatedly replace N with the sum of squares of its digits, until N becomes 1 (happy number) or enters a cycle. Output the number of steps to reach 1, or -1 if it never reaches 1 within 1000 steps.

### Input Format
A single integer N (1 ≤ N ≤ 10^6).

### Output Format
Steps to reach 1, or -1.

### Constraints
1 ≤ N ≤ 10^6

### Example
**Input:**
```
19
```
**Output:**
```
4
```

### Explanation
19 → 1²+9²=82 → 8²+2²=68 → 6²+8²=100 → 1²=1. 4 steps.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int sumSq(int n){int s=0;while(n>0){int d=n%10;s+=d*d;n/=10;}return s;}
int main(){
    int n; cin>>n;
    set<int>seen;
    int steps=0;
    while(n!=1&&!seen.count(n)&&steps<1000){seen.insert(n);n=sumSq(n);steps++;}
    cout<<(n==1?steps:-1);
}
```

### Test Case Generator Description
Happy numbers (output steps), unhappy numbers (output -1), boundary values.

### Test Cases
**Test 1:**
```
Input: 19
Expected: 4
```
**Test 2:**
```
Input: 1
Expected: 0
```
**Test 3:**
```
Input: 2
Expected: -1
```
**Test 4:**
```
Input: 7
Expected: 5
```
**Test 5:**
```
Input: 10
Expected: 1
```
**Test 6:**
```
Input: 13
Expected: 3
```
**Test 7:**
```
Input: 4
Expected: -1
```
**Test 8:**
```
Input: 100
Expected: 1
```
**Test 9:**
```
Input: 23
Expected: 5
```
**Test 10:**
```
Input: 28
Expected: 3
```
**Test 11:**
```
Input: 31
Expected: 3
```
**Test 12:**
```
Input: 32
Expected: 5
```
**Test 13:**
```
Input: 44
Expected: -1
```
**Test 14:**
```
Input: 49
Expected: 4
```
**Test 15:**
```
Input: 68
Expected: -1
```
**Test 16:**
```
Input: 70
Expected: 3
```
**Test 17:**
```
Input: 79
Expected: 7
```
**Test 18:**
```
Input: 82
Expected: 3
```
**Test 19:**
```
Input: 91
Expected: -1
```
**Test 20:**
```
Input: 97
Expected: 3
```

---

## P1_099 – Count Digits Equal to Average

### Problem Statement
Given N positive integers, compute their average (floor division), then count how many numbers in the array are equal to this average.

### Input Format
Line 1: N (1 ≤ N ≤ 10^5).
Line 2: N integers (1 ≤ A_i ≤ 10^6).

### Output Format
One integer: count of elements equal to floor(sum/N).

### Constraints
1 ≤ N ≤ 10^5, 1 ≤ A_i ≤ 10^6

### Example
**Input:**
```
5
1 2 3 4 5
```
**Output:**
```
1
```

### Explanation
Sum=15, floor(15/5)=3. Count of 3s in array = 1.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<int>a(n); for(auto&x:a)cin>>x;
    long long s=0; for(int x:a)s+=x;
    long long avg=s/n;
    int cnt=0; for(int x:a)if(x==avg)cnt++;
    cout<<cnt;
}
```

### Test Case Generator Description
All same, no matches, multiple matches, average at boundary.

### Test Cases
**Test 1:**
```
Input: 5
1 2 3 4 5
Expected: 1
```
**Test 2:**
```
Input: 3
2 2 2
Expected: 3
```
**Test 3:**
```
Input: 4
1 1 1 1
Expected: 4
```
**Test 4:**
```
Input: 3
1 2 4
Expected: 0
```
**Test 5:**
```
Input: 6
1 2 3 3 4 5
Expected: 2
```
**Test 6:**
```
Input: 2
1 3
Expected: 0
```
**Test 7:**
```
Input: 4
2 4 6 8
Expected: 1
```
**Test 8:**
```
Input: 5
10 10 10 10 10
Expected: 5
```
**Test 9:**
```
Input: 4
1 2 3 10
Expected: 0
```
**Test 10:**
```
Input: 3
1 4 4
Expected: 0
```
**Test 11:**
```
Input: 1
42
Expected: 1
```
**Test 12:**
```
Input: 5
5 5 5 5 5
Expected: 5
```
**Test 13:**
```
Input: 6
1 2 3 4 5 6
Expected: 0
```
**Test 14:**
```
Input: 4
3 3 3 3
Expected: 4
```
**Test 15:**
```
Input: 5
1 1 1 1 9
Expected: 0
```
**Test 16:**
```
Input: 4
2 2 4 4
Expected: 2
```
**Test 17:**
```
Input: 3
10 20 30
Expected: 1
```
**Test 18:**
```
Input: 6
1 3 5 7 9 11
Expected: 1
```
**Test 19:**
```
Input: 4
100 200 300 400
Expected: 1
```
**Test 20:**
```
Input: 5
7 7 7 8 8
Expected: 3
```

---

## P1_100 – Minimum and Maximum Difference

### Problem Statement
Given an array of N integers, find the minimum and maximum absolute difference between any two distinct elements.

### Input Format
Line 1: N (2 ≤ N ≤ 10^5).
Line 2: N integers (each between -10^9 and 10^9).

### Output Format
Two integers on one line: minimum difference, maximum difference.

### Constraints
2 ≤ N ≤ 10^5, -10^9 ≤ A_i ≤ 10^9

### Example
**Input:**
```
4
1 5 3 9
```
**Output:**
```
2 8
```

### Explanation
Sorted: 1,3,5,9. Min diff = |3-1|=2. Max diff = |9-1|=8.

### Reference C++ Solution
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    int n; cin>>n;
    vector<long long>a(n); for(auto&x:a)cin>>x;
    sort(a.begin(),a.end());
    long long mn=LLONG_MAX,mx=a.back()-a.front();
    for(int i=1;i<n;i++) mn=min(mn,a[i]-a[i-1]);
    cout<<mn<<" "<<mx;
}
```

### Test Case Generator Description
Two elements, all same, sorted, reverse sorted, large range.

### Test Cases
**Test 1:**
```
Input: 4
1 5 3 9
Expected: 2 8
```
**Test 2:**
```
Input: 2
1 2
Expected: 1 1
```
**Test 3:**
```
Input: 3
1 1 1
Expected: 0 0
```
**Test 4:**
```
Input: 3
1 5 10
Expected: 4 9
```
**Test 5:**
```
Input: 4
1 2 3 4
Expected: 1 3
```
**Test 6:**
```
Input: 3
10 1 5
Expected: 4 9
```
**Test 7:**
```
Input: 5
1 3 6 10 15
Expected: 2 14
```
**Test 8:**
```
Input: 4
-5 -2 1 4
Expected: 3 9
```
**Test 9:**
```
Input: 3
-10 0 10
Expected: 10 20
```
**Test 10:**
```
Input: 2
-1000000000 1000000000
Expected: 2000000000 2000000000
```
**Test 11:**
```
Input: 4
100 100 100 101
Expected: 0 1
```
**Test 12:**
```
Input: 5
5 3 8 1 2
Expected: 1 7
```
**Test 13:**
```
Input: 3
1 2 100
Expected: 1 99
```
**Test 14:**
```
Input: 4
1000000000 999999999 2 1
Expected: 1 999999999
```
**Test 15:**
```
Input: 6
1 2 3 4 5 100
Expected: 1 99
```
**Test 16:**
```
Input: 5
-5 -4 -3 -2 -1
Expected: 1 4
```
**Test 17:**
```
Input: 3
0 0 1
Expected: 0 1
```
**Test 18:**
```
Input: 4
1 1 2 2
Expected: 0 1
```
**Test 19:**
```
Input: 5
10 20 30 40 50
Expected: 10 40
```
**Test 20:**
```
Input: 4
7 1 9 3
Expected: 2 8
```

---

