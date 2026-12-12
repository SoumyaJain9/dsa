## problem 
leet-> 1358 
find the num of substrings that contain a, b and c 
## explaination 
for ans we do ans=ans+left bcz this gives us factorial value all possible substrings to the right 
eg a,a,b,c left =0 right=3 
now as left keeps on incresing we get all the substrings possible 
as it gives us factorial value till right 
## code 
```
class Solution {
    public int numberOfSubstrings(String s) {
        int left=0;
        int ca=0;
        int cb=0;
        int cc=0;
        int ans=0;
        for (int right=0;right<s.length();right++){
            if (s.charAt(right)=='a'){
                ca++;
            }else if (s.charAt(right)=='b'){
                cb++;
            }else if (s.charAt(right)=='c'){
                cc++;
            }
            while(ca>0 && cb>0 && cc>0){
                if (s.charAt(left)=='a'){
                    ca--;
                }else if(s.charAt(left)=='b'){
                    cb--;
                }else if (s.charAt(left)=='c'){
                    cc--;
                }
                left++;
            }
            ans=ans+left;
        }
        return ans;
        
    }
}
```
