# Next-Greater-Numerically-Balanced-Number

An integer x is numerically balanced if for every digit d in the number x, there are exactly d occurrences of that digit in x.
Given an integer n, return the smallest numerically balanced number strictly greater than n.

class Solution:
    
    def is_balanced(self, n):

        freq_dict = Counter(str(n))

        for d, f in freq_dict.items():
            
            if(f != int(d)):
                return False
        
        return True
    
    def nextBeautifulNumber(self, n: int) -> int:

        n += 1
        while(not self.is_balanced(n)):
            n += 1
        return n 
        
