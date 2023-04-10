---

2022.03. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

## Overview

Argo CD는 RBAC 기능을 사용하여 리소스에 대한 접근 제한을 할 수 있습니다. 그러나 Argo CD에는 자체 사용자 관리 시스템이 없어 내장된 사용자가 admin 계정 1개 뿐이며 이는 Suer Admin User로서 시스템에 대한 무제한 접근 권한을 가지고 있습니다.

로컬 사용자가 또는 SSO를 구성하면 추가적인 RBAC 역할을 정의할 수 있으며 SSO 그룹 또는 로컬 사용자를 역할에 매핑하여 사용할 수 있습니다.

이 문서에서는 로컬 사용자를 추가하고 RBAC 역할을 정의는 방법에 대해 알아보려고 합니다.

&nbsp;

## Assumptions

- 개발팀은 “fundteam-stock” Project에 모든 권한을 할당
- 개발팀에서 애플리케이션을 배포하기 위해 “dev-stock”, “prod-stock” 로컬 사용자 계정을 생성
- “dev-stock” 계정은 “dev-stock-application” Application에 모든 권한을 할당
- “prod-stock” 계정은 “prod-stock-application" Application에 모든 권한을 할당

&nbsp;

## Step 1.  Add a Local User

Argo CD는 로컬 사용자 계정에 대한 관리를 ***argo-cd*** ConfigMap을 사용하여 정의 합니다.

### Step 1.1.  define a new user in argo-cd ConfigMap

```bash
$ kubectl edit cm/argocd-cm -n argocd

apiVersion: v1
data:
  accounts.dev-stock: apiKey,login
  accounts.dev-stock.enabled: "true"
  accounts.prod-stock: apiKey,login
  accounts.prod-stock.enabled: "true"
  application.instanceLabelKey: argocd.argoproj.io/instance
  url: https://argocd.awx.kr
kind: ConfigMap
metadata:
  annotations:
    meta.helm.sh/release-name: argocd
    meta.helm.sh/release-namespace: argocd
  labels:
    app.kubernetes.io/component: server
    app.kubernetes.io/instance: argocd
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: argocd-cm
    app.kubernetes.io/part-of: argocd
    helm.sh/chart: argo-cd-4.1.0
  name: argocd-cm
  namespace: argocd
```

***data.accounts.{new account name}: apiKey, login***을 정의하여 새 사용자를 추가하며 각 사용자는 두 가지 기능을 갖고 있다.

- apiKey - API 접근을 위한 인증 토큰 생성 허용
- login - UI를 사용하여 로그인 가능

만약 사용자를 비활성화 하고 싶으면 ***data.accounts.{account name}.enabled: “false”***하면 됩니다. *(default : true)*

### Step 1.2. Verify the Users

Argo CD CLI를 사용하여 생성한 로컬 사용자를 확인합니다.

```bash
$ argocd account list
NAME       ENABLED  CAPABILITIES
admin      true     login
dev-stock  true     apiKey, login
prod-stock true     apiKey, login

$ argocd account list -o yaml
- capabilities:
  - login
  enabled: true
  name: admin
- capabilities:
  - apiKey
  - login
  enabled: true
  name: dev-stock
- capabilities:
  - apiKey
  - login
  enabled: true
  name: prod-stock
```

### Step 1.3. Update the Users Password

생성한 로컬 사용자의 암호를 설정 합니다.

```bash
# example)
# $ argocd account update-password \
#   --account <user name> \
#   --current-password <current-admin-password> \
#   --new-password <new-user-password>*

# for dev-stock
$ argocd account update-password --account dev-stock
*** Enter password of currently logged in user (admin):
*** Enter new password for user dev-stock:
*** Confirm new password for user dev-stock:

# for prod-stock
$ argocd account update-password --account prod-stock
*** Enter password of currently logged in user (admin):
*** Enter new password for user prod-stock:
*** Confirm new password for user prod-stock:
```

Argo CD는 사용자 암호와 토큰은 ***argocd-secret*** Secret을 사용하여 정의 하고 있으며 내용은 다음과 같습니다.

