* 这章是讲比特币的技术细节的
* 上一章的内容：比特币机制产生了一个只能接续的分布式账本。有一个去中心化的机制来达成共识，矿工负责确认交易。这章就要讲背后的原理
# 3.1 Bitcoin transactions
* 设想一个机制，每个account有一定余额，那么每次交易要确认是否有钱，就必须追踪所有此账户下的历史交易。也可以记录余额，但是这样也会产生开销，都是分布式账本之外的开销
* bitcoin机制，只记账，只有发币的账input 0，output是多少币。花得少剩下的就转账给自己，多笔可以一起花，也可以通过转账捏成一笔钱
* 怎样防止double spending: 检查从上笔转账所在block到最近的block的所有转账
* output允许比input小，这个情况下差额就是给记账并发布的矿工的手续费

# 3.2 Bitcoin scripts
* 每笔交易的output不指定一个公钥，而是指定一个脚本
* input也包括一个脚本，而不是一个签名
* Bitcoin 中最普遍的交易：赎回前面交易中的Bitcoin
* 完成一个交易，只需要把下一个交易的输入和上个交易的输出连起来执行，没错就可以了
* Script运行只有两个结果：成功无错误，或者script运行过程中出错，不会被接收进区块链
* CHECKMULTISIG命令，非常强大，包括key数字n和阈值t。只要有t个签名有效就批准交易
* multisignature命令有一个bug，因为修改开销太高就保留了，成为比特币的一个特性
* P2SH基本上没看明白，需要后面再回头看看

# 3.3 Applications of Bitcoin Scripts

# 3.4 Bitcoin blocks
* 交易是成组放在block里面的，为什么？
  1. 如果矿工要在每个交易上达成共识就太慢了，在区块上就好很多
  2. block的hash chain比交易的hash chain短多了
* a block consists of header data followed by a list of transactions arranged in a tree structure

# The bitcoin network
* Bitcoin network中每个节点都是等同的
* 广播transaction的算法叫做flooding algorithm或gossip protocol
* gossip protocol: 付款的node把transaction寄给所有它配对的node，每个node都检查是否接受并且传递这个transaction。如果一个node发现已经在它pool里了就不广播了，这样可以防止死循环
* 每个transaction都有一个独特的hash，所以在pool里查找很快