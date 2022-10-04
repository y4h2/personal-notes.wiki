

Go Package
- [sqlc](https://github.com/kyleconroy/sqlc) : 根据SQL直接生成go代码
- 


Kubernetes Tool
- Velero: 备份资源
- k9s: 命令行工具


Document Related:


Command Line Tool:
- https://explainshell.com/ : shell 命令解析
- jq: 解析json. [jq cookbook](https://github.com/stedolan/jq/wiki/Cookbook#filter-objects-based-on-the-contents-of-a-key).
- yq: 解析yaml
- xargs: 常用的命令行分割工具。 


测试工具
- microcks: 根据文档生成mock server， 可以部署在kubernetes上
- Testcontainers: 用代码控制container. [Golang Package](https://golang.testcontainers.org/quickstart/gotest/)
- BATS: assert shell script. [Docs](https://bats-core.readthedocs.io/en/latest/index.html). [assert doc](https://github.com/bats-core/bats-assert). 安装方式git submodule. 用run运行命令，可以防止函数因为exit 1，导致测试失败.


Images:
- [fake-gcs-server](https://github.com/fsouza/fake-gcs-server)