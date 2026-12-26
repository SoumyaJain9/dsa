## problem 
leet -> 392 
## code 
```
class Solution {
    public boolean isSubsequence(String ss, String tt) {
        int j=0;
        int i=0;
        while(i<ss.length()&&j<tt.length()){
            if(ss.charAt(i)==tt.charAt(j)){
                i++;
            }
            j++;
        }
        return i==ss.length();
    }
}
```
