A few questions:
* Where do the ideas in Bitcoin come from?
* Why do some technologies survive while many others die?
* What does it take for complex technical innovations to be succesfully commercialized?

# Traditional finalcial arrangements
## barter - 以物易物
* drawback: poor coordination
* 两个解决coordination的方案：credit and cash

# Better solution: Credit and Cash
* problem with credit: who's owed a debt is taking on some risk
* problem with cash: cash needs to be bootstrapped

# The trouble with credit cards online
* 消费者可以直接给电商平台信用卡信息，但是paypal是中间商结构
* 过去消费者对直接给电商平台信息不放心，所以中间商结构兴趣很大
* FirstVirtual 1994 第一个中间商，雇员也是全国各地在线
- 两个有趣的特征：
  1. 使用email进行通讯，其他中间商用了url
  2. 消费者有90天缓冲期可以退款，商家90天后才能拿到钱
* SET结构：避免seller和中间商知道消费者的信用卡信息，但要求用户也要申请证书，太麻烦。Bitcoin解决这个问题，通过公钥就代表虚拟身份

# From Credit to (Crypto) Cash
* 现金的好处：匿名性和支持线下交易
* 比特币能近似提供这两个特性
* Chaum解决double spending问题的方法：收款的人写一个序列号，付款人blind sign
* 信用卡如何做到离线付款：先批准，有网的时候再支付，如果出现double spending，付款人就欠钱了
* Merkle Tree实现coin可以分成更小的coin，零知识证明提升效率
* Digicash试图用硬件钱包解决double spending problem

# Minting money out of thin air
* How do digital cash acquire value: relate them with scarce commodity
* In digital realm, achieve scarcity requires solving a computational problem. In bitcoin called mining
* 解题来保证价值的方法是Dwork 和 Naor为解决垃圾邮件问题提出的，发邮件要解一道数学题

# Recording everything in a ledger
* block chain的最初设想是为了文件安全设计的时间戳
* 所有矿机都要追踪记录block
* record the relative ordering of transactions in a tamper-risistant way
* How bitcoin prevent doublespending: using computational puzzles + secure timestamping to record a ledger
* Bitcoin's unique features:
  1. Bitcoin's puzzle doesn't generate money, but used to secure the block chain
  2. Bitcoin doesn't require trusted timestamping, and merely preserve the relative order of blocks and transactions
  3. In bitcoin if an attacker wants to change history, he must solve computational puzzles at a faster rate than the rest of the participants combined
