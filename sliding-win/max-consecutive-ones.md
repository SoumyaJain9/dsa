## problem
leet -> leet 1004
max consecutive ones with atmost k zero flips 
## code 
```
class Solution {
    public int longestOnes(int[] nums, int k) {
        int left=0;
        int maxlen=0;
        int zero=0;
        for (int right=0;right<nums.length;right++){
            if (nums[right]==0){
                zero++;
            }
            while(zero>k){
                if (nums[left]==0){
                    zero--;
                }
                left++;
            }
            maxlen=Math.max(maxlen,right-left+1);
        }
        return maxlen;
    }
}
```
## explaination 
we need the max len of consecutive ones wheere in we do k 0 flips 
Input: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2
Output: 6
Explanation: [1,1,1,0,0,1,1,1,1,1,1]
so we just start incrementing zero wherever it is and only perfrom decrement when the num of zeros exceed k 
