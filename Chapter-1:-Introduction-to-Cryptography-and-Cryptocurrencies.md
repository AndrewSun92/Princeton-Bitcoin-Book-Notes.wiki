* 本章的重点：cryptographic hashes and digital signatures
# 1.1 Cryptographic has functions
* Hash函数的三个属性：
  1. Its input can be any string of any size.
  2. It produces a fixed size output，加密货币用256 bit输出
  3. It is efficiently computable. Computing the hash of an n-bit string should have a running time of O(n)

* Cryptographically secure hash的三个额外属性：
  1. collition-resist
  2. hiding
  3. puzzle-friendly. 这个属性对加密货币尤为重要

***Property 1: Collision-resistance***: A hash function H is said to be collision resistant if it is infeasible to find two values, x and y, such that x != y, yet H(x)=H(y).
* 找不到collision不代表没有，因为输入空间任意长，但输出空间定长
* 检查输入空间平方根数量就能发现collision -- 生日悖论