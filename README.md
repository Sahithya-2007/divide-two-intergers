# divide-two-intergers
class Solution(object):  def divide(self,a,b):   M,m=2**31-1,-2**31   if a==m and b==-1:return M   n=(a&lt;0)!=(b&lt;0)   a,b=abs(a),abs(b);q=0   while a>=b:    t,c=b,1    while a>=(t&lt;&lt;1):t&lt;&lt;=1;c&lt;&lt;=1    a-=t;q+=c   q=-q if n else q   return max(min(q,M),m)
