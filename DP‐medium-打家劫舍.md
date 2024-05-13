
**题目：**

你是一个专业的小偷，计划偷窃沿街的房屋。每间房内都藏有一定的现金，影响你偷窃的唯一制约因素就是相邻的房屋装有相互连通的防盗系统，如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警。

给定一个代表每个房屋存放金额的非负整数数组，计算你 不触动警报装置的情况下 ，一夜之内能够偷窃到的最高金额。



**输入描述：**
一个int数组。


**输出描述：**
偷窃到的最高金额。

**用例 1：**

输入：[1,2,3,1]

输出：4

说明： 偷窃 1 号房屋 (金额 = 1) ，然后偷窃 3 号房屋 (金额 = 3)。
     偷窃到的最高金额 = 1 + 3 = 4 。

**用例 2：**

输入：[2,7,9,3,1]

输出：12

说明： 偷窃 1 号房屋 (金额 = 2), 偷窃 3 号房屋 (金额 = 9)，接着偷窃 5 号房屋 (金额 = 1)。
     偷窃到的最高金额 = 2 + 9 + 1 = 12。


**示例代码**：
```
#C
int rob(int* nums, int numsSize) {
    return dpRob(numsSize, nums);
}

int dpRob(int n, int* nums) {
    if (n == 1) {
        return nums[n - 1];
    }

    if (n == 2) {
        return max(nums[n - 1], nums[n - 2]);
    }

    int robThis = dpRob(n - 2, nums) + nums[n - 1];
    int notRobThis = dpRob(n - 1, nums);
    return max(robThis, notRobThis);
}

int max(int a, int b) {
    if (a >= b) {
        return a;
    }

    return b;
}
```
```
#C++
class Solution {
public:
    int rob(vector<int>& nums) {
        return dpRob(nums.size(), nums);
    }

    int dpRob(int n, vector<int>& nums) {
        if (n == 1) {
            return nums[n - 1];
        }

        if (n == 2) {
            return std::max(nums[n - 1], nums[n - 2]);
        }

        int robThis = dpRob(n - 2, nums) + nums[n - 1];
        int notRobThis = dpRob(n - 1, nums);
        return std::max(robThis, notRobThis);
    }
};
```