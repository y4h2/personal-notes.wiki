Gitlab CI本身基于YAML, 但是又有一些自己的语法。比较容易出错，且不容易debug，个人推荐尽量不要在.gitlab-ci.yaml中包含太多的脚本逻辑。



一些特殊feature：
- Multi-project Pipeline: 跨project调用pipeline. 个人觉得这个feature比较鸡肋，本身不同project是按存储的代码的逻辑进行划分的，但是这里的multi-project pipeline模糊了本身代码逻辑的划分这一个概念，容易被开发者滥用。本身的project也受账户权限的影响，跨project容易导致调用逻辑混乱。非常不推荐。


一些常见问题：
- **如果要在gitlab的script中使用变量，该变量一定要用variables定义，否则不会被替换！**
- 变量不能用在image name中，因为image是在运行前就需要准备好的，不受变量控制