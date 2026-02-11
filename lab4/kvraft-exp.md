# kvraft

上次写 raft 已经是十天前的事情了，回头来看 kvraft，有点懵逼，一下不知道要干啥。

整理了一下，raft 之前已经写完了，现在要写的是 rsm 和 KVServer。

raft 是底层的共识模块，rsm 是中间层的状态机复制模块，KVServer 是顶层的键值存储服务模块。

所以，这个 lab 最开始应该是去写 rsm。

写 rsm 主要是要做这些事情：

1. 修改 MakeRSM 函数，用 go 关键字启动一个 goroutine 来运行 rsm 服务
2. 新增一个 applierLoop，也就是在 RSM 结构体方法里新写一个函数，写一个死循环，从 rsm.applyCh 里读取 applyMsg，然后把每个已提交的操作交给 DoOp。当然如果是快照，就调用 rsm.Restore 来读取快照
3. 填充 Submit，调用 rsm.rf.Start()，把请求发给 raft