```bash
$ kubectl get secret/argocd-secret -n argocd -o yaml
apiVersion: v1
data:
  accounts.dev-stock.password: JDJhJDEwJDZmakVWN2dGaS4zR0phWjZOYXhFOGVVMXZISlVCc2x6WjNpbG13dXEuM0h2Mmdoak9XT0lL
  accounts.dev-stock.passwordMtime: MjAyMi0wMy0yMlQxNDoxNDoyNlo=
  accounts.dev-stock.tokens: bnVsbA==
  accounts.prod-stock.password: JDJhJDEwJGxtWG05RTNCRDEuTkNnSzNjUmE3bnVOVDN5c0xML29UVFNpbTFwYk9ncDdwcXBVL3guS1cu
  accounts.prod-stock.passwordMtime: MjAyMi0wMy0yMlQxNDoxNDo1NVo=
  accounts.prod-stock.tokens: bnVsbA==
  admin.password: JDJhJDEwJDlzSASDFdifdndTMGZsZS9mTWlwOGlzY2V6cm9vb0R0SDFIbHJKSy9xZVpFLmM5algzUUtWS0FX
  admin.passwordMtime: MjAyMi0wMy0ymizDMFQxNzoxMzo0MFo=
  server.secretkey: d1RCa3pYZGgzWUNYbWd2b3ZsTnZvNm5GZk9adE9GUXZBNjBiN3QrVU9yMD0=
kind: Secret
metadata:
  annotations:
    meta.helm.sh/release-name: argocd
    meta.helm.sh/release-namespace: argocd
  creationTimestamp: "2022-03-16T06:43:02Z"
  labels:
    app.kubernetes.io/component: server
    app.kubernetes.io/instance: argocd
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: argocd-secret
    app.kubernetes.io/part-of: argocd
    helm.sh/chart: argo-cd-4.1.0
  name: argocd-secret
  namespace: argocd
  resourceVersion: "1444226"
  uid: b4b3046d-7ead-4597-9224-c9ea576fe68b
type: Opaque
```

## Step 2. Role Base Access Control (RBAC) for Users

Argo CD는 두 가지 사전 정의된 역할이 있습니다.

RBAC 구성을 사용하여 역할(role)과 그룹(group)을 정의 할 수 있으며, 사용자를 생성하고 RBAC 역할을 정의하지 않으면 기본적으로 모든 리소스에 대한 *읽기 전용(read-only)* 접근이 허용 됩니다.

- ***role:readonly*** - 모든 리소스에 대해 읽기 전용(read-only) 접근 허용
- ***role:admin*** - 모든 리소스에 대해 접근을 허용하는 관리자 역할

기본 정의된 역할에 대한 정책은 아래 링크에서 확인 가능 합니다.

