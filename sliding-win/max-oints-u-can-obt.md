## problem 
leet-> 1423 
basic idea- find the window in which the sum is min 
## explaination 
the cards not in the window size those will be the points and we neet to find max points 
so -> totalsum-min window sum will be the ans 
## code 
```
class Solution {
    public int maxScore(int[] cardPoints, int k) {
        int left=0;
        int count= cardPoints.length-k;
        int sum=0;
        int c=0;
        int ansum=0;
        int ans=Integer.MAX_VALUE;
        for (int right=0;right<cardPoints.length;right++){
            sum=sum+cardPoints[right];
            c++;
            while(c>count){
                sum=sum-cardPoints[left];
                left++;
                c--;
            } 
            if (c==count){
                ans=Math.min(ans,sum);
            }
            ansum=ansum+cardPoints[right];
        }  
        if (count==0){
            return ansum;
        }
        return ansum-ans; 
    }
}
```
