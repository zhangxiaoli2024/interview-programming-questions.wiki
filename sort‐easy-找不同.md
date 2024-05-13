
**题目：**

给定两个字符串 s 和 t ，它们只包含小写字母。

字符串 t 由字符串 s 随机重排，然后在随机位置添加一个字母。

请找出在 t 中被添加的字母。

**输入描述：**
两个字符串。


**输出描述：**
一个字符。

**用例 1：**
输入：s = "abcd", t = "abcde"

输出："e"

说明：'e' 是那个被添加的字母。

**用例 2：**
输入：strs = ["dog","racecar","car"]

输出：""

说明：输入不存在公共前缀。


示例代码：
```
class Solution {
public:
    char findTheDifference(string s, string t) {
        std::sort(s.begin(), s.end());
        std::sort(t.begin(), t.end());

        for(size_t i =0; i < s.length(); ++i) {
            if(s[i] == t[i]) {

            } else {
                return t[i];
            }
        }

        return t[t.length()-1];
    }
};
```