🌐 [https://github.com/argoproj/argo-cd/blob/master/assets/builtin-policy.csv](https://github.com/argoproj/argo-cd/blob/master/assets/builtin-policy.csv)

```bash
💡 Tip

1) 사용자가 UI에 로그인만 가능하고 아무 것 도 할 수 없도록 읽기 전용(read-only) 접근 허용에 대한 비활성화
   data:
     policy.default: role:''

2) 관리자 계정 비활성화
   data:
     admin.enabled: "false"

3) 익명 사용자(anonymous) 접근 활성화
   data:
     # Enables anonymous user access. The anonymous users get default role permissions specified argocd-rbac-cm.yaml
     users.anonymous.enabled: "true"
```

### Step 2.1. RBAC Permission Structure

Argo CD의 RBAC 권한 구조는 정책(policy) “p”로 식별되고 그룹(group) “g”는 식별 됩니다.

```bash
# policy.csv is an file containing user-defined RBAC policies and role definitions (optional).
# Policy rules are in the form:
#   p, subject, resource, action, object, effect
# Role definitions and bindings are in the form:
#   g, subject, inherited-subject

# example)
p, role:org-admin, applications, *, */*, allow
g, groupName, role:org-admin
```

권한 정의를 세분화 하면 applications와 resources로 나누어지며 resources는 Argo CD의 유형에 따라 약간 다릅니다.

```bash
1) applications 권한을 제외한 모든 리소스
   p, <role/user/gorup>, <resource>, <action>, <object>

2) applications 리소스 (application 리소스는 AppProject에 속해 있음)
   p, <role/user/gorup>, <resource>, <action>, <appproject>/<object>
```

### Step 2.2. RBAC Resources and Actions

***정책(policy)***에 사용할 수 있는 Resources은 7개로 분류 됩니다.

![argocd_RBAC_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_RBAC_01.png)

- Resources : ***[clusters](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#clusters), [projects](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#projects), [applications](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#applications), [repositories](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#repositories), [certifictes](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#repositories-using-self-signed-tls-certificates-or-are-signed-by-custom-ca), accounts, gpgkeys***

💡 각 Resources에 대한 설명은 아래 링크에서 확인하세요.

🌐 [https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)

***행동(action)***에 사용할 수 있는 Actions은 7개로 분류 됩니다.

- Actions : ***get, create, update, delete, sync, override, action***

### Step 2.3. Create a Project

새 사용자의 RBAC를 설정 하기에 앞서 개발팀에서 사용 할 *“fundteam-stock”* 프로젝트를 생성 합니다.

```bash
# Create a Project
$ cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  labels:
    Team: Fund
    Project: Stock
  name: fundteam-stock
  namespace: argocd
  # Finalizer that ensures that project is not deleted until it is not referenced by any application
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  # Project description
  description: Fund Team for Stock Project

  # Allow manifests to deploy from any Git repos
  sourceRepos:
  - '*'

  destinations:
  - name: '*'
    namespace: '*'
    server: '*'

  clusterResourceWhitelist:
  - group: '*'
    kind: '*'
 
  #clusterResourceBlacklist:
  #- group: policy
  #  kind: Namespace

 #namespaceResourceWhitelist:
 # - group: 'apps'
 #   kind: Deployment
 # - group: 'apps'
 #   kind: StatefulSet

  #namespaceResourceBlacklist:
  #- group: '*'
  #  kind: Binding

  # Enables namespace orphaned resource monitoring.
  orphanedResources:
    warn: false
EOF
appproject.argoproj.io/fundteam-stock created
```

“fundteam-stock” 이름의 프로젝트가 생성 되었으며, 잘 생성 되었는지 확인 해보겠습니다.

```bash
# List Project
$ kubectl get appprojects -n argocd 
NAME             AGE
default          6d8h
fundteam-stock   16s

$ kubectl get appprojects/fundteam-stock -n argocd -o yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"argoproj.io/v1alpha1","kind":"AppProject","metadata":{"annotations":{},"finalizers":["resources-finalizer.argocd.argoproj.io"],"labels":{"Project":"Stock","Team":"Fund"},"name":"fundteam-stock","namespace":"argocd"},"spec":{"clusterResourceWhitelist":[{"group":"*","kind":"*"}],"description":"Fund Team for Stock Project","destinations":[{"name":"*","namespace":"*","server":"*"}],"orphanedResources":{"warn":false},"sourceRepos":["*"]}}
  creationTimestamp: "2022-03-22T14:46:17Z"
  finalizers:
  - resources-finalizer.argocd.argoproj.io
  generation: 1
  labels:
    Project: Stock
    Team: Fund
  name: fundteam-stock
  namespace: argocd
  resourceVersion: "1927495"
  uid: c1c06382-a186-4e35-b158-ce7659f1a150
spec:
  clusterResourceWhitelist:
  - group: '*'
    kind: '*'
  description: Fund Team for Stock Project
  destinations:
  - name: '*'
    namespace: '*'
    server: '*'
  orphanedResources:
    warn: false
  sourceRepos:
  - '*'
```

Argo CD CLI와 Web UI에서도 확인 해보겠습니다.

- Argo CD CLI
    
    ```bash
    $ argocd proj list
    NAME            DESCRIPTION                  DESTINATIONS  SOURCES  CLUSTER-RESOURCE-WHITELIST  NAMESPACE-RESOURCE-BLACKLIST  SIGNATURE-KEYS  ORPHANED-RESOURCES
    default                                      *,*           *        */*                         <none>                        <none>          disabled
    fundteam-stock  Fund Team for Stock Project  *,*           *        */*                         <none>                        <none>          enabled (warn=false)
    ```
    
- Web UI
    
    ![argocd_Project_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Project_01.png)
    

지금까지 개발팀에서 사용 할 프로젝트를 생성해 보았습니다.

***Argo CD - Project***에 대한 Tutorial은 다음에 다룰 예정이니 자세한 사용 방법은 아래의 링크에서 확인하세요.

🌐 [https://argo-cd.readthedocs.io/en/stable/user-guide/projects/](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)

### Step 2.4. Setting up RBAC for Users

*dev-stock*와 *prod-stock* 사용자 계정에 RBAC 기능을 사용하여 권한을 부여 해보도록 하겠습니다.

```bash
$ kubectl edit cm/argocd-rbac-cm -n argocd

# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: v1
data:
  policy.csv: |
    # for dev-stock account
    p, role:dev, applications, create, fundteam-stock/dev-stock-application, allow
    p, role:dev, applications, delete, fundteam-stock/dev-stock-application, allow
    p, role:dev, applications, get, fundteam-stock/dev-stock-application, allow
    p, role:dev, applications, override, fundteam-stock/dev-stock-application, allow
    p, role:dev, applications, sync, fundteam-stock/dev-stock-application, allow
    p, role:dev, applications, update, fundteam-stock/dev-stock-application, allow
    p, role:dev, projects, get, fundteam-stock, allow
    p, role:dev, clusters, get, https://kubernetes.default.svc, allow
    g, dev-stock, role:dev
    # for prod-stock account
    p, role:prod, applications, create, fundteam-stock/prod-stock-application, allow
    p, role:prod, applications, delete, fundteam-stock/prod-stock-application, allow
    p, role:prod, applications, get, fundteam-stock/prod-stock-application, allow
    p, role:prod, applications, override, fundteam-stock/prod-stock-application, allow
    p, role:prod, applications, sync, fundteam-stock/prod-stock-application, allow
    p, role:prod, applications, update, fundteam-stock/prod-stock-application, allow
    p, role:prod, projects, get, fundteam-stock, allow
    p, role:prod, clusters, get, https://kubernetes.default.svc, allow
    g, prod-stock, role:prod
  policy.default: role:''
kind: ConfigMap
metadata:
  annotations:
    meta.helm.sh/release-name: argocd
    meta.helm.sh/release-namespace: argocd
  creationTimestamp: "2022-03-16T06:43:02Z"
  labels:
    app.kubernetes.io/component: server
    app.kubernetes.io/instance: argocd
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: argocd-rbac-cm
    app.kubernetes.io/part-of: argocd
    helm.sh/chart: argo-cd-4.1.0
  name: argocd-rbac-cm
  namespace: argocd
  resourceVersion: "1947725"
  uid: fb01d4b2-229a-4507-a4d1-7febae09acb2
```

1) *dev-stock*와 *prod-stock* 사용자 계정은 모두 *fundteam-stock* 프로젝트의 정보를 획득 할 수 있는 “get” action을 할당

2) *in-cluster* https://kubernetes.default.svc 에 애플리케이션을 배포 하기 위해 클러스터 정보를 획득 할 수 있게 “get” action을 할당

3) 애플리케이션의 배포를 위해 dev-stock 사용자 계정은 *dev-stock-application* 애플리케이션에 “create, delete, get, override, sync ,update” 6가지을 할당

