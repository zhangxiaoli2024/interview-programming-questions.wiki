
**题目：**

编写一个函数来查找字符串数组中的最长公共前缀。

如果不存在公共前缀，返回空字符串 ""。

**输入描述：**
一个字符串数组


**输出描述：**
公共前缀字符串

**用例 1：**
输入：strs = ["flower","flow","flight"]

输出："fl"

说明：无

**用例 2：**
输入：strs = ["dog","racecar","car"]

输出：""

说明：输入不存在公共前缀。

示例代码：
```
#C
char* longestCommonPrefix(char** strs, int strsSize) {
    // 如果字符串数组为空，则返回空字符串
    if (strsSize == 0) {
        char* result = (char*)malloc(1);
        result[0] = '\0';
        return result;
    }

    // 遍历第一个字符串的每个字符
    for (int i = 0; i < strlen(strs[0]); i++) {
        char currentChar = strs[0][i];

        // 检查其他字符串在当前位置是否与第一个字符串匹配
        for (int j = 1; j < strsSize; j++) {
            if (i >= strlen(strs[j]) || strs[j][i] != currentChar) {
                // 如果不匹配，返回当前找到的公共前缀
                char* result = (char*)malloc(i + 1);
                strncpy(result, strs[0], i);
                result[i] = '\0';
                return result;
            }
        }
    }

    // 如果遍历完第一个字符串，返回第一个字符串作为最长公共前缀
    return strs[0];
}

```


