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
* 一个问题：对于任意hash function，有没有与之对应的找到collision的方法
* 没有hash function被证明是collision-resistant的
* 应用：message digest。如果两个文件的hash相同，就可以判定两个文件相同，可以检测拷贝中出现的错误和恶意修改

***Property 2: Hiding***: if we are given the output of the hash function y = H(x), there is no feasible way to figure out what the input, x, was. 也就是知道哈希不可能推导出输入
* 为了实现这个特征，x 必须非常离散，这样就不能通过看哈希来反推 x
* 为了实现输入的离散，可以用一个高阶最小熵的输入r和x串联（记作r || x）: Given H(r || x) it is infeasible to find x
* 应用：commitment，你挑选一个值msg，选一个高阶最小熵的nonce，哈希出一个值com。这个值必须具有collision-resist和hiding两个特性

***Property 3: Puzzle friendliness***: function H 是 puzzle friendly 如果： 对于n-bit输出y来说，如果k是从一个有高阶最小熵的分布中选出的，就不可能在比2^n小得多的时间内确定输入x

***SHA-256***: Bitcoin主要使用的哈希算法
* 把接受固定长输入的哈希函数转换成接受任意长度输入的转换：Merkle-Damgard transform
* 接受固定长的hash function被叫做compression function
* 已经证明，如果compression function 是 collision resistant, 那相应的hash function 也是 collision resistant
* Merkle-Damgard transform: 如果一个hash function接受固定输入m，输出长度n，就把文档分成m-n长的块，和initialization vector算出输出，然后一步一步接着往下算

# 1.2 Hash pointers and data structures
* Hash pointer就是一个指针，它指向的位置有下一个block的信息和信息的hash，可以证明信息是否被修改了
* 用hash pointer的链表就已经是一个区块链了
* 一个应用：tamper-evident log，可以探测信息是否被修改
* 只要把第一个block之前的那个hash pointer藏好，攻击者就无法更改所有的hash pointer
* 用了hash pointer 的二叉树叫做 merkle tree
* hash pointer 必须用在有指针且无环的数据结构里

# 1.3 Digital signatures
* Two properties:
  1. only you can sign, but everyone else can varify its validation
  2. tied to a particular document

* 数字签名原理：
  1. 首先生成： (sk,pk) := generateKeys(keysize)，指定签名长度就可以
  2. 签名：sig := sign(sk,message), 拿私钥和信息生成签名
  3. 验证：isvalid := verify(pk,message,sig)

* ***Practical Concerns:***
  1. the signature algorithms are randomized, we therefore need a good source of randomness
  2. message size 可以签名的长度有限，所以不签文件签它的哈希
  3. 甚至还可以签hash pointer

# 1.4 Public keys as identities
***Decentralized identity management:*** Bitcoin用公钥的哈希来作为地址
* 看起来匿名性很好，但是每个身份的行为可以被分析，进而分析出此人的真实身份

# 1.5 A simple cryptocurrency
* Goofycoin: 最简单的加密货币。两个规则：
  1. 只有Goofy可以制造货币，且货币属于他：发币时Goofy生成一个ID，然后用他的私钥签名。ID+签名就是一个新的coin
  2. 每个拥有coin的人都可以把它转给别人
* Goofycoin有double spending问题