4) 애플리케이션의 배포를 위해 prod-stock 사용자 계정은 *prod-stock-application* 애플리케이션에 “create, delete, get, override, sync ,update” 6가지을 할당 

5) 마지막으로 *dev-stock* 사용자 계정은 *role:dev* 역할을, *prod-stock* 사용자 계정은 *role:prod* 역할을 부여

### Step 2.5. **Validating and Testing RBAC policies**

RBAC 정책(policy)이 설정한 대로 작동하는지 ArgoCD CLI 도구를 사용하여 정책 검증(policy validate)이 가능 합니다.

```bash
$ argocd admin settings rbac [flags] [command]
```

**Step 2.5.1. Validating a policy**

앞서 정의한 *argocd-rbac-cm* ConfigMap을 YAML 파일로 추출하고, 정책을 검증 합니다.

```bash
# example)
$ argocd admin settings rbac validate --policy-file <filename : YAML or CSV> [flags]
```

```bash
$ kubectl get cm/argocd-rbac-cm -n argocd -o yaml > argocd-rbac-cm.yaml
$ ls argocd-rbac-cm.yaml
argocd-rbac-cm.yaml

# YAML 파일 유효성 검증
$ argocd admin settings rbac validate --policy-file argocd-rbac-cm.yaml
Policy is valid.
```

