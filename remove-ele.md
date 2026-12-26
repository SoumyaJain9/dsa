## problme 
leet -> 27
## code
```
class Solution {
    public int removeElement(int[] nums, int val) {
        int n= nums.length;
        int k=0;
        for (int i=0;i<nums.length;i++){
            if(nums[i]==val){
                n--;
            }else{
                nums[k]=nums[i];
                k++;
            }
        }
        return k;
    }
}
```
