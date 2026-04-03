# 机试可直接默写代码模板

## 说明

- 默认语言：**C++**
- 默认环境：**Dev-C++ / GCC**
- 模板以“能快速写对”为主，优先保证稳定和易默写
- 对 OCR 恢复不完整的题，只保留最稳的通用骨架

---

## 0. 机试通用头文件模板

```cpp
#include <bits/stdc++.h>
using namespace std;
```

---

## 1. 多组输入直到 EOF

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int x, y;
    while (cin >> x >> y) {
        cout << x + y << endl;
    }
    return 0;
}
```

---

## 2. 数字反转：`rev(rev(x) + rev(y))`

```cpp
#include <bits/stdc++.h>
using namespace std;

int revNum(int x) {
    int ans = 0;
    while (x > 0) {
        ans = ans * 10 + x % 10;
        x /= 10;
    }
    return ans;
}

int main() {
    int x, y;
    while (cin >> x >> y) {
        cout << revNum(revNum(x) + revNum(y)) << endl;
    }
    return 0;
}
```

关键词：数字处理、反转函数、EOF 输入。

---

## 3. 第 `k` 小不同元素：`set`

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, k;
    cin >> n >> k;
    set<int> s;
    for (int i = 0; i < n; i++) {
        int x;
        cin >> x;
        s.insert(x);
    }

    if ((int)s.size() < k) {
        cout << -1 << endl;
        return 0;
    }

    auto it = s.begin();
    advance(it, k - 1);
    cout << *it << endl;
    return 0;
}
```

关键词：去重、排序、第 k 小。

---

## 4. 排序去重：`sort + unique`

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];

    sort(a.begin(), a.end());
    a.erase(unique(a.begin(), a.end()), a.end());

    for (int x : a) cout << x << " ";
    cout << endl;
    return 0;
}
```

---

## 5. 结构体排序：分数降序，编号升序

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Student {
    int id;
    int score;
};

int main() {
    int n;
    cin >> n;
    vector<Student> a(n);
    for (int i = 0; i < n; i++) {
        cin >> a[i].id >> a[i].score;
    }

    sort(a.begin(), a.end(), [](const Student &x, const Student &y) {
        if (x.score != y.score) return x.score > y.score;
        return x.id < y.id;
    });

    for (auto &s : a) {
        cout << s.id << " " << s.score << endl;
    }
    return 0;
}
```

关键词：结构体、自定义比较器。

---

## 6. 字符串每三位加逗号

```cpp
#include <bits/stdc++.h>
using namespace std;

string formatNum(string s) {
    string t;
    int cnt = 0;
    for (int i = (int)s.size() - 1; i >= 0; i--) {
        t += s[i];
        cnt++;
        if (cnt == 3 && i != 0) {
            t += ',';
            cnt = 0;
        }
    }
    reverse(t.begin(), t.end());
    return t;
}

int main() {
    string s;
    while (cin >> s && s != "0") {
        cout << formatNum(s) << endl;
    }
    return 0;
}
```

关键词：字符串格式化、从右往左。

---

## 7. 字母后移：`z -> a`

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s;
    cin >> s;
    for (char &c : s) {
        if (c == 'z') c = 'a';
        else c++;
    }
    cout << s << endl;
    return 0;
}
```

关键词：字符模拟。

---

## 8. 统计单词频次（不区分大小写）

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ifstream fin("word.txt");
    map<string, int> cnt;
    string word, t;

    while (fin >> word) {
        t.clear();
        for (char ch : word) {
            if (isalpha((unsigned char)ch)) {
                t += tolower((unsigned char)ch);
            }
        }
        if (!t.empty()) cnt[t]++;
    }

    for (auto &p : cnt) {
        cout << p.first << ":" << p.second << endl;
    }
    return 0;
}
```

关键词：文件、`map`、转小写、去标点。

---

## 9. 二进制转八进制 / 十六进制

