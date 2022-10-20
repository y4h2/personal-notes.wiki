安全升级
- 使用Workload identity替换原本的IAM Service Account secret key
- 给用户添加RBAC权限控制
- 对application的功能进行限制（只允许部分service连接DB）

# 为什么需要这些安全措施


## Workload Identity
Workload Identity应该是GCP的特有服务。
如果GKE内部的application需要访问GCP的service, workload identity能够绑定Kubernetes的Service Account到GCP IAM的Service Account, 这样Pod通过绑定Kubernetes Service Account就拥有了对GCP Service的访问权限。

在没有Workload Identity之前，通常是在IAM的Service Account中创建一个API token，然后把API token存在Secret Manager之类的服务中，在部署Kubernetes Cluster的时候，再用CI/CD把API token部署成Kubernetes的Secret, 把Secret mount给Pod. 又或者直接使用node绑定的默认的Service Account. (具体步骤可以参考[Alternatives to Workload Identity](https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity#alternatives_to)). 

从安全的角度来讲，用workload identity是最安全的，在cluster中把key存储成secret，如果内部的权限管理做的不好，容易导致权限被滥用（如果没有配置RBAC，可能所有人都能看到Secret）。如果直接使用Node默认的Service Account，所有的service都拥有一样的权限，这样会导致各个application的权限过大，违反了least privilege的原则。


## User RBAC
前面提到的Workload Identity控制的是从Cluster内部访问外部GCP Service的权限，而RBAC控制的Cluster内部User和Service Account的权限。

我们这里主要关心User的RBAC。起因是如果直接使用IAM的Viewer Role, 用户是能够看到Cluster内部所有的resource的，包括数据库的Secret。所以说有viewer的权限基本就能对数据库进行破坏了。所以我们必须要给用户重新分配权限。


## Application的功能改动

公司的主要业务是给用户提供基于Serverless的，所以会在我们的Pod中运行用户的Python代码, 本身这个Pod同时还需要运行我们自己的Go的逻辑，而Go的代码是需要访问数据库的，所以这些Serverless的Pod存在被Python注入攻击的风险。因此我们决定在


# 具体步骤


## Workload Identity的配置


在这之前，所有的pod都用的Node的default service account， 这个service account直接使用了Node上绑定的IAM Service Account的权限。现在要用Workload Identity了，所以必须让所有的pod都使用新的Service Account.


### 给所有的Pod添加Service Account
我们的一部分资源是由Helm创建的，还有一部分由于使用了Kubernetes的CRD是由代码创建的。
我们的IaC代码需要保证兼容老版本

- Helm创建的资源，可以直接在新版本的helm chart中使用service account
- 对于由代码创建的CRD的Pod，则需要先把创建资源的service account用环境变量传入


### Workload Identity
- Enable Workload Identity when creating GKE cluster
- Add Workload Identity Metadata in cluster binding node pools
- Create IAM Service Account and bind it with Kubernetes Service Account
- all pod/deployment need to use the service account and set up nodeSelector as `iam.gke.io/gke-metadata-server-enabled: "true"` (maybe not required when all node pool are tags with workload identity)



前面说明我们的安全方面受到了哪些挑战





