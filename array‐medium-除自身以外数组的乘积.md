
**题目：**

给你一个整数数组 nums，返回 数组 answer ，其中 answer[i] 等于 nums 中除 nums[i] 之外其余各元素的乘积 。

题目数据 保证 数组 nums之中任意元素的全部前缀元素和后缀的乘积都在  32 位 整数范围内。

请 不要使用除法，且在 O(n) 时间复杂度内完成此题。



**输入描述：**
一个int数组。


**输出描述：**
符合题目要求int数组。

**用例 1：**

输入： nums = [1,2,3,4]

输出：[24,12,8,6]

**用例 2：**

输入：nums = [-1,1,0,-3,3]

输出：[0,0,9,0,0]

示例代码：
```
#C语言
#构造前、后缀乘积数组

/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
int* productExceptSelf(int* nums, int numsSize, int* returnSize) {
    *returnSize = numsSize;
    int* leftArr = (int*)malloc(numsSize * sizeof(int));
    for (int leftIndex = 0; leftIndex < numsSize; ++leftIndex) {
        if (leftIndex == 0) {
            leftArr[leftIndex] = 1;
        } else {
            leftArr[leftIndex] = leftArr[leftIndex - 1] * nums[leftIndex - 1];
        }
    }

    int* rightArr = (int*)malloc(numsSize * sizeof(int));
    for (int rightIndex = numsSize - 1; rightIndex >= 0; --rightIndex) {
        if (rightIndex == numsSize - 1) {
            rightArr[rightIndex] = 1;
        } else {
            rightArr[rightIndex] =
                rightArr[rightIndex + 1] * nums[rightIndex + 1];
        }
    }
    int* result = (int*)malloc(numsSize * sizeof(int));
    for (int i = 0; i < numsSize; ++i) {
        result[i] = leftArr[i] * rightArr[i];
    }

    return result;
}
```