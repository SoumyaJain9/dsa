## problem 383
leet -> 383 tell is ransomnote can be prepared from magazine or not 
## my approach 
```
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        char[] cr= ransomNote.toCharArray();
        char[] cm= magazine.toCharArray();
        Arrays.sort(cr);
        Arrays.sort(cm);
        int i=0;
        int j=0;
        while(i<cr.length && j<cm.length){
            if (cr[i]==cm[j]){
                i++;
                j++;
            }else if (cr[i]>cm[j]){
                j++;
            }else{
                return false;
            }
        }
        return i==cr.length;
    }
}
```
## gpt approach 
```
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        HashMap<Character,Integer> map= new HashMap<>();
        for (int i=0;i<magazine.length();i++){
            char ch = magazine.charAt(i);
            map.put(ch,map.getOrDefault(ch,0)+1);
        }
        for (int i=0;i<ransomNote.length();i++){
            char bh= ransomNote.charAt(i);
            if (!map.containsKey(bh)||map.get(bh)==0){
                return false;
            }
            map.put(bh,map.get(bh)-1);
        }
        return true;
    }
}
```