**Step 2.5.2. Testing a policy**

validate를 통해 정의한 RBAC 정책이 유효한지 검증을 했다면 이번에는 역할 주체(그룹 또는 로컬 사용자)에 특정 리소스에 대한 특정 작업이 정책에 맞게 권한을 가지고 있는지 테스트를 통해 확인을 해보겠습니다.

```bash
# example)
$ argocd admin settings rbac can SOMEROLE ACTION RESOURCE SUBRESOURCE [flags]
```

- 로컬 사용자(local user)와 역할(role)의 RBAC 권한 테스트
    
    ```bash
    # dev-stock 로컬 사용자 cluster resource의 get action testing
    $ argocd admin settings rbac can dev-stock get clusters 'https://kubernetes.default.svc' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # role:dev 역할 cluster resource의 get action testing
    $ argocd admin settings rbac can role:dev get clusters 'https://kubernetes.default.svc' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # prod-stock 로컬 사용자 cluster의 get action resource testing
    $ argocd admin settings rbac can prod-stock get clusters 'https://kubernetes.default.svc' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # role:prod 역할 cluster resource의 get action testing
    $ argocd admin settings rbac can role:prod get clusters 'https://kubernetes.default.svc' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # role:dev 역할 project resource의 get action testing
    $ argocd admin settings rbac can role:dev get projects 'fundteam-stock'  --policy-file argocd-rbac-cm.yaml
    Yes
    
    # role:dev 역할 project resource의 create action testing
    $ argocd admin settings rbac can role:dev create projects 'fundteam-stock'  --policy-file argocd-rbac-cm.yaml
    No
    
    # role:dev 역할 project resource의 delete action testing
    $ argocd admin settings rbac can role:dev delete projects 'fundteam-stock'  --policy-file argocd-rbac-cm.yaml
    No
    
    # role:dev 역할 application resource의 get action testing
    # application resource에 특정 object 에만 권한이 있어 테스트에 실패 한다.
    $ argocd admin settings rbac can role:dev get applications --policy-file argocd-rbac-cm.yaml
    No
    
    # role:dev 역할 application resource의 모든 object에 대해 get action testing
    $ argocd admin settings rbac can role:dev get applications 'fundteam-stock/*' --policy-file argocd-rbac-cm.yaml
    No
    
    # role:dev 역할 application resource의 dev-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can role:dev get applications 'fundteam-stock/dev-stock-application' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # role:dev 역할 application resource의 prod-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can role:dev get applications 'fundteam-stock/prod-stock-application' --policy-file argocd-rbac-cm.yaml
    No
    
    # role:prod 역할 application resource의 prod-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can role:prod get applications 'fundteam-stock/prod-stock-application' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # dev-stock 로컬 사용자 application resource의 dev-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can dev-stock get applications 'fundteam-stock/dev-stock-application' --policy-file argocd-rbac-cm.yaml
    Yes
    
    # prod-stock 로컬 사용자 application resource의 dev-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can prod-stock get applications 'fundteam-stock/dev-stock-application' --policy-file argocd-rbac-cm.yaml
    No
    
    # prod-stock 로컬 사용자 application resource의 prod-stock-application object에 대해 get action testing
    $ argocd admin settings rbac can prod-stock get applications 'fundteam-stock/prod-stock-application' --policy-file argocd-rbac-cm.yaml
    Yes
    ```
    

다음과 같이 그룹(group)에 대한 RBAC 권한 테스트도 가능합니다.

- 그룹(gorup)의 RBAC 권한 테스트
    
    ```bash
    $ argocd admin settings rbac can <group-name> get applications 'fundteam-stock/*' --policy-file policy.csv
    Yes
    ```

&nbsp;    

## Step 3. Connecting Web UI with your Local Users

이제 개발팀에 Step 1)과 Step2)에서 생성한 Local User와 RBAC를 전달하기에 앞서 Argo CD CLI와 Web UI에서 로그인 해보도록 하겠습니다.

### Step 3.1. Deploy a Application

로그인을 하기에 앞서 Demo Application을 배포 하겠습니다.

Application을 배포하는 이유는 dev-stock와 prod-stock 사용자 계정이 정의한 RBAC 권한으로 작동하는지 확인하기 위함 입니다.

