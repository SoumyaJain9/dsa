## problem
leet-> 215 
to find the kth largest element using min heap 
## code 
```
class Solution {
    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> pq=new PriorityQueue<>();
        for (int num:nums){
            pq.offer(num);
            if (pq.size()>k){
                pq.poll();
            }
        }
        return pq.peek();  
    }
}
```
