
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


























示例代码：
```
#C
#C和C++是同一个思路，只是C需要写排序算法
/*交换两个整形值*/
void mySwap(char *pa, char *pb)
{
    char tmp = *pa;
    *pa = *pb;
    *pb = tmp;
}
/*冒泡排序*/
void bubbleSort(char *arr, int arr_size)
{
    /*isLoop用于指示依次遍历中是否发生元素交换，若没有，则已是有序数列，退出即可*/
    int isLoop = true;
    for (int i = arr_size-1; (true == isLoop) && i > 0; i--)
    {
        isLoop = false;
        for (int j = 0; j < i; j++)
        {
            if (arr[j] > arr[j+1])
            {
                mySwap(&arr[j], &arr[j+1]);
                isLoop = true;
            }
        }
    }
}

char findTheDifference(char * s, char * t){
    int i=0;
    bubbleSort(s, strlen(s)); // 排序
    bubbleSort(t, strlen(t)); // 排序

    for(i=0; i<strlen(s); i++)
    {
        if(s[i] != t[i])  //找到不同，即为所求
        {
            return t[i];
        }
    }

    return t[i]; //前面没找到，说明添加的是最后一位
}
```
```
#C++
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