Demo Application은 Stock-Shop: Microservices Demo를 사용 했습니다.

```bash
$ cat <<EOF | kubectl -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dev-stock-application
  namespace: argocd
spec:
  destination:
    name: in-cluster
    namespace: sock-shop
  project: fundteam-stock
  source:
    path: ./deploy/kubernetes/
    repoURL: https://github.com/microservices-demo/microservices-demo.git
    targetRevision: HEAD

    # using Helm
    #repoURL:
    #chart:
EOF
```

### Step 3.2. Login using Argo CD CLI

dev-stock 사용자 계정으로 로그인 합니다.

```bash
# dev-stock 로컬 사용자
$ argocd login argocd.awx.kr --grpc-web
Username: dev-stock
Password:
'dev-stock:login' logged in successfully
Context 'argocd.awx.kr' updated
```

이제 Step 3.1)에서 배포한 Application을 확인 해보겠습니다.

```bash
$ argocd app list
NAME                   CLUSTER  NAMESPACE  PROJECT         STATUS  HEALTH   SYNCPOLICY  CONDITIONS  REPO                                                          PATH                  TARGET
dev-stock-application           sock-shop  fundteam-stock  Synced  Healthy  <none>      <none>      https://github.com/microservices-demo/microservices-demo.git  ./deploy/kubernetes/  HEAD
```

Application이 잘 생성 되었네요.

그런데 dev-stock가 아닌 prod-stock 사용자 계정에서도 Application이 보일까요? 확인해 보겠습니다.

prod-stock 사용자 계정으로 로그인을 하기 위해 dev-stock 사용자 계정을 로그아웃 합니다.

```bash
$ argocd logout argocd.awx.kr
Logged out from 'argocd.awx.kr'

$ argocd login argocd.awx.kr --grpc-web
Username: prod-stock
Password:
'prod-stock:login' logged in successfully

$ argocd app list
NAME  CLUSTER  NAMESPACE  PROJECT  STATUS  HEALTH  SYNCPOLICY  CONDITIONS  REPO  PATH  TARGET
```

prod-stock 사용자 계정에서는 ‘dev-stock-application’ Application의 권한이 없어 목록에 보이지 않습니다.

### Step 3.3. Login using Web UI

Web UI에 dev-stock 사용자 계정으로 로그인 하고 Application, Cluster, Project, Account를 확인 합니다.

![login_argocd_server_03.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_03.png)

![argocd_Application_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Application_01.png)

![argocd_Project_02.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Project_02.png)

![argocd_Cluster_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Cluster_01.png)

![argocd_Account_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Account_01.png)

RBAC 권한에 맞게 잘 동작 하는 것이 확인되네요.

여기까지 User Management with RBAC Configuration에 대해서 알아 보았습니다.

&nbsp;

## Official Website

- Website
    - [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
    - User Management
        - Overview : [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
        - Keycloak : [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/keycloak/](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/keycloak/)
        - RBAC : [https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
    - RBAC rules for managing GnuPG keys
        - [https://argo-cd.readthedocs.io/en/stable/user-guide/gpg-verification/#rbac-rules-for-managing-gnupg-keys](https://argo-cd.readthedocs.io/en/stable/user-guide/gpg-verification/#rbac-rules-for-managing-gnupg-keys)
    - Projects
        - [https://argo-cd.readthedocs.io/en/stable/user-guide/projects/](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- GitHub
    - [https://github.com/argoproj/argo-cd/](https://github.com/argoproj/argo-cd/)
    - Operator : [https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual](https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual)
- Artifact Hub
    - [https://artifacthub.io/packages/helm/argo/argo-cd](https://artifacthub.io/packages/helm/argo/argo-cd)

&nbsp;

## Reference

- [https://medium.com/geekculture/create-a-new-user-in-argocd-using-the-cli-and-configmap-8cbb27cf5904](https://medium.com/geekculture/create-a-new-user-in-argocd-using-the-cli-and-configmap-8cbb27cf5904)
- [https://medium.com/yapi-kredi-teknoloji/argo-cd-ldap-authentication-and-rbac-configuration-7c1b7b0cb7a1](https://medium.com/yapi-kredi-teknoloji/argo-cd-ldap-authentication-and-rbac-configuration-7c1b7b0cb7a1)

&nbsp;

##

**END**