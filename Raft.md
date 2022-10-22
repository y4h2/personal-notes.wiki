# 摘要

raft是一个分布式consensus协议。这里介绍了raft的实现原理，还提供了实际的例子。

---

# 内容

代码例子

* https://github.com/y4h2/raftdb
* https://github.com/KunTjz/stcache

## 1 重点

* 复制状态机 replicated state machine

  * state machine: 状态只能通过一行行的命令来改变
  * log: 如果所有的状态机都能按照相同的日志执行指令，那么它们最终将达到相同的状态
* 一致性协议:

  * 节点角色: leader, follower, candidate

    * 一个集群只有一个leader, 一般情况下其他都是follower
    * candidate只在选举的时候出现
  * leader选举:

    * 一个candidate获得超过半数投票即被选为leader, 节点成为leader之后会给所有节点发送复制日志RPC, 其他节点收到leader的消息之后(如果消息版本>=节点当前的term), 则会放弃选举, 自动成为follower
    * 选举由timeout决定, timeout是随机生成的
    * term概念, 每个leader都在一个term内, leader发生故障或者因为网络延迟(follower收不到heartbeat)的情况下, 才有可能变更Leader和term.

      * term类似于version, 如果收到少于当前term的消息, 则不会响应
    * 要成为candidate, 节点状态必须要和当前集群大部分节点状态相同 (因为leader会强制更新follower的状态, 为了避免leader的stale state删除follower的更新的数据)
  * 日志复制:

    * 一个集群只有一个leader, 客户端永远只跟leader交互, leader负责把状态复制给其他的follower. 只要集群中大部分节点确认收到了信息, leader则会执行命令, 然后返回success给client. Leader在下次heartbeat或者复制RPC中, 则会带上最后执行的命令的index, follower收到之后会执行命令.
    * 保证follower跟leader的状态一致
    * 每条复制命令包含: term编号, 顺序索引.
    * PrevLogEntry: 表示当前要复制的日志项前面一条日志项的索引值
    * PrevKogTerm: 表示当前要复制的日志项前面一条日志项的任期编号
    * follower收到日志复制命令之后会比对PrevLogEntry和PrevLogTerm, 如果跟自己当前的日志不同, 则会迭代向前查找. 直到找到之后, 后面所有的日志都会被覆盖成leader的日志
  * 日志压缩

    * 通过snapshot压缩日志的大小, 只要保存当前的state, last included index和last included term即可
    * 如果follower和leader的状态差距太大, 则会直接通过snapshot来恢复follower的状态
  * 成员变更: 修改集群配置, 并添加或删除节点

    * 单节点变更: 每次只变更一个节点
    * 联合共识
* 在选举结束之前, 各个节点间的逻辑不会互相影响

  * 选举时timeout由自己随机生成
  * 选举时收到超过半数投票则自己认为自己是leader
* Server之间通过RPC交流

  * RequestVote RPC：它由选举过程中的candidate发起，用于拉取选票
  * AppendEntries RPC：它由leader发起，用于复制日志或者发送心跳信号。

# Raft编码实现

hashicorp/raft [](https://github.com/hashicorp/raft)[https://github.com/hashicorp/raft](https://github.com/hashicorp/raft)

入口函数

raft.go -> run() 根据role来执行

* runFollower()
* runLeader()
* runCandidate()

# Raft使用方法

raftdb: 应用raft协议 [](https://github.com/y4h2/raftdb)[https://github.com/y4h2/raftdb](https://github.com/y4h2/raftdb)

项目逻辑: 基于raft实现一个简单的kv集群

每个节点绑定两个地址: 1. API地址 2. raft通讯地址

node1: 以bootstrap模式启动

node2, node3: 启动之后, 发送join命令给node1的API地址 (包含节点信息), node1收到请求后把节点信息注册到raft中

raft集群启动之后, 发消息给任何一个节点, 节点都会把request转发给leader, 由leader向raft写入消息. 后面的同步通过raft来实现

创建Raft节点

```
 func NewRaft(conf *Config,
     fsm FSM,
     logs LogStore,
     stable StableStore,
     snaps SnapshotStore,
     trans Transport) (*Raft, error)
```

* Config： 节点配置
* FSM： finite state machine，有限状态机
* LogStore： 用来存储raft的日志
* StableStore： 稳定存储，用来存储raft集群的节点信息等
* SnapshotStore: 快照存储，用来存储节点的快照信息
* Transport： raft节点内部的通信通道

config可以直接使用default config, local ID可以由启动时的命令行传入

```
 raftConfig := raft.DefaultConfig()
 raftConfig.LocalID = raft.ServerID(opts.raftTCPAddress)
 raftConfig.Logger = log.New(os.Stderr, "raft: ", log.Ldate|log.Ltime)
```

LogStore和StableStore都可以直接构建Raft-boltdb

```
  logStore, err := raftboltdb.NewBoltStore(filepath.Join(opts.dataDir,
                                             "raft-log.bolt"))
  stableStore, err := raftboltdb.NewBoltStore(filepath.Join(opts.dataDir,
                                                "raft-stable.bolt"))
```

SnapshotStore

* DiscardSnapshotStore： 不存储，忽略快照，相当于/dev/null，一般用于测试
* FileSnapshotStore： 文件持久化存储
* InmemSnapshotStore： 内存存储，不持久化，重启程序会丢失

可以使用文件持久化

```
 snapshotStore, err := raft.NewFileSnapshotStore(opts.dataDir, 1, os.Stderr)
```

Transport

一种是通过TCPTransport，基于tcp，可以跨机器跨网络通信；另一种是InmemTransport，不走网络，在内存里面通过channel来通信。

```
 func newRaftTransport(opts *options) (*raft.NetworkTransport, error) {
     address, err := net.ResolveTCPAddr("tcp", opts.raftTCPAddress)
     if err != nil {
         return nil, err
     }
     transport, err := raft.NewTCPTransport(address.String(), address, 3, 10*time.Second, os.Stderr)
     if err != nil {
         return nil, err
     }
     return transport, nil
 }
```

FSM是一个接口, 需要用户自己实现这些方法

```
 /*FSM provides an interface that can be implemented by
 clients to make use of the replicated log.*/
 type FSM interface {
     /* Apply log is invoked once a log entry is committed.
     It returns a value which will be made available in the
     ApplyFuture returned by Raft.Apply method if that
     method was called on the same Raft node as the FSM.*/
     Apply(*Log) interface{}
     // Snapshot is used to support log compaction. This call should
     // return an FSMSnapshot which can be used to save a point-in-time
     // snapshot of the FSM. Apply and Snapshot are not called in multiple
     // threads, but Apply will be called concurrently with Persist. This means
     // the FSM should be implemented in a fashion that allows for concurrent
     // updates while a snapshot is happening.
     Snapshot() (FSMSnapshot, error)
     // Restore is used to restore an FSM from a snapshot. It is not called
     // concurrently with any other command. The FSM must discard all previous
     // state.
     Restore(io.ReadCloser) error
 }
```

# Reference

- [raft论文原文](https://raft.github.io/raft.pdf)
- [raft原理详解](https://zhuanlan.zhihu.com/p/91288179)
- [raft应用教程 ](https://zhuanlan.zhihu.com/p/58048906)
- [教程用涉及到的raft实例](https://github.com/KunTjz/stcache)