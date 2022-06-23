---

2022.03. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

## Overview

이 문서에서는 ***Argo CD***의 *CLI*, *Application Operator*, *API* 그리고 *Web UI* 다양한 방법을 사용하여 Sock Shop - A Microservice Demo Application 배포를 수행하는 것을 목표로 합니다.

&nbsp;

## Prerequisites

- [argocd](https://argo-cd.readthedocs.io/en/stable/cli_installation/) command-line tool
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) command-line tool
- [kubeconfig](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/) file (기본 위치 : Linux는 ~/.kube/config, $HOME/.kube/config 또는 Windows는 %USERPROFILE%/.kube/config)
- [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/) (for Ingress Object)
- [cURL](https://curl.se/) command-line tool
- [jq](https://stedolan.github.io/jq/) command-line JSON processor

&nbsp;

## Step 1. Deploy a Sock Shop Application

Sock Shop - A Microservice Demo Applicatio의 Helm Chart를 사용하여 배포를 하겠습니다.

그런데 Sock Shop의 Official Helm Chart는 Repository를 제공하지 않아, 필자가 Official Helm Chart를 약간 수정하여 생성한 GitHub의 Helm Chart Repository를 사용하겠습니다. 따라하시는 분들도 필자의 Helm Chart Repository를 사용해주시기 바랍니다.

- Custom sock-shop - Helm Chart Repository
    
    `https://jangjaelee.github.io/tutorials-argocd/stable/`
    

### Step 1.1. using Argo CD CLI

Argo CD의 가장 기본적인 도구로 사용하는 CLI(Command Line Interface)를 사용하여 Application을 생성하고 sock-shop을 배포 해보겠습니다.

```bash
$ argocd app create msa-demo \
--repo https://jangjaelee.github.io/tutorials-argocd/stable/ \
--helm-chart sock-shop \
--helm-set ingress.host=sock-shop.awx.kr \
--revision 0.3.0 \
--dest-namespace sock-shop \
--dest-server https://kubernetes.default.svc \
--sync-option CreateNamespace=true \
--sync-option Prune=true
application 'msa-demo' created
```

msa-demo 이름의 Application이 생성된 것을 확인 할 수 있습니다.

```bash
$ argocd app list
NAME                   CLUSTER                         NAMESPACE       PROJECT  STATUS     HEALTH   SYNCPOLICY  CONDITIONS  REPO                                                   PATH  TARGET
msa-demo               https://kubernetes.default.svc  sock-shop       default  OutOfSync  Missing  <none>      <none>      https://jangjaelee.github.io/tutorials-argocd/stable/        0.3.0
```

그러나 STATUS가 OutOfSync로 실제 sock-shop은 배포되지 않았습니다. 이는 Application이 생성되고 Kubernetes 리소스가 생성되지 않은 초기 상태이기 때문입니다.

Application을 Sync(동기화)로 배포를 진행하고 msa-demo Application의 상태를 확인해보겠습니다.

```bash
$ argocd app sync msa-demo
TIMESTAMP                  GROUP                    KIND   NAMESPACE                  NAME          STATUS    HEALTH        HOOK  MESSAGE
2022-03-24T23:07:48+09:00                        Service   sock-shop              rabbitmq        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop             front-end        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop            session-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop              shipping        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop              rabbitmq        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop          queue-master        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop          catalogue-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop             front-end        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop                  user        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop              carts-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop             catalogue        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop                orders        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop                 carts        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop              shipping        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop               user-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00  networking.k8s.io     Ingress   sock-shop  msa-demo-sock-shop-ingress  OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop              carts-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop                orders        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop             orders-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop               payment        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop             catalogue        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop          catalogue-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop               payment        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop            session-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop                  user        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop                 carts        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop             orders-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00                        Service   sock-shop               user-db        OutOfSync  Missing
2022-03-24T23:07:48+09:00   apps              Deployment   sock-shop          queue-master        OutOfSync  Missing
2022-03-24T23:07:50+09:00          Namespace                         sock-shop   Running   Synced              namespace/sock-shop created
2022-03-24T23:07:50+09:00            Service   sock-shop          catalogue-db    Synced  Healthy
2022-03-24T23:07:50+09:00            Service   sock-shop                orders    Synced  Healthy
2022-03-24T23:07:50+09:00            Service   sock-shop             front-end    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop              rabbitmq    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop               payment    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop              carts-db    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop             catalogue    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop            session-db    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop               user-db    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop                 carts    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop          queue-master    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop              shipping    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop                  user    Synced  Healthy
2022-03-24T23:07:51+09:00            Service   sock-shop             orders-db    Synced  Healthy
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop          catalogue-db        OutOfSync  Missing              deployment.apps/catalogue-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop             orders-db        OutOfSync  Missing              deployment.apps/orders-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop               user-db        OutOfSync  Missing              deployment.apps/user-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop                orders        OutOfSync  Missing              deployment.apps/orders created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop              rabbitmq        OutOfSync  Missing              deployment.apps/rabbitmq created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop                 carts        OutOfSync  Missing              deployment.apps/carts created
2022-03-24T23:07:51+09:00                        Service   sock-shop              shipping          Synced   Healthy              service/shipping created
2022-03-24T23:07:51+09:00                        Service   sock-shop                 carts          Synced   Healthy              service/carts created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop            session-db        OutOfSync  Missing              deployment.apps/session-db created
2022-03-24T23:07:51+09:00                        Service   sock-shop            session-db          Synced   Healthy              service/session-db created
2022-03-24T23:07:51+09:00                        Service   sock-shop               payment          Synced   Healthy              service/payment created
2022-03-24T23:07:51+09:00                      Namespace                         sock-shop        Succeeded   Synced              namespace/sock-shop created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop                  user        OutOfSync  Missing              deployment.apps/user created
2022-03-24T23:07:51+09:00                        Service   sock-shop             orders-db          Synced   Healthy              service/orders-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop              carts-db        OutOfSync  Missing              deployment.apps/carts-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop             catalogue        OutOfSync  Missing              deployment.apps/catalogue created
2022-03-24T23:07:51+09:00                        Service   sock-shop                orders          Synced   Healthy              service/orders created
2022-03-24T23:07:51+09:00                        Service   sock-shop          queue-master          Synced   Healthy              service/queue-master created
2022-03-24T23:07:51+09:00                        Service   sock-shop              rabbitmq          Synced   Healthy              service/rabbitmq created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop               payment        OutOfSync  Missing              deployment.apps/payment created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop          queue-master        OutOfSync  Missing              deployment.apps/queue-master created
2022-03-24T23:07:51+09:00                        Service   sock-shop             front-end          Synced   Healthy              service/front-end created
2022-03-24T23:07:51+09:00                        Service   sock-shop             catalogue          Synced   Healthy              service/catalogue created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop             front-end        OutOfSync  Missing              deployment.apps/front-end created
2022-03-24T23:07:51+09:00                        Service   sock-shop               user-db          Synced   Healthy              service/user-db created
2022-03-24T23:07:51+09:00   apps              Deployment   sock-shop              shipping        OutOfSync  Missing              deployment.apps/shipping created
2022-03-24T23:07:51+09:00                        Service   sock-shop                  user          Synced   Healthy              service/user created
2022-03-24T23:07:51+09:00                        Service   sock-shop          catalogue-db          Synced   Healthy              service/catalogue-db created
2022-03-24T23:07:51+09:00                        Service   sock-shop              carts-db          Synced   Healthy              service/carts-db created
2022-03-24T23:07:51+09:00  networking.k8s.io     Ingress   sock-shop  msa-demo-sock-shop-ingress  OutOfSync  Missing              ingress.networking.k8s.io/msa-demo-sock-shop-ingress created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop               payment    Synced  Progressing              deployment.apps/payment created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop              carts-db    Synced  Progressing              deployment.apps/carts-db created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop          catalogue-db    Synced  Progressing              deployment.apps/catalogue-db created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop             catalogue    Synced  Progressing              deployment.apps/catalogue created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop              shipping    Synced  Progressing              deployment.apps/shipping created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop             orders-db    Synced  Progressing              deployment.apps/orders-db created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop                 carts    Synced  Progressing              deployment.apps/carts created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop                  user    Synced  Progressing              deployment.apps/user created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop               user-db    Synced  Progressing              deployment.apps/user-db created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop            session-db    Synced  Progressing              deployment.apps/session-db created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop             front-end    Synced  Progressing              deployment.apps/front-end created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop              rabbitmq    Synced  Progressing              deployment.apps/rabbitmq created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop          queue-master    Synced  Progressing              deployment.apps/queue-master created
2022-03-24T23:07:51+09:00   apps  Deployment   sock-shop                orders    Synced  Progressing              deployment.apps/orders created

Name:               msa-demo
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          sock-shop
URL:                https://argocd.awx.kr/applications/msa-demo
Repo:               https://jangjaelee.github.io/tutorials-argocd/stable/
Target:             0.3.0
Path:
SyncWindow:         Sync Allowed
Sync Policy:        <none>
Sync Status:        Synced to 0.3.0
Health Status:      Progressing

Operation:          Sync
Sync Revision:      0.3.0
Phase:              Succeeded
Start:              2022-03-24 23:07:48 +0900 KST
Finished:           2022-03-24 23:07:51 +0900 KST
Duration:           3s
Message:            successfully synced (all tasks run)

GROUP              KIND        NAMESPACE  NAME                        STATUS     HEALTH       HOOK  MESSAGE
                   Namespace              sock-shop                   Succeeded  Synced             namespace/sock-shop created
                   Service     sock-shop  orders                      Synced     Healthy            service/orders created
                   Service     sock-shop  catalogue-db                Synced     Healthy            service/catalogue-db created
                   Service     sock-shop  front-end                   Synced     Healthy            service/front-end created
                   Service     sock-shop  session-db                  Synced     Healthy            service/session-db created
                   Service     sock-shop  carts-db                    Synced     Healthy            service/carts-db created
                   Service     sock-shop  catalogue                   Synced     Healthy            service/catalogue created
                   Service     sock-shop  payment                     Synced     Healthy            service/payment created
                   Service     sock-shop  rabbitmq                    Synced     Healthy            service/rabbitmq created
                   Service     sock-shop  shipping                    Synced     Healthy            service/shipping created
                   Service     sock-shop  user-db                     Synced     Healthy            service/user-db created
                   Service     sock-shop  carts                       Synced     Healthy            service/carts created
                   Service     sock-shop  queue-master                Synced     Healthy            service/queue-master created
                   Service     sock-shop  orders-db                   Synced     Healthy            service/orders-db created
                   Service     sock-shop  user                        Synced     Healthy            service/user created
apps               Deployment  sock-shop  carts-db                    Synced     Progressing        deployment.apps/carts-db created
apps               Deployment  sock-shop  shipping                    Synced     Progressing        deployment.apps/shipping created
apps               Deployment  sock-shop  session-db                  Synced     Progressing        deployment.apps/session-db created
apps               Deployment  sock-shop  catalogue-db                Synced     Progressing        deployment.apps/catalogue-db created
apps               Deployment  sock-shop  catalogue                   Synced     Progressing        deployment.apps/catalogue created
apps               Deployment  sock-shop  orders-db                   Synced     Progressing        deployment.apps/orders-db created
apps               Deployment  sock-shop  user-db                     Synced     Progressing        deployment.apps/user-db created
apps               Deployment  sock-shop  payment                     Synced     Progressing        deployment.apps/payment created
apps               Deployment  sock-shop  orders                      Synced     Progressing        deployment.apps/orders created
apps               Deployment  sock-shop  user                        Synced     Progressing        deployment.apps/user created
apps               Deployment  sock-shop  rabbitmq                    Synced     Progressing        deployment.apps/rabbitmq created
apps               Deployment  sock-shop  carts                       Synced     Progressing        deployment.apps/carts created
apps               Deployment  sock-shop  front-end                   Synced     Progressing        deployment.apps/front-end created
apps               Deployment  sock-shop  queue-master                Synced     Progressing        deployment.apps/queue-master created
networking.k8s.io  Ingress     sock-shop  msa-demo-sock-shop-ingress  Synced     Progressing        ingress.networking.k8s.io/msa-demo-sock-shop-ingress created

$ argocd app list
NAME                   CLUSTER                         NAMESPACE       PROJECT  STATUS  HEALTH       SYNCPOLICY  CONDITIONS  REPO                                                   PATH  TARGET
msa-demo               https://kubernetes.default.svc  sock-shop       default  Synced  Progressing  <none>      <none>      https://jangjaelee.github.io/tutorials-argocd/stable/        0.3.0
```

Sync로 상태를 동기화 하고 Application 목록을 보면 HEALTH가 Progressing으로 아직 배포가 진행되고 있음을 알 수 있습니다.

sock-shop MSA Demo가 가볍지는 않아 여러분의 실습 환경에 따라 다르지만 몇분에서 10분 이상 소요됩니다.

```bash
$ argocd app list
NAME                   CLUSTER                         NAMESPACE       PROJECT  STATUS  HEALTH   SYNCPOLICY  CONDITIONS  REPO                                                   PATH  TARGET
msa-demo               https://kubernetes.default.svc  sock-shop       default  Synced  Healthy  <none>      <none>      https://jangjaelee.github.io/tutorials-argocd/stable/        0.3.0
```

배포가 완료된 후에는 HEALTH가 Healthy로 변경 됩니다.

지금까지 Argo CD CLI를 사용하여 Application을 배포하는 방법을 알아 보았습니다.

다음 진행을 위해 Argo CD CLI롤 사용하여 배포한 Application을 삭제 합니다.

```bash
$ argocd app delete msa-demo
Are you sure you want to delete 'msa-demo' and all its resources? [y/n]
y

$ kubectl delete ns sock-shop
namespace "sock-shop" deleted
```

이외에도 Argo CD CLI는 Application의 자세한 상태와 리소스 목록 확인도 가능 합니다.

- Application 자세한 상태
    
    ```bash
    $ argocd app get msa-demo
    Name:               msa-demo
    Project:            default
    Server:             https://kubernetes.default.svc
    Namespace:          sock-shop
    URL:                https://argocd.awx.kr/applications/msa-demo
    Repo:               https://jangjaelee.github.io/tutorials-argocd/stable/
    Target:             0.3.0
    Path:
    SyncWindow:         Sync Allowed
    Sync Policy:        <none>
    Sync Status:        Synced to 0.3.0
    Health Status:      Progressing
    
    GROUP              KIND        NAMESPACE  NAME                        STATUS  HEALTH       HOOK  MESSAGE
                       Service     sock-shop  user-db                     Synced  Healthy            service/user-db created
                       Service     sock-shop  queue-master                Synced  Healthy            service/queue-master created
                       Service     sock-shop  session-db                  Synced  Healthy            service/session-db created
                       Service     sock-shop  payment                     Synced  Healthy            service/payment created
                       Service     sock-shop  front-end                   Synced  Healthy            service/front-end created
                       Service     sock-shop  catalogue-db                Synced  Healthy            service/catalogue-db created
                       Service     sock-shop  shipping                    Synced  Healthy            service/shipping created
                       Service     sock-shop  carts                       Synced  Healthy            service/carts created
                       Service     sock-shop  user                        Synced  Healthy            service/user created
                       Service     sock-shop  catalogue                   Synced  Healthy            service/catalogue created
                       Service     sock-shop  orders-db                   Synced  Healthy            service/orders-db created
                       Service     sock-shop  orders                      Synced  Healthy            service/orders created
                       Service     sock-shop  carts-db                    Synced  Healthy            service/carts-db created
                       Service     sock-shop  rabbitmq                    Synced  Healthy            service/rabbitmq created
    apps               Deployment  sock-shop  rabbitmq                    Synced  Healthy            deployment.apps/rabbitmq created
    apps               Deployment  sock-shop  carts                       Synced  Progressing        deployment.apps/carts created
    apps               Deployment  sock-shop  carts-db                    Synced  Healthy            deployment.apps/carts-db created
    apps               Deployment  sock-shop  shipping                    Synced  Progressing        deployment.apps/shipping created
    apps               Deployment  sock-shop  user                        Synced  Healthy            deployment.apps/user created
    apps               Deployment  sock-shop  orders-db                   Synced  Healthy            deployment.apps/orders-db created
    apps               Deployment  sock-shop  session-db                  Synced  Healthy            deployment.apps/session-db created
    apps               Deployment  sock-shop  catalogue-db                Synced  Healthy            deployment.apps/catalogue-db created
    apps               Deployment  sock-shop  catalogue                   Synced  Healthy            deployment.apps/catalogue created
    apps               Deployment  sock-shop  orders                      Synced  Healthy            deployment.apps/orders created
    apps               Deployment  sock-shop  front-end                   Synced  Healthy            deployment.apps/front-end created
    apps               Deployment  sock-shop  queue-master                Synced  Healthy            deployment.apps/queue-master created
    apps               Deployment  sock-shop  payment                     Synced  Healthy            deployment.apps/payment created
    apps               Deployment  sock-shop  user-db                     Synced  Healthy            deployment.apps/user-db created
    networking.k8s.io  Ingress     sock-shop  msa-demo-sock-shop-ingress  Synced  Healthy            ingress.networking.k8s.io/msa-demo-sock-shop-ingress created
    ```
    
- Application 리소스
    
    ```bash
    $ argocd app resources msa-demo
    GROUP              KIND        NAMESPACE  NAME                        ORPHANED
                       Service     sock-shop  carts                       No
                       Service     sock-shop  carts-db                    No
                       Service     sock-shop  catalogue                   No
                       Service     sock-shop  catalogue-db                No
                       Service     sock-shop  front-end                   No
                       Service     sock-shop  orders                      No
                       Service     sock-shop  orders-db                   No
                       Service     sock-shop  payment                     No
                       Service     sock-shop  queue-master                No
                       Service     sock-shop  rabbitmq                    No
                       Service     sock-shop  session-db                  No
                       Service     sock-shop  shipping                    No
                       Service     sock-shop  user                        No
                       Service     sock-shop  user-db                     No
    apps               Deployment  sock-shop  carts                       No
    apps               Deployment  sock-shop  carts-db                    No
    apps               Deployment  sock-shop  catalogue                   No
    apps               Deployment  sock-shop  catalogue-db                No
    apps               Deployment  sock-shop  front-end                   No
    apps               Deployment  sock-shop  orders                      No
    apps               Deployment  sock-shop  orders-db                   No
    apps               Deployment  sock-shop  payment                     No
    apps               Deployment  sock-shop  queue-master                No
    apps               Deployment  sock-shop  rabbitmq                    No
    apps               Deployment  sock-shop  session-db                  No
    apps               Deployment  sock-shop  shipping                    No
    apps               Deployment  sock-shop  user                        No
    apps               Deployment  sock-shop  user-db                     No
    networking.k8s.io  Ingress     sock-shop  msa-demo-sock-shop-ingress  No
    ```
    

추가적인 자세한 옵션들은 아래 링크를 참조 하시기 바랍니다.

🌐 [https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app/](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app/)

만약, Helm Chart가 아닌 방법을 사용하고 싶다면 아래의 예제를 참조 하시기 바랍니다.

```bash
$ argocd app create
Create an application

Usage:
  argocd app create APPNAME [flags]

Examples:

        # Create a directory app
        argocd app create guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path guestbook --dest-namespace default --dest-server https://kubernetes.default.svc --directory-recurse

        # Create a Jsonnet app
        argocd app create jsonnet-guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path jsonnet-guestbook --dest-namespace default --dest-server https://kubernetes.default.svc --jsonnet-ext-str replicas=2

        # Create a Helm app
        argocd app create helm-guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path helm-guestbook --dest-namespace default --dest-server https://kubernetes.default.svc --helm-set replicaCount=2

        # Create a Helm app from a Helm repo
        argocd app create nginx-ingress --repo https://charts.helm.sh/stable --helm-chart nginx-ingress --revision 1.24.3 --dest-namespace default --dest-server https://kubernetes.default.svc

        # Create a Kustomize app
        argocd app create kustomize-guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path kustomize-guestbook --dest-namespace default --dest-server https://kubernetes.default.svc --kustomize-image gcr.io/heptio-images/ks-guestbook-demo:0.1

        # Create a app using a custom tool:
        argocd app create ksane --repo https://github.com/argoproj/argocd-example-apps.git --path plugins/kasane --dest-namespace default --dest-server https://kubernetes.default.svc --config-management-plugin kasane
```

### Step 1.2. using Application Operator

Argo CD의 내장된 Operator 중에 하나인 Application CRD를 사용하여 Application을 배포 해보겠습니다.

```bash
$ cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: msa-demo
  namespace: argocd
spec:
  destination:
    namespace: sock-shop
    server: https://kubernetes.default.svc
  project: default
  source:
    chart: sock-shop
    helm:
      values: |-
        ingress:
          host: sock-shop.awx.kr
    repoURL: https://jangjaelee.github.io/tutorials-argocd/stable/
    targetRevision: 0.3.0
  syncPolicy:
    automated: {}
    syncOptions:
    - CreateNamespace=true
    - Prune=true
EOF
application.argoproj.io/msa-demo created
```

Operator를 사용하여 Application을 배포를 했으니 Kubernetes Resources를 확인 해보겠습니다.

```bash
$ kubectl get applications -n argocd -o wide
NAME                    SYNC STATUS   HEALTH STATUS   REVISION
msa-demo                Synced        Progressing     0.3.0

$ kubectl get all,ing -n sock-shop
NAME                                READY   STATUS    RESTARTS   AGE
pod/carts-db-6f795f457f-pgxz8       1/1     Running   0          17s
pod/carts-fc67c9856-gxzkm           0/1     Running   0          18s
pod/catalogue-5c97768895-tgnl8      0/1     Running   0          17s
pod/catalogue-db-57b7f84c85-c4vbp   1/1     Running   0          18s
pod/front-end-666576787-v8mj4       0/1     Running   0          18s
pod/orders-88fc54dbb-qtwlt          0/1     Running   0          18s
pod/orders-db-7d8d6c6b9f-ttmfx      1/1     Running   0          18s
pod/payment-74c48c5d49-mzf6g        0/1     Running   0          17s
pod/queue-master-5d87cb98bd-8qqfb   0/1     Running   0          18s
pod/rabbitmq-7b5557796d-rjqrh       1/1     Running   0          17s
pod/session-db-7465c56cb7-l2rsg     1/1     Running   0          18s
pod/shipping-845bb97559-d8znm       0/1     Running   0          17s
pod/user-69c5b74466-6kq9n           0/1     Running   0          18s
pod/user-db-57cd6d5c54-k856r        1/1     Running   0          18s

NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/carts          ClusterIP   10.99.217.139    <none>        80/TCP         18s
service/carts-db       ClusterIP   10.99.50.246     <none>        27017/TCP      18s
service/catalogue      ClusterIP   10.102.125.10    <none>        80/TCP         18s
service/catalogue-db   ClusterIP   10.105.130.124   <none>        3306/TCP       18s
service/front-end      NodePort    10.97.160.13     <none>        80:30001/TCP   18s
service/orders         ClusterIP   10.108.232.255   <none>        80/TCP         18s
service/orders-db      ClusterIP   10.103.141.213   <none>        27017/TCP      18s
service/payment        ClusterIP   10.101.203.37    <none>        80/TCP         18s
service/queue-master   ClusterIP   10.102.143.192   <none>        80/TCP         18s
service/rabbitmq       ClusterIP   10.98.93.96      <none>        5672/TCP       18s
service/session-db     ClusterIP   10.105.25.81     <none>        6379/TCP       18s
service/shipping       ClusterIP   10.96.203.185    <none>        80/TCP         18s
service/user           ClusterIP   10.101.209.67    <none>        80/TCP         18s
service/user-db        ClusterIP   10.109.140.24    <none>        27017/TCP      18s

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/carts          0/1     1            0           18s
deployment.apps/carts-db       1/1     1            1           18s
deployment.apps/catalogue      0/1     1            0           18s
deployment.apps/catalogue-db   1/1     1            1           18s
deployment.apps/front-end      0/1     1            0           18s
deployment.apps/orders         0/1     1            0           18s
deployment.apps/orders-db      1/1     1            1           18s
deployment.apps/payment        0/1     1            0           18s
deployment.apps/queue-master   0/1     1            0           18s
deployment.apps/rabbitmq       1/1     1            1           18s
deployment.apps/session-db     1/1     1            1           18s
deployment.apps/shipping       0/1     1            0           18s
deployment.apps/user           0/1     1            0           18s
deployment.apps/user-db        1/1     1            1           18s

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/carts-db-6f795f457f       1         1         1       17s
replicaset.apps/carts-fc67c9856           1         1         0       18s
replicaset.apps/catalogue-5c97768895      1         1         0       18s
replicaset.apps/catalogue-db-57b7f84c85   1         1         1       18s
replicaset.apps/front-end-666576787       1         1         0       18s
replicaset.apps/orders-88fc54dbb          1         1         0       18s
replicaset.apps/orders-db-7d8d6c6b9f      1         1         1       18s
replicaset.apps/payment-74c48c5d49        1         1         0       18s
replicaset.apps/queue-master-5d87cb98bd   1         1         0       18s
replicaset.apps/rabbitmq-7b5557796d       1         1         1       17s
replicaset.apps/session-db-7465c56cb7     1         1         1       18s
replicaset.apps/shipping-845bb97559       1         1         0       18s
replicaset.apps/user-69c5b74466           1         1         0       18s
replicaset.apps/user-db-57cd6d5c54        1         1         1       18s

NAME                                                   CLASS   HOSTS              ADDRESS         PORTS   AGE
ingress.networking.k8s.io/msa-demo-sock-shop-ingress   nginx   sock-shop.awx.kr   192.168.1.181   80      18s
```

이와 같이 Argo CD Operator (Application CRD)를 사용하여 Application 배포하는 방법을 알아 보았습니다.

다음 진행을 위해 Application을 삭제 합니다. 삭제를 위해 sock-shop의 Kubernetes Resources를 개별적으로 삭제하는 것이 아니라 Argo CD Operator (Application CRD) 삭제하는 것으로 Application을 삭제 할 수 있습니다.

```bash

$ kubectl delete application/msa-demo -n argocd
application.argoproj.io "msa-demo" deleted

$ kubectl delete ns sock-shop
namespace "sock-shop" deleted
```

### Step 1.3. using API

Argo CD는 API를 제공 하고 있으며, API Documentation을 Swagger UI를 사용하여 제공 하고 있습니다.
Argo CD Web UI는 `/swagger-ui` 에서 찾을 수 있습니다.

- `http://{{hostname}/swagger-ui`

필자는 [argocd.awx.kr](http://argocd.awx.kr) 도메인을 사용 하고 있으며, 여러분들은 설치에 정의한 Argo CD Web UI 접속 주소를 사용 하시면 됩니다.

![argocd_API.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_API.png)

API를 사용하기 위해서는 인증(authentication)을 위한 토큰(token)이 필요하며, Local User에 API 접근과 토큰(token) 생성을 할 수 있게 `argocd-cm ConfigMap`에 apiKey 기능을 정의 해야 합니다.

apiKey 기능 정의를 위해서는 Argo CD - User Management 문서를 참조하시기 바랍니다.

🌐 [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/#create-new-user](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/#create-new-user)

API 접근 인증을 위한 토큰을 생성 합니다.

```bash
$ argocd account generate-token
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhcmdvY2QiLCJzdWIiOiJhZG1pbjphcGlLZXkiLCJuYmYiOjE2NDgxMzQ1ODgsImlhdCI6MTY0ODEzNDU4OCwianRpIjoiNTk1OWVjM2UtMGVmZC00YmY5LWE0NzAtMmU2M2QwYTg4NzNmIn0.V26-kLUTYMreIIxfcppRWZs6-HKMUPFaLpiLomjHFeE
```

생성된 토큰은 API 연결시 HTTP Authorization header에 Bearer로 인증을 할 것 이므로 메모장에 복사해 주시기 바랍니다.

아래 JSON 내용을 복사하여 msa-demo.json 파일로 생성하세요.

```json
{
  "metadata": {
    "name": "msa-demo",
    "namespace": "argocd"
  },
  "spec": {
    "source": {
      "repoURL": "https://jangjaelee.github.io/tutorials-argocd/stable/",
      "targetRevision": "0.3.0",
      "helm": {
        "values": "ingress:\n  host: sock-shop.awx.kr"
      },
      "chart": "sock-shop"
    },
    "destination": {
      "server": "https://kubernetes.default.svc",
      "namespace": "sock-shop"
    },
    "project": "default",
    "syncPolicy": {
      "syncOptions": [
        "CreateNamespace=true",
        "Prune=true"
      ]
    }
  }
}
```

파일 생성을 완료 하였으면, Application을 배포 하겠습니다.

```bash
$ curl --silent --request POST \
--url https://argocd.awx.kr/api/v1/applications \
-H "Content-Type: application/json" \
-H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhcmdvY2QiLCJzdWIiOiJhZG1pbjphcGlLZXkiLCJuYmYiOjE2NDgxMzQ1ODgsImlhdCI6MTY0ODEzNDU4OCwianRpIjoiNTk1OWVjM2UtMGVmZC00YmY5LWE0NzAtMmU2M2QwYTg4NzNmIn0.V26-kLUTYMreIIxfcppRWZs6-HKMUPFaLpiLomjHFeE" \
--data @msa-demo.json \
| jq

{
  "metadata": {
    "name": "msa-demo",
    "namespace": "argocd",
    "uid": "8747db92-0841-4292-81c1-f63391706dcb",
    "resourceVersion": "2587843",
    "generation": 1,
    "creationTimestamp": "2022-03-24T15:18:17Z",
    "managedFields": [
      {
        "manager": "Go-http-client",
        "operation": "Update",
        "apiVersion": "argoproj.io/v1alpha1",
        "time": "2022-03-24T15:18:17Z",
        "fieldsType": "FieldsV1",
        "fieldsV1": {
          "f:spec": {
            ".": {},
            "f:destination": {
              ".": {},
              "f:namespace": {},
              "f:server": {}
            },
            "f:project": {},
            "f:source": {
              ".": {},
              "f:chart": {},
              "f:helm": {
                ".": {},
                "f:values": {}
              },
              "f:repoURL": {},
              "f:targetRevision": {}
            },
            "f:syncPolicy": {
              ".": {},
              "f:syncOptions": {}
            }
          },
          "f:status": {
            ".": {},
            "f:health": {},
            "f:summary": {},
            "f:sync": {
              ".": {},
              "f:comparedTo": {
                ".": {},
                "f:destination": {},
                "f:source": {
                  ".": {},
                  "f:repoURL": {}
                }
              },
              "f:status": {}
            }
          }
        }
      }
    ]
  },
  "spec": {
    "source": {
      "repoURL": "https://jangjaelee.github.io/tutorials-argocd/stable/",
      "targetRevision": "0.3.0",
      "helm": {
        "values": "ingress:\n  host: sock-shop.awx.kr"
      },
      "chart": "sock-shop"
    },
    "destination": {
      "server": "https://kubernetes.default.svc",
      "namespace": "sock-shop"
    },
    "project": "default",
    "syncPolicy": {
      "syncOptions": [
        "CreateNamespace=true",
        "Prune=true"
      ]
    }
  },
  "status": {
    "sync": {
      "status": "",
      "comparedTo": {
        "source": {
          "repoURL": ""
        },
        "destination": {}
      }
    },
    "health": {},
    "summary": {}
  }
}
```

Application이 생성되고 Kubernetes 리소스가 생성되지 않은 초기 상태이기 때문입니다. Application을 Sync(동기화)로 배포를 진행하고 msa-demo Application의 상태를 확인해보겠습니다.

```bash
$ curl --silent --request POST \
--url https://argocd.awx.kr/api/v1/applications/msa-demo/sync \
-H "Content-Type: application/json" \
-H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhcmdvY2QiLCJzdWIiOiJhZG1pbjphcGlLZXkiLCJuYmYiOjE2NDgxMzQ1ODgsImlhdCI6MTY0ODEzNDU4OCwianRpIjoiNTk1OWVjM2UtMGVmZC00YmY5LWE0NzAtMmU2M2QwYTg4NzNmIn0.V26-kLUTYMreIIxfcppRWZs6-HKMUPFaLpiLomjHFeE" \
| jq

$ kubectl get all,ing -n sock-shop
NAME                                READY   STATUS    RESTARTS   AGE
pod/carts-db-6f795f457f-pgxz8       1/1     Running   0          36m
pod/carts-fc67c9856-gxzkm           1/1     Running   0          36m
pod/catalogue-5c97768895-tgnl8      1/1     Running   0          36m
pod/catalogue-db-57b7f84c85-c4vbp   1/1     Running   0          36m
pod/front-end-666576787-v8mj4       1/1     Running   0          36m
pod/orders-88fc54dbb-qtwlt          1/1     Running   0          36m
pod/orders-db-7d8d6c6b9f-ttmfx      1/1     Running   0          36m
pod/payment-74c48c5d49-mzf6g        1/1     Running   0          36m
pod/queue-master-5d87cb98bd-8qqfb   1/1     Running   0          36m
pod/rabbitmq-7b5557796d-rjqrh       1/1     Running   0          36m
pod/session-db-7465c56cb7-l2rsg     1/1     Running   0          36m
pod/shipping-845bb97559-d8znm       1/1     Running   0          36m
pod/user-69c5b74466-6kq9n           1/1     Running   0          36m
pod/user-db-57cd6d5c54-k856r        1/1     Running   0          36m

NAME                   TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/carts          ClusterIP   10.99.217.139    <none>        80/TCP         36m
service/carts-db       ClusterIP   10.99.50.246     <none>        27017/TCP      36m
service/catalogue      ClusterIP   10.102.125.10    <none>        80/TCP         36m
service/catalogue-db   ClusterIP   10.105.130.124   <none>        3306/TCP       36m
service/front-end      NodePort    10.97.160.13     <none>        80:30001/TCP   36m
service/orders         ClusterIP   10.108.232.255   <none>        80/TCP         36m
service/orders-db      ClusterIP   10.103.141.213   <none>        27017/TCP      36m
service/payment        ClusterIP   10.101.203.37    <none>        80/TCP         36m
service/queue-master   ClusterIP   10.102.143.192   <none>        80/TCP         36m
service/rabbitmq       ClusterIP   10.98.93.96      <none>        5672/TCP       36m
service/session-db     ClusterIP   10.105.25.81     <none>        6379/TCP       36m
service/shipping       ClusterIP   10.96.203.185    <none>        80/TCP         36m
service/user           ClusterIP   10.101.209.67    <none>        80/TCP         36m
service/user-db        ClusterIP   10.109.140.24    <none>        27017/TCP      36m

NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/carts          1/1     1            1           36m
deployment.apps/carts-db       1/1     1            1           36m
deployment.apps/catalogue      1/1     1            1           36m
deployment.apps/catalogue-db   1/1     1            1           36m
deployment.apps/front-end      1/1     1            1           36m
deployment.apps/orders         1/1     1            1           36m
deployment.apps/orders-db      1/1     1            1           36m
deployment.apps/payment        1/1     1            1           36m
deployment.apps/queue-master   1/1     1            1           36m
deployment.apps/rabbitmq       1/1     1            1           36m
deployment.apps/session-db     1/1     1            1           36m
deployment.apps/shipping       1/1     1            1           36m
deployment.apps/user           1/1     1            1           36m
deployment.apps/user-db        1/1     1            1           36m

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/carts-db-6f795f457f       1         1         1       36m
replicaset.apps/carts-fc67c9856           1         1         1       36m
replicaset.apps/catalogue-5c97768895      1         1         1       36m
replicaset.apps/catalogue-db-57b7f84c85   1         1         1       36m
replicaset.apps/front-end-666576787       1         1         1       36m
replicaset.apps/orders-88fc54dbb          1         1         1       36m
replicaset.apps/orders-db-7d8d6c6b9f      1         1         1       36m
replicaset.apps/payment-74c48c5d49        1         1         1       36m
replicaset.apps/queue-master-5d87cb98bd   1         1         1       36m
replicaset.apps/rabbitmq-7b5557796d       1         1         1       36m
replicaset.apps/session-db-7465c56cb7     1         1         1       36m
replicaset.apps/shipping-845bb97559       1         1         1       36m
replicaset.apps/user-69c5b74466           1         1         1       36m
replicaset.apps/user-db-57cd6d5c54        1         1         1       36m

NAME                                                   CLASS   HOSTS              ADDRESS         PORTS   AGE
ingress.networking.k8s.io/msa-demo-sock-shop-ingress   nginx   sock-shop.awx.kr   192.168.1.181   80      36m
```

배포한 msa-demo Application의 정보를 가져올 수도 있습니다.

```bash
curl --silent --request GET \
--url https://argocd.awx.kr/api/v1/applications/msa-demo \
-H "Content-Type: application/json" \
-H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhcmdvY2QiLCJzdWIiOiJhZG1pbjphcGlLZXkiLCJuYmYiOjE2NDgxMzQ1ODgsImlhdCI6MTY0ODEzNDU4OCwianRpIjoiNTk1OWVjM2UtMGVmZC00YmY5LWE0NzAtMmU2M2QwYTg4NzNmIn0.V26-kLUTYMreIIxfcppRWZs6-HKMUPFaLpiLomjHFeE" \
| jq
```

지금까지 Argo CD API를 사용하여 Application 생성 및 배포하는 방법을 알아 보았습니다.

API를 사용하면 GitLab, GitHub, BitBucket 등의 CI/CD pipeline 자동화에 활용할 수 있습니다.

지금까지 생성한 리소스를 다음 진행을 위해 삭제 합니다.

```bash
$ curl --silent --request DELETE \
--url https://argocd.awx.kr/api/v1/applications/msa-demo \
-H "Content-Type: application/json" \
-H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhcmdvY2QiLCJzdWIiOiJhZG1pbjphcGlLZXkiLCJuYmYiOjE2NDgxMzQ1ODgsImlhdCI6MTY0ODEzNDU4OCwianRpIjoiNTk1OWVjM2UtMGVmZC00YmY5LWE0NzAtMmU2M2QwYTg4NzNmIn0.V26-kLUTYMreIIxfcppRWZs6-HKMUPFaLpiLomjHFeE" \
| jq

$ kubectl delete ns sock-shop
namespace "sock-shop" deleted
```

### Step 1.4. using Web UI

이제 마지막으로 쉽고 가장 많이 사용하는 방법인 Web UI 사용하여 가시성(visibility)을 확보하면서 Application을 생성(배포) 하는 방법을 진행해 보겠습니다.

Argo CD Web UI에 접속하고 로그인하고 `NEW APP` 버튼을 클릭하여 Application을 생성 합니다.

![argocd_Deploy_WebUI_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_01.png)

아래 그림의 빨간 밑줄의 참고하여 빈칸을 입력합니다. 만약, YAML로 넣으시고 싶으면 우측의 `EDIT AS YAML` 버튼을 클릭후 YAML 내용을 입력하면 됩니다.

모든 내용을 입력 하였으면 `CREATE` 버튼을 클릭합니다.

![argocd_Deploy_WebUI_02.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_02.png)

`msa-demo` Application이 생성 되었습니다.  Application을 Sync(동기화)로 진행을 위해 `SYNC` 버튼을 클릭 합니다.

![argocd_Deploy_WebUI_03.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_03.png)

![argocd_Deploy_WebUI_04.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_04.png)

Sync(동기화)가 되면 Kubernetes Resource의 배포가 진행 됩니다.

![argocd_Deploy_WebUI_05.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_05.png)

![argocd_Deploy_WebUI_06.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_06.png)

![argocd_Deploy_WebUI_07.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_07.png)

![argocd_Deploy_WebUI_08.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/argocd_Deploy_WebUI_08.png)

참 쉽죠잉~~!!

이 처럼 Argo CD Web UI를 사용하면 가시성(visibility)이 확보되어 몇번의 클릭과 입력 만으로 Application 배포를 할 수 있습니다.

지금까지 Step 1.1 ~ 1.4) 거치며 ***CLI*, *Application Operator(CRD)*, *API*, *Web UI***를 사용하여 Application을 생성 하는 방법을 알아 보았습니다.

&nbsp;

## Official Website

- Website
    - [https://argoproj.github.io](https://argoproj.github.io/)
    - [https://argoproj.github.io/cd](https://argoproj.github.io/cd)
    - [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
    - [https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
    - [https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/](https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/)
    - [https://argo-cd.readthedocs.io/en/stable/operator-manual/tls/](https://argo-cd.readthedocs.io/en/stable/operator-manual/tls/)
    - [https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
    - [https://argo-cd.readthedocs.io/en/stable/developer-guide/api-docs/](https://argo-cd.readthedocs.io/en/stable/developer-guide/api-docs/)
    - [https://argocd-operator.readthedocs.io/en/latest/reference/argocd/](https://argocd-operator.readthedocs.io/en/latest/reference/argocd/)
    - [https://argocd-operator.readthedocs.io/en/latest/reference/api.html/](https://argocd-operator.readthedocs.io/en/latest/reference/api.html/)
- GitHub
    - [https://github.com/argoproj/argo-cd/](https://github.com/argoproj/argo-cd/)
    - [https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/application.yaml](https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/application.yaml)
    - [https://github.com/argoproj-labs/argocd-operator/](https://github.com/argoproj-labs/argocd-operator/)
- Artifact Hub
    - [https://artifacthub.io/packages/helm/argo/argo-cd](https://artifacthub.io/packages/helm/argo/argo-cd)
- Slack
    - [https://argoproj.github.io/community/join-slack](https://argoproj.github.io/community/join-slack)

&nbsp;

## Sock Shop Website

- Website
    - [https://microservices-demo.github.io/](https://microservices-demo.github.io/)
- GitHub
    - ‣[https://github.com/microservices-demo/microservices-demo](https://github.com/microservices-demo/microservices-demo)

&nbsp;

## References

- [https://cloud.redhat.com/blog/continuous-delivery-with-helm-and-argo-cd](https://cloud.redhat.com/blog/continuous-delivery-with-helm-and-argo-cd)
- [https://redhat-scholars.github.io/argocd-tutorial/argocd-tutorial/index.html](https://redhat-scholars.github.io/argocd-tutorial/argocd-tutorial/index.html)
- [https://www.digitalocean.com/community/tutorials/how-to-deploy-to-kubernetes-using-argo-cd-and-gitops](https://www.digitalocean.com/community/tutorials/how-to-deploy-to-kubernetes-using-argo-cd-and-gitops)

&nbsp;

##

**END**