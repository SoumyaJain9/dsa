## problem 
leet-> 846
return true if there exists groupSize number of groups and consecutive groupSize number of elements in those groups 
## explaination 
solved with priorityqueue approach 
we maek a hashmap add the frequencies in that and then make a priorityquque then add the unwiue elemtns in that 
then start forming groups and if there does not exist a consecutive element or anything return false 
also 
  if (hand.length % groupSize != 0) return false; 
  we do not need to use this condition in the code as the code will itself rule this out 
## code 
```
class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        PriorityQueue<Integer> pq=new PriorityQueue<>();
        HashMap<Integer,Integer> map=new HashMap<>();
        for (int i=0;i<hand.length;i++){
            if(!map.containsKey(hand[i])){
                pq.offer(hand[i]);
            }
            map.put(hand[i],map.getOrDefault(hand[i],0)+1);
        }
        while(!pq.isEmpty()){
            int first=pq.peek();
            for(int i=0;i<groupSize;i++){
                int curr=first+i;
                if(!map.containsKey(curr)){
                    return false;
                }
                int freq=map.get(curr);
                freq--;
                if(freq==0){
                    map.remove(curr);
                    pq.poll();
                }else{
                    map.put(curr,freq);
                }
            }
        }
        return true;        
    }
}
```
