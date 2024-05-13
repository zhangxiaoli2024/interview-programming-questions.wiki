
**题目：**

给定一个包含红色、白色和蓝色、共 n 个元素的数组 nums ，原地（原地算法（in-place algorithm）是一种使用小的，固定数量的额外之空间来转换资料的算法。）对它们进行排序，使得相同颜色的元素相邻，并按照红色、白色、蓝色顺序排列。

我们使用整数 0、 1 和 2 分别表示红色、白色和蓝色。

必须在不使用库内置的 sort 函数的情况下解决这个问题。



**输入描述：**
一个int数组。


**输出描述：**
符合题目要求int数组。

**用例 1：**

输入：nums = [2,0,2,1,1,0]

输出：[0,0,1,1,2,2]

**用例 2：**

输入：nums = [2,0,1]

输出：[0,1,2]

示例代码：
```
#C语言
void sortColors(int* nums, int numsSize) {
    int a = 0, b = 0, c = 0, i;
    for (i = 0; i < numsSize; i++) {
        if (nums[i] == 0) {
            a++;
        } else if (nums[i] == 1) {
            b++;
        } else if (nums[i] == 2) {
            c++;
        }
    }
    for (i = 0; i < a; i++) {
        nums[i] = 0;
    }
    for (i = a; i < a + b; i++) {
        nums[i] = 1;
    }
    for (i = a + b; i < a + b + c; i++) {
        nums[i] = 2;
    }
}
```