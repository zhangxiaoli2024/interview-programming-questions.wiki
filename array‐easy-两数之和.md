
**题目：**

给定一个整数数组 nums 和一个整数目标值 target，请你在该数组中找出 和为目标值 target  的那 两个 整数，并返回它们的数组下标。

你可以假设每种输入只会对应一个答案。但是，数组中同一个元素在答案里不能重复出现。

你可以按任意顺序返回答案。


**输入描述：**
一个int数组。


**输出描述：**
符合要求的数组下标。

**用例 1：**

输入：nums = [2,7,11,15], target = 9

输出：[0,1]

说明： 因为 nums[0] + nums[1] == 9 ，返回 [0, 1]。

示例代码：
```
#C
/**
 * Note: The returned array must be malloced, assume caller calls free().
 */
int* twoSum(int* nums, int numsSize, int target, int* returnSize) {
    for(int i =0; i < numsSize; ++i) {
        int firstElement = nums[i];
        for(int j = i+1; j < numsSize; ++j) {
            if((firstElement + nums[j]) == target) {
                *returnSize = 2;
                int *ptr = NULL;
                ptr = (int*)malloc(2 * sizeof(int));
                ptr[0] = i;
                ptr[1] = j;
                return ptr;
            }
        }
    }

    return NULL;
}
```