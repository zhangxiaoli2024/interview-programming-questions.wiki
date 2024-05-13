
**题目：**

给你一个字符串 s ，请你反转字符串中单词的顺序。

单词 是由非空格字符组成的字符串。s 中使用至少一个空格将字符串中的 单词 分隔开。

返回 单词 顺序颠倒且 单词 之间用单个空格连接的结果字符串。

注意：输入字符串 s中可能会存在前导空格、尾随空格或者单词间的多个空格。返回的结果字符串中，单词间应当仅用单个空格分隔，且不包含任何额外的空格。

**输入描述：**
一个包含多个单词和空格字符串。


**输出描述：**
一个包含单词和空格字符串。

**用例 1：**

输入：s = "the sky is blue"

输出："blue is sky the"

说明：无

**用例 2：**

输入：s = "  hello world  "

输出："world hello"

说明：反转后的字符串中不能存在前导空格和尾随空格。


示例代码：
```

// 去除字符串中多余空格
void func(char* str) {
    // i用来寻找符合要求的字符
    // j用来修改
    // 最后再加上'\0'
    int i = 0;
    int j = 0;
    while (str[i] == ' ') {
        i++;
    }
    for (i; str[i] != '\0'; i++) {
        if (str[i] == ' ' && (str[i + 1] == ' ' || str[i + 1] == '\0')) {
            continue;
        }
        str[j++] = str[i];
    }
    str[j] = '\0';
}
// 反转整个字符串
void reverse(char* str) {
    int len = strlen(str);
    int i = 0;
    int j = len - 1;
    while (i < j) {
        char temp = str[i];
        str[i++] = str[j];
        str[j--] = temp;
    }
}
// 反转字符串中的每一个单词
void reverseWord(char* str) {
    int len = strlen(str);
    int begin = 0;
    for (int i = 0; i <= len; i++) {
        if (str[i] == ' ' || str[i] == '\0') {
            int end = i - 1;
            while (begin < end) {
                char temp = str[begin];
                str[begin++] = str[end];
                str[end--] = temp;
            }
            begin = i + 1;
        }
    }
}

char* reverseWords(char* s) {
    func(s);
    reverse(s);
    reverseWord(s);
    return s;
}

/*
int main() {
    char str[100] = " hello world! ";
    reverseWords(str);
}
*/
```

