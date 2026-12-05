## problme 
leet -> 424
longest repeating character 
##wrong code i did for only A and B strings 
```
class Solution {
    public int characterReplacement(String s, int k) {
        int left=0;
        int maxlen=0;
        int as=0;
        int bas=0;
        for (int right=0;right<s.length();right++){
            char ch=s.charAt(right);
            if (ch=='A'){
                as++;
            }else{
                bas++;
            }
            int maxf=Math.max(as,bas);
            while((right-left+1)-maxf>k){
                if (s.charAt(left)=='A'){
                    as--;
                }else{
                    bas--;
                }
                left++;
            }
            maxlen=Math.max(maxlen,right-left+1);
        }
        return maxlen;     
    }
}
```
## correct code for every letter 
```
class Solution {
    public int characterReplacement(String s, int k) {
        int left=0;
        int maxlen=0;
        int maxf=0;
        int[] freq= new int[26];
        for (int right=0;right<s.length();right++){
            char ch=s.charAt(right);
            freq[ch-'A']++;
            maxf=Math.max(maxf,freq[ch-'A']);
            while((right-left+1)-maxf>k){
                freq[s.charAt(left)-'A']--;
                left++;
            }
            maxlen=Math.max(maxlen,right-left+1);
        }
        return maxlen;
    }
}
```
