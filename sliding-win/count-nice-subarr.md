## problem 
leet -> 1248 
count the num of nice subarrays which m eans count the num of subarrays with given number of odd numbers 
## code 
```
class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        return atMost( nums, k)-atMost(nums,k-1);
    }
        public int atMost(int[] nums, int k){
            int left=0;
            int count=0;
            int ans=0;
            for (int right=0;right<nums.length;right++){
                if (nums[right]%2!=0){
                    count++;
                }
                while(count>k){
                    if(nums[left]%2!=0){
                        count--;
                    }
                    left++;
                }
                ans=ans+right-left+1;
            }
            return ans;  
        }
}
```
