起先公司有DevOps，但是更准确的来说应该是Ops


后来为了快速实现
（虽然我本身觉得并不快）



我只能说所有事情从头开始创建都是简单的，但是一旦有多个地方开始使用之后，再进行迁移，成本是非常高昂的


自研IaC的问题
- business logic和infrastructure logic混淆，比如default value应该定义在business layer而不是infrastructure layer
比较理想的是jsonnet(精简config文件) -> terraform config

自研IaC容易把default value写入代码逻辑


相比Terraform，还可以自研一套基于kubernetes resource的IaC




## 各种已有IaC工具的对比
- CloudFormation: 可以算是最原始的IaaS, 但是本身基本是一个Config文件,对变量/循环/条件语句的支持不太好.
- Terraform: 算是对CloudFormation的扩展, 能支持多个平台, CloudFormation只属于AWS. Terraform对变量的支持更好.
- AWS CDK: 基于CloudFormation, 但是从配置升级成了代码. 基本感觉还是和CloudFormation的配置方式一致, 并没有简化配置.
- Pulumi: 和AWS CDK比较类似, 但是支持多个平台. 个人感觉代码比CDK更友好一点. 相比CDK, Pulumi简化了配置.