```cpp
#include <bits/stdc++.h>
using namespace std;

string binToBase(string s, int groupSize, const string &digits) {
    reverse(s.begin(), s.end());
    while ((int)s.size() % groupSize != 0) s += '0';

    string ans;
    for (int i = 0; i < (int)s.size(); i += groupSize) {
        int val = 0;
        for (int j = groupSize - 1; j >= 0; j--) {
            val = val * 2 + (s[i + j] - '0');
        }
        ans += digits[val];
    }

    while (ans.size() > 1 && ans.back() == '0') ans.pop_back();
    reverse(ans.begin(), ans.end());
    return ans;
}

int main() {
    int t;
    cin >> t;
    while (t--) {
        char type;
        string bin;
        cin >> type >> bin;
        if (type == 'o') cout << binToBase(bin, 3, "01234567") << endl;
        else cout << binToBase(bin, 4, "0123456789ABCDEF") << endl;
    }
    return 0;
}
```

关键词：分组、补零、字符串进制转换。

---

## 10. 阶乘求和

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    long long fact = 1, sum = 0;
    for (int i = 1; i <= n; i++) {
        fact *= i;
        sum += fact;
    }
    cout << sum << endl;
    return 0;
}
```

关键词：边乘边加。

---

## 11. 连续正整数和方案数

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    int ans = 0;
    for (int k = 1; k * (k + 1) / 2 <= n; k++) {
        int t = n - k * (k - 1) / 2;
        if (t > 0 && t % k == 0) ans++;
    }
    cout << ans << endl;
    return 0;
}
```

关键词：枚举长度、等差数列。

---

## 12. 合成金属：`min(m / a, n / b)`

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int t;
    cin >> t;
    while (t--) {
        long long m, n, a, b;
        cin >> m >> n >> a >> b;
        cout << min(m / a, n / b) << endl;
    }
    return 0;
}
```

关键词：简单数学、木桶短板。

---

## 13. 环形不相邻组合

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    bool first = true;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (j == i + 1) continue;
            if (i == 0 && j == n - 1) continue;
            if (!first) cout << " ";
            cout << char('A' + i) << char('A' + j);
            first = false;
        }
    }
    cout << endl;
    return 0;
}
```

关键词：枚举、环、首尾相邻特判。

---

## 14. 网格路径 DP（带障碍）

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<vector<int>> g(n, vector<int>(n));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cin >> g[i][j];
        }
    }

    vector<vector<long long>> dp(n, vector<long long>(n, 0));
    if (g[0][0] == 0) dp[0][0] = 1;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (g[i][j] == 1) {
                dp[i][j] = 0;
                continue;
            }
            if (i > 0) dp[i][j] += dp[i - 1][j];
            if (j > 0) dp[i][j] += dp[i][j - 1];
        }
    }

    cout << dp[n - 1][n - 1] << endl;
    return 0;
}
```

关键词：二维 DP、障碍格。

---

## 15. 区间 DP：粉刷墙 / Strange Printer

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    string s;
    cin >> s;
    int n = s.size();
    vector<vector<int>> dp(n, vector<int>(n, 0));

    for (int i = 0; i < n; i++) dp[i][i] = 1;

    for (int len = 2; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = dp[i + 1][j] + 1;
            for (int k = i + 1; k <= j; k++) {
                if (s[i] == s[k]) {
                    int val = dp[i][k - 1] + (k + 1 <= j ? dp[k + 1][j] : 0);
                    dp[i][j] = min(dp[i][j], val);
                }
            }
        }
    }

    cout << dp[0][n - 1] << endl;
    return 0;
}
```

关键词：区间 DP、合并相同字符。

---

## 16. DFS + 记忆化：桃子题

