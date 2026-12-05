## problem 
leet -> 930 
binary subarray with sum 
## code 
```
class Solution {
    public int numSubarraysWithSum(int[] nums, int goal) {
        return atMost(nums,goal)-atMost(nums,goal-1);
    }
    public int atMost(int[] nums, int goal){
        if(goal<0){
            return 0;
        }
        int count=0;
        int n=nums.length;
        int left=0;
        int ans=0;
        for (int right=0;right<n;right++){
            int num=nums[right];
            count=count+num;
            while(count>goal){
                count=count-nums[left];
                left++;
            }
            ans=ans+right-left+1;
        }
        return ans; 
    }
}
```
