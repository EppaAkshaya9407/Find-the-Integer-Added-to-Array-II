# Find-the-Integer-Added-to-Array-II
class Solution:
    def minimumAddedInteger(self, nums1: List[int], nums2: List[int]) -> int:
        a=sorted(nums1)
        b=sorted(nums2)
        n=len(a)
        m=len(b)
        for i in range(2,-1,-1):
            x=b[0]-a[i]
            j=0
            for k in range(n):
                if j<m and a[k]+x==b[j]:
                    j+=1
            if j==m:
                return x