```cpp
#include <bits/stdc++.h>
using namespace std;

unordered_map<int, int> memo;

int dfs(int n) {
    if (n <= 2) return 1;
    if (memo.count(n)) return memo[n];

    int ans = 0;
    for (int a = 1; a <= n - 2; a++) {
        for (int b = a; b <= n - a - 1; b++) {
            int c = n - a - b;
            if (b > c) break;
            ans = max(ans, 1 + dfs(b));
        }
    }
    return memo[n] = ans;
}

int main() {
    int n;
    cin >> n;
    cout << dfs(n) << endl;
    return 0;
}
```

关键词：搜索、记忆化、枚举拆分。

---

## 17. 多边形面积：鞋带公式

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<double> x(n), y(n);
    for (int i = 0; i < n; i++) cin >> x[i] >> y[i];

    double sum = 0;
    for (int i = 0; i < n; i++) {
        int j = (i + 1) % n;
        sum += x[i] * y[j] - y[i] * x[j];
    }

    cout << fixed << setprecision(2) << fabs(sum) / 2.0 << endl;
    return 0;
}
```

关键词：计算几何、保留两位小数。

---

## 18. 位运算：无符号 32 位循环左移 / 右移

```cpp
#include <bits/stdc++.h>
using namespace std;

uint32_t rotl32(uint32_t x, unsigned s) {
    s %= 32;
    if (s == 0) return x;
    return (x << s) | (x >> (32 - s));
}

uint32_t rotr32(uint32_t x, unsigned s) {
    s %= 32;
    if (s == 0) return x;
    return (x >> s) | (x << (32 - s));
}

int main() {
    uint32_t num;
    unsigned shift;
    string dir;
    cin >> num >> shift >> dir;
    if (dir == "left") cout << rotl32(num, shift) << endl;
    else cout << rotr32(num, shift) << endl;
    return 0;
}
```

关键词：位运算、边界值 `shift == 0`。

---

## 19. 递归判断序列能否构成 BST 前序遍历

```cpp
#include <bits/stdc++.h>
using namespace std;

bool check(const vector<int> &pre, int l, int r) {
    if (l >= r) return true;
    int root = pre[l];
    int k = l + 1;
    while (k <= r && pre[k] < root) k++;
    for (int i = k; i <= r; i++) {
        if (pre[i] < root) return false;
    }
    return check(pre, l + 1, k - 1) && check(pre, k, r);
}

int main() {
    vector<int> pre;
    int x;
    while (cin >> x) pre.push_back(x);
    if (pre.empty()) {
        cout << "Yes" << endl;
        return 0;
    }
    cout << (check(pre, 0, (int)pre.size() - 1) ? "Yes" : "No") << endl;
    return 0;
}
```

关键词：BST、前序遍历、递归分治。

---

## 20. 斐波那契通用模板

```cpp
#include <bits/stdc++.h>
using namespace std;

long long fib(int n) {
    if (n <= 2) return 1;
    long long a = 1, b = 1;
    for (int i = 3; i <= n; i++) {
        long long c = a + b;
        a = b;
        b = c;
    }
    return b;
}

int main() {
    int n;
    cin >> n;
    cout << fib(n) << endl;
    return 0;
}
```

关键词：递推、斐波那契。

---

## 21. 点阵识别 A / H 骨架

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isA(const vector<string> &g) {
    // 按题目样例补规则：
    // A 一般顶部收尖，中间有横杠；
    // H 一般左右竖线，中间横杠，顶部不收尖。
    return true;
}

int main() {
    int T;
    cin >> T;
    for (int tc = 1; tc <= T; tc++) {
        int n, m;
        cin >> n >> m;
        vector<string> g(n);
        for (int i = 0; i < n; i++) cin >> g[i];
        cout << "Case " << tc << " is " << (isA(g) ? 'A' : 'H') << "!" << endl;
    }
    return 0;
}
```

关键词：规则识别、骨架模板。

---

## 22. 最后速记建议

- **先背短模板**：字符模拟、排序、DP、位运算
- **输入输出要熟**：很多题不难，慢在 IO 处理
- **题意不完整时**：优先写稳定主逻辑，不要过度猜题
