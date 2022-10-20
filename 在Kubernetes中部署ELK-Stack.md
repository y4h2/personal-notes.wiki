最初的设想：给内部用户提供Application Log。
用户的需求：
- 需要访问Pod的log进行debug

原本的方案：
- 通过port-forward把log转发给用户

存在的问题：
- 直接访问

作为开发在权限上的考虑
最好还是通过application

- 由于我们有自己的Command Line tool, 所以用户能够通过命令行来



后续的改变
- 用户并不是经常需要查看log，通常对历史数据也不感兴趣，所以在存储上可以考虑更加节约的方案
- 改用Tracing，大部分信息都能通过直接kubectl logs来获取





Elasticsearch Cluster的成本是很高的

为了节约成本，可以让多个Cluster共享一个Elasticsearch Cluster



Log的收集
一般来说log的收集有3种解决方案，一种是直接从代码中发送给Log Server, 一种是通过Sidecar来收集日志，还有一种是通过DaemonSet从Node上收集日志。
由代码发送给Log Server本身是由一定的实现难度的，首先肯定不能每条log都发送一个request，这样对log server的压力很大，所以（这同样也是）




如果不是特别大的运维团队，可以直接使用GKE的Logging