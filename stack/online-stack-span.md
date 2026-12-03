## problem 
leet-> 901
## code
```
class StockSpanner {
    Stack<int[]> s= new Stack<>();
    public StockSpanner() {
    }
    public int next(int price) {
        int count=1;
        while(!s.isEmpty() && s.peek()[0]<=price){
            count=count+s.pop()[1];
        }
        s.push(new int[]{price,count});
        return count;  
    }
}
```
