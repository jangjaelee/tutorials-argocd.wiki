---

2022.03. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

## Overview

이 문서는 선언적 GitOps 지속적 배포 기능을 제공하는 Argo CD를 쿠버네티스에 설치하고 WebUI의 접속에 대한 예제를 제공 하며, 다음의 내용으로 구성되어 있습니다.

- Argo CD 설치
- Argo CD CLI를 사용한 로그인 및 관리자 암호 변경
- Ingress 설정
- Argo CD 관리자 암호 초기화

&nbsp;

## Requirements

- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) command-line tool
- [kubeconfig](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/) file (기본 위치 : Linux는 ~/.kube/config, $HOME/.kube/config 또는 Windows는 %USERPROFILE%/.kube/config)

&nbsp;

## Step 1. Installing Argo CD

Argo CD는 manifest와 Helm 설치 두 가지 방법을 제공 합니다.

### Step 1.1. using Manifest

manifest YAML 파일을 사용하여 설치를 하기 위해서는 kubectl CLI가 필요하오니 필히 설치하시기 바랍니다.

이글을 작성하는 시점 (2022-03)을 기준으로 현재 Argo CD의 최신 버전은 V2.3.1 입니다.

```bash
$ kubectl create namespace argocd
$ kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io created
customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io created
customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io created
serviceaccount/argocd-application-controller created
serviceaccount/argocd-applicationset-controller created
serviceaccount/argocd-dex-server created
serviceaccount/argocd-notifications-controller created
serviceaccount/argocd-redis created
serviceaccount/argocd-server created
role.rbac.authorization.k8s.io/argocd-application-controller created
role.rbac.authorization.k8s.io/argocd-applicationset-controller created
role.rbac.authorization.k8s.io/argocd-dex-server created
role.rbac.authorization.k8s.io/argocd-notifications-controller created
role.rbac.authorization.k8s.io/argocd-server created
clusterrole.rbac.authorization.k8s.io/argocd-application-controller created
clusterrole.rbac.authorization.k8s.io/argocd-server created
rolebinding.rbac.authorization.k8s.io/argocd-application-controller created
rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller created
rolebinding.rbac.authorization.k8s.io/argocd-dex-server created
rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller created
rolebinding.rbac.authorization.k8s.io/argocd-redis created
rolebinding.rbac.authorization.k8s.io/argocd-server created
clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller created
clusterrolebinding.rbac.authorization.k8s.io/argocd-server created
configmap/argocd-cm created
configmap/argocd-cmd-params-cm created
configmap/argocd-gpg-keys-cm created
configmap/argocd-notifications-cm created
configmap/argocd-rbac-cm created
configmap/argocd-ssh-known-hosts-cm created
configmap/argocd-tls-certs-cm created
secret/argocd-notifications-secret created
secret/argocd-secret created
service/argocd-applicationset-controller created
service/argocd-dex-server created
service/argocd-metrics created
service/argocd-notifications-controller-metrics created
service/argocd-redis created
service/argocd-repo-server created
service/argocd-server created
service/argocd-server-metrics created
deployment.apps/argocd-applicationset-controller created
deployment.apps/argocd-dex-server created
deployment.apps/argocd-notifications-controller created
deployment.apps/argocd-redis created
deployment.apps/argocd-repo-server created
deployment.apps/argocd-server created
statefulset.apps/argocd-application-controller created
networkpolicy.networking.k8s.io/argocd-application-controller-network-policy created
networkpolicy.networking.k8s.io/argocd-dex-server-network-policy created
networkpolicy.networking.k8s.io/argocd-redis-network-policy created
networkpolicy.networking.k8s.io/argocd-repo-server-network-policy created
networkpolicy.networking.k8s.io/argocd-server-network-policy created
```

### Step 1.2. using Helm

Helm chart를 사용하여 설치를 하기 위해서는 Helm v3가 필요하오니 필히 설치하시기 바랍니다.

```bash
*# add argo helm repository*
$ argo https://argoproj.github.io/argo-helm
"argo" has been added to your repositories

*# update local argo chart information from chart repoistory*
$ helm repo update
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "argo" chart repository
Update Complete. ⎈Happy Helming!⎈

*# install*
$ helm install argocd argo/argo-cd -n argocd --create-namespace
NAME: argocd
LAST DEPLOYED: Wed Mar 16 15:33:48 2022
NAMESPACE: argocd
STATUS: deployed
REVISION: 1
NOTES:
In order to access the server UI you have the following options:

1. kubectl port-forward service/argocd-server -n argocd 8080:443

    and then open the browser on http://localhost:8080 and accept the certificate

2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/ingress.md#option-1-ssl-passthrough
      - Add the `--insecure` flag to `server.extraArgs` in the values file and terminate SSL at your ingress: https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/ingress.md#option-2-multiple-ingress-objects-and-hosts

After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

(You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://github.com/argoproj/argo-cd/blob/master/docs/getting_started.md#4-login-using-the-cli)
```

### Step 1.3. Argo CD resources

Helm을 사용하여 Argo CD 설치를 완료 했으니 설치된 리소스들을 확인해봅니다.

```bash
$ kubectl get all -n argocd
NAME                                                   READY   STATUS    RESTARTS   AGE
pod/argocd-application-controller-0                    1/1     Running   0          30s
pod/argocd-applicationset-controller-889959cc9-xfjkt   1/1     Running   0          30s
pod/argocd-dex-server-558467b776-mzwxb                 1/1     Running   0          30s
pod/argocd-notifications-controller-b8b488b87-c48rm    1/1     Running   0          30s
pod/argocd-redis-67cbfd5cf6-krsqw                      1/1     Running   0          30s
pod/argocd-repo-server-84ff6ffbcd-9vz5b                1/1     Running   0          29s
pod/argocd-server-f64fc67d9-26rmp                      1/1     Running   0          30s

NAME                                       TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
service/argocd-application-controller      ClusterIP   10.43.7.197    <none>        8082/TCP            30s
service/argocd-applicationset-controller   ClusterIP   10.43.101.48   <none>        7000/TCP            30s
service/argocd-dex-server                  ClusterIP   10.43.1.92     <none>        5556/TCP,5557/TCP   30s
service/argocd-redis                       ClusterIP   10.43.76.164   <none>        6379/TCP            30s
service/argocd-repo-server                 ClusterIP   10.43.91.98    <none>        8081/TCP            30s
service/argocd-server                      ClusterIP   10.43.19.147   <none>        80/TCP,443/TCP      30s

NAME                                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/argocd-applicationset-controller   1/1     1            1           30s
deployment.apps/argocd-dex-server                  1/1     1            1           30s
deployment.apps/argocd-notifications-controller    1/1     1            1           30s
deployment.apps/argocd-redis                       1/1     1            1           30s
deployment.apps/argocd-repo-server                 1/1     1            1           30s
deployment.apps/argocd-server                      1/1     1            1           30s

NAME                                                         DESIRED   CURRENT   READY   AGE
replicaset.apps/argocd-applicationset-controller-889959cc9   1         1         1       30s
replicaset.apps/argocd-dex-server-558467b776                 1         1         1       30s
replicaset.apps/argocd-notifications-controller-b8b488b87    1         1         1       30s
replicaset.apps/argocd-redis-67cbfd5cf6                      1         1         1       30s
replicaset.apps/argocd-repo-server-84ff6ffbcd                1         1         1       30s
replicaset.apps/argocd-server-f64fc67d9                      1         1         1       30s

NAME                                             READY   AGE
statefulset.apps/argocd-application-controller   1/1     30s
```

ArgoCD의 다양한 애플리케이션들이 (argocd-repo-server, argocd-server, argocd-application-controller, argocd-dex-server, argocd-redis) 설치된 것을 확인 할 수 있습니다.

### Step 1.4. High Availability (HA)

Argo CD는 대부분 상태 비저장으로 모든 데이터는 쿠버네티스 객제로 지속되며 etcd에 저장 됩니다.

Argo CD에서 사용하는 Redis는 오직 throw-away cache로만 사용되면 데이터가 소실되어도 rebuilt 하므로 기능에 문제가 발생하지는 않습니다.

그러함에도 Argo CD는 고가용성(HA)를 제공 하고 있으며, 고가용성 방식으로 설치를 알아보겠습니다.

표준 설치 방식과 마찬가지로 Manifest와 Helm 두 가지의 설치 방식을 제공 합니다.

- HA using Manifest
    
    ```bash
    $ kubectl create namespace argocd
    $ kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml
    ```
    
- HA using Helm

```bash
*# output values of argo-cd* 
$ helm show values argo/argo-cd > argocd-values.yaml
$ ls -al argocd-values.yaml
-rw------- 1 linux linux 2969  3월 16 15:42 argocd-values.yaml
```

helm chart의 values를 표준출력을 사용하여 파일로 생성후 적절하게 수정합니다.

아래는 필자가 사용한 value 파일을 참고하여 본인의 환경에 맞는 설정을 하시기 바랍니다.

- argocd-values.yaml
    
    ```bash
    controller:
      replicas: 1
    
    redis:
      enabled: true
    
    redis-ha:
      # -- Enables the Redis HA subchart and disables the custom Redis single node deployment
      enabled: true
    
    server:
      name: server
      replicas: 2
    
      autoscaling:
        # -- Enable Horizontal Pod Autoscaler ([HPA]) for the Argo CD server
        enabled: true
        # -- Minimum number of replicas for the Argo CD server [HPA]
        minReplicas: 1
        # -- Maximum number of replicas for the Argo CD server [HPA]
        maxReplicas: 5
        # -- Average CPU utilization percentage for the Argo CD server [HPA]
        targetCPUUtilizationPercentage: 50
        # -- Average memory utilization percentage for the Argo CD server [HPA]
        targetMemoryUtilizationPercentage: 50
    
        # -- Disable deprecated flag `--staticassets`
        enabled: true
    
      extraArgs:
        - --insecure
    
      service:
        type: ClusterIP
    
      ingress:
        # -- Enable an ingress resource for the Argo CD server
        enabled: true
    
        # -- Additional ingress annotations
        annotations:
        - --nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
        - --cert-manager.io/cluster-issuer: letsencrypt-prod
    
        # -- Additional ingress labels
        labels: {}
    
        # -- Defines which ingress controller will implement the resource
        ingressClassName: "nginx"
    
        # -- List of ingress hosts
        ## Argo Ingress.
        ## Hostnames must be provided if Ingress is enabled.
        ## Secrets must be manually created in the namespace
        hosts:
          - argocd.awx.kr
    
        # -- List of ingress paths
        paths:
          - /
        # -- Ingress path type. One of `Exact`, `Prefix` or `ImplementationSpecific`
        pathType: Prefix
        tls:
          - secretName: argocd-awx-kr-cert
            hosts:
              - argocd.awx.kr
    
        # -- Uses `server.service.servicePortHttps` instead `server.service.servicePortHttp`
        https: true
    
      config:
        # Argo CD's externally facing base URL (optional). Required when configuring SSO
        url: https://argocd.awx.kr
        # Argo CD instance label key
        application.instanceLabelKey: argocd.argoproj.io/instance
    
      # -- Resource limits and requests for the Argo CD server
      resources:
        limits:
          cpu: 1024m
          memory: 1Gi
        requests:
          cpu: 250m
          memory: 64Mi
    
    repoServer:
      replicas: 2
    
      autoscaling:
        # -- Enable Horizontal Pod Autoscaler ([HPA]) for the repo server
        enabled: true
        # -- Minimum number of replicas for the repo server [HPA]
        minReplicas: 1
        # -- Maximum number of replicas for the repo server [HPA]
        maxReplicas: 5
        # -- Average CPU utilization percentage for the repo server [HPA]
        targetCPUUtilizationPercentage: 50
        # -- Average memory utilization percentage for the repo server [HPA]
        targetMemoryUtilizationPercentage: 50
    
      # -- Resource limits and requests for the Argo CD server
      resources:
        limits:
          cpu: 500m
          memory: 1Gi
        requests:
          cpu: 250m
          memory: 64Mi
    ```
    

```bash
$ helm install argocd argo/argo-cd -f argocd-values.yaml -n argocd --create-namespace
W0316 15:33:50.204239  493456 warnings.go:70] autoscaling/v2beta1 HorizontalPodAutoscaler is deprecated in v1.22+, unavailable in v1.25+; use autoscaling/v2 HorizontalPodAutoscaler
W0316 15:33:50.472859  493456 warnings.go:70] autoscaling/v2beta1 HorizontalPodAutoscaler is deprecated in v1.22+, unavailable in v1.25+; use autoscaling/v2 HorizontalPodAutoscaler
NAME: argocd
LAST DEPLOYED: Wed Mar 16 15:33:48 2022
NAMESPACE: argocd
STATUS: deployed
REVISION: 1
NOTES:
In order to access the server UI you have the following options:

1. kubectl port-forward service/argocd-server -n argocd 8080:443

    and then open the browser on http://localhost:8080 and accept the certificate

2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/ingress.md#option-1-ssl-passthrough
      - Add the `--insecure` flag to `server.extraArgs` in the values file and terminate SSL at your ingress: https://github.com/argoproj/argo-cd/blob/master/docs/operator-manual/ingress.md#option-2-multiple-ingress-objects-and-hosts

After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

(You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://github.com/argoproj/argo-cd/blob/master/docs/getting_started.md#4-login-using-the-cli)
```

HA 구성으로 설치한 Argo CD의 리소스를 확인 해보겠습니다.

```bash
$ kubectl get all,ing -n argocd
NAME                                                    READY   STATUS    RESTARTS         AGE
pod/argocd-application-controller-0                     1/1     Running   0                2d5h
pod/argocd-applicationset-controller-5c78d65f4c-fdnnp   1/1     Running   1 (2s ago)       2m4s
pod/argocd-dex-server-6b984b79dd-f5vd7                  1/1     Running   0                2d5h
pod/argocd-notifications-controller-95fbff655-q8qq7     1/1     Running   0                2d5h
pod/argocd-redis-ha-haproxy-86b9896cf6-6gkjk            1/1     Running   0                2d5h
pod/argocd-redis-ha-haproxy-86b9896cf6-gq7gr            1/1     Running   1 (29h ago)      2d5h
pod/argocd-redis-ha-haproxy-86b9896cf6-qxdgp            1/1     Running   0                2d5h
pod/argocd-redis-ha-server-0                            3/3     Running   19 (2d10h ago)   4d10h
pod/argocd-redis-ha-server-1                            3/3     Running   13 (2d10h ago)   3d13h
pod/argocd-redis-ha-server-2                            3/3     Running   22 (29h ago)     4d9h
pod/argocd-repo-server-d6bf5f676-vgmcw                  1/1     Running   0                7h12m
pod/argocd-server-7bc7bb645-sfdsv                       1/1     Running   0                24h

NAME                                       TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                       AGE
service/argocd-application-controller      ClusterIP   10.105.3.88      <none>        8082/TCP                      4d10h
service/argocd-applicationset-controller   ClusterIP   10.97.231.134    <none>        7000/TCP                      2d5h
service/argocd-dex-server                  ClusterIP   10.108.243.231   <none>        5556/TCP,5557/TCP             4d10h
service/argocd-redis-ha                    ClusterIP   None             <none>        6379/TCP,26379/TCP,9121/TCP   4d10h
service/argocd-redis-ha-announce-0         ClusterIP   10.101.72.112    <none>        6379/TCP,26379/TCP,9121/TCP   4d10h
service/argocd-redis-ha-announce-1         ClusterIP   10.97.160.121    <none>        6379/TCP,26379/TCP,9121/TCP   4d10h
service/argocd-redis-ha-announce-2         ClusterIP   10.96.60.14      <none>        6379/TCP,26379/TCP,9121/TCP   4d10h
service/argocd-redis-ha-haproxy            ClusterIP   10.103.7.61      <none>        6379/TCP,9101/TCP             4d10h
service/argocd-repo-server                 ClusterIP   10.100.200.123   <none>        8081/TCP                      4d10h
service/argocd-server                      ClusterIP   10.102.121.152   <none>        80/TCP,443/TCP                4d10h

NAME                                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/argocd-applicationset-controller   1/1     1            1           2d5h
deployment.apps/argocd-dex-server                  1/1     1            1           4d10h
deployment.apps/argocd-notifications-controller    1/1     1            1           2d5h
deployment.apps/argocd-redis-ha-haproxy            3/3     3            3           4d10h
deployment.apps/argocd-repo-server                 1/1     1            1           4d10h
deployment.apps/argocd-server                      1/1     1            1           4d10h

NAME                                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/argocd-applicationset-controller-5c78d65f4c   1         1         1       2m4s
replicaset.apps/argocd-dex-server-6b984b79dd                  1         1         1       2d5h
replicaset.apps/argocd-notifications-controller-95fbff655     1         1         1       2d5h
replicaset.apps/argocd-redis-ha-haproxy-86b9896cf6            3         3         3       2d5h
replicaset.apps/argocd-repo-server-d6bf5f676                  1         1         1       25h
replicaset.apps/argocd-server-7bc7bb645                       1         1         1       24h

NAME                                             READY   AGE
statefulset.apps/argocd-application-controller   1/1     2d5h
statefulset.apps/argocd-redis-ha-server          3/3     4d10h

NAME                                                         REFERENCE                       TARGETS           MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/argocd-repo-server-hpa   Deployment/argocd-repo-server   30%/75%, 0%/50%   1         5         1          3d11h
horizontalpodautoscaler.autoscaling/argocd-server-hpa        Deployment/argocd-server        52%/75%, 0%/50%   1         5         1          4d10h

NAME                                      CLASS   HOSTS           ADDRESS         PORTS     AGE
ingress.networking.k8s.io/argocd-server   nginx   argocd.awx.kr   192.168.1.181   80, 443   4d10h
```

### Step 1.5. Access The Argo CD API Server

Argo CD 서버는 기본적으로 쿠버네티스 내부에서만 접속이 가능한 상태 입니다. 만약, API 서버에 외부에서 접속이 필요하다면 Server 오브젝트의 *spec.type*을 *NodePort* 또는 *LoadBalancer*로 변경하여 expose 시킵니다.

```bash
$ kubectl get service -n argocd | grep argocd-server
argocd-server                      ClusterIP   10.43.19.147   <none>        80/TCP,443/TCP      166m

$ kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
service/argocd-server patched

$ kubectl get service -n argocd | grep argocd-server
argocd-server                      NodePort    10.43.19.147   <none>        80:31215/TCP,443:31320/TCP   167m

$ curl -k -s https://192.168.1.193:31320 | grep -i 'argo cd'
    <title>Argo CD</title>
        Alternatively, Argo CD can be used with the <a href="https://argoproj.github.io/argo-cd/cli_installation/">Argo CD CLI</a>.
```

또는, Ingress를 사용하는 방법도 있으며 Ingress에 대한 설정은 Step 3)을 참조하세요.

&nbsp;

## Step 2. Argo CD CLI

Step 1) 을 사용하여 설치를 완료 하셨다면 이제는 Argo CD에 CLI를 사용하여 로그인을 하고 admin account의 비밀번호 변경과 추가 account를 생성해보도록 하겠습니다.

### Step 2.1. Download Argo CD CLI

Argo CD CLI를 다운로드 합니다.

Linux와 WSL을 기준으로 설명하오니 Windows, macOS를 사용하는 구독자는 아래의 링크에서 사용중인 운영체제의 플랫폼에 맞게 CLI를 설치하시기 바랍니다.

🌐 [https://argo-cd.readthedocs.io/en/stable/cli_installation/](https://argo-cd.readthedocs.io/en/stable/cli_installation/)

```bash
$ sudo curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
$ sudo chmod +x /usr/local/bin/argocd
```

### Step 2.2. Login Using The CLI

admin 계정의 초기 비밀번호는 Argo CD 네임스페이스의 secret 오브젝트 argocd-initial-admin-secret 에  텍스트로 자동생성 됩니다.

```bash
$ kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
HOMVSL-EisjszG4h
```

admin 계정의 초기 암호는 “HOMVSL-EisjszG4h” 입니다.

이제 알아낸 초기 암호를 사용하여 Argo CD API Server에 CLI를 사용하여 로그인 해보겠습니다.

```bash
# *argocd login <ARGOCD_SERVER>*

$ argocd login argocd.awx.kr --grpc-web
Username: admin
Password:
'admin:login' logged in successfully
Context 'argocd.awx.kr' updated
```

초기 암호를 사용하여 로그인에 성공했습니다. 

### Step 2.3. Change The Admin Password

admin 계정의 비밀번호는 보안을 위해 변경하는게 좋으니 변경 합니다.

```bash
$ argocd account update-password
*** Enter password of currently logged in user (admin):
*** Enter new password for user admin:
*** Confirm new password for user admin:
Password updated
Context 'argocd.awx.kr' updated
```

### Step 2.4. Add a Local User

admin 계정을 사용 하는 것은 보안에 좋지 않으며 각 팀별로 Argo CD를 사용하여 애플리케이션 배포를 위해 권한을 부여해야 하는 상황이 라면 Argo CD에 신규 사용자 계정을 추가하고 RBAC로 권한을 조정 할 수 있습니다.

Argo CD를 개발팀에서 사용 할 수 있는 "linux" 계정을 하나 추가 해보겠습니다.

새 사용자는 *argo-cd* ConfigMap에서 정의 합니다.

```bash
$ kubectl edit cm/argocd-cm -n argocd

apiVersion: v1
data:
  accounts.linux: apiKey,login
  accounts.linux.enabled: "true"
  application.instanceLabelKey: argocd.argoproj.io/instance
  url: https://argocd.awx.kr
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
    app.kubernetes.io/name: argocd-cm
    app.kubernetes.io/part-of: argocd
    helm.sh/chart: argo-cd-4.1.0
  name: argocd-cm
  namespace: argocd
```

*data*에 ***accounts.{new account name}: apiKey, login***을 정의하여 새 사용자를 추가하며 각 사용자는 두 가지 기능을 갖고 있다.

- apiKey - API 접근을 위한 인증 토큰 생성 허용
- login - UI를 사용하여 로그인 가능

만약 사용자를 비활성화 하고 싶으면 *data*의 ***accounts.{account name}.enabled: “false”***하면 됩니다. (기본 값은 true)

이외에 User RBAC 설정은 아래의 링크를 확인 하시기 바랍니다.

🌐 [https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)

### Step 2.5. Manage users

Argo CD CLI는 사용자 목록, 사용자 정보, 암호 변경 등의 기능을 제공 하고 있습니다.

- 사용자 목록 보기
    
    ```bash
    $ argocd account list
    NAME   ENABLED  CAPABILITIES
    admin  true     login
    linux  true     apiKey, login
    
    $ argocd account list -o yaml
    - capabilities:
      - login
      enabled: true
      name: admin
    - capabilities:
      - apiKey
      - login
      enabled: true
      name: linux
      tokens:
      - id: bc0373ed-406e-4663-8fd4-7957e3f9149d
        issuedAt: 1647533297
    ```
    
- 자세한 사용자 정보 보기
    
    ```bash
    $ argocd account get --account linux
    Name:               linux
    Enabled:            true
    Capabilities:       apiKey, login
    
    Tokens:
    ID                                    ISSUED AT                  EXPIRING AT
    bc0373ed-406e-4663-8fd4-7957e3f9149d  2022-03-18T01:08:17+09:00  never
    
    ```
    
- 사용자 암호 변경
    
    ```bash
    $ argocd account update-password \
      --account <user name> \
      --current-password <current-user-password> \
      --new-password <new-user-password>
    ```
    
&nbsp;

## Step 3. Connect to Web UI

Step 1.5) 에서 NodePort로 expose 시킨 {NODE IP} 192.168.1.193와 {NODE Port} 31320 - https://192.168.1.193:31320 주소를 웹브라우저를 사용하여 Web UI에 로그인 해봅니다.

![https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_01.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_01.png)

![https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_02.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_02.png)

Wow!! Argo CD Server 접속에 성공 했습니다.

&nbsp;

## Step 4. Ingress Configuration

필자는 ingress-nginx를 사용하고 있으며 아래의 내용을 참조하여 Ingress 오브젝트를 사용하여 Argo CD API Server 외부 접속이 가능하게 설정을 해보시기 바랍니다

### Step 4.1. using Ingress Nginx

```bash
$ cat <<EOF > kubectl -f
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/backend-protocol: HTTP
  labels:
    app.kubernetes.io/component: server
    app.kubernetes.io/instance: argocd
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/part-of: argocd
  name: argocd-server
  namespace: argocd
spec:
  ingressClassName: nginx
  rules:
  - host: argocd.awx.kr
    http:
      paths:
      - backend:
          service:
            name: argocd-server
            port:
              number: 80
        path: /
        pathType: Prefix
  tls:
  - hosts:
    - argocd.awx.kr
    secretName: argocd-awx-kr-cert
EOF

$ kubectl get svc/argocd-server ing/argocd-server -n argocd
NAME                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/argocd-server   ClusterIP   10.102.121.152   <none>        80/TCP,443/TCP   4d11h

NAME                                      CLASS   HOSTS           ADDRESS         PORTS     AGE
ingress.networking.k8s.io/argocd-server   nginx   argocd.awx.kr   192.168.1.181   80, 443   4d11h
```

*annotations*에 *cert-manager.io/cluster-issuer: letsencrypt-prod*와 *spec.tls*는 cert-manager를 사용하여 Let’s Encrypt를 통해 무료 SSL 인증서를 발급받기 위한 부분으로 cert-manager를 사용하지 않는 다면 제거후 사용하시기 바랍니다.

&nbsp;

## Step 5.  Reset The Admin Password

만약, 관리자 암호를 분실하게 되었을 경우 다음과 같이 관리자 암호를 초기화 할 수 있습니다.

```bash
$ export ARGOCD_ADMIN_INIT_PW=$(echo "argocdadminpassword" | base64)
$ echo $ARGOCD_ADMIN_INIT_PW
YXJnb2NkYWRtaW5wYXNzd29yZAo=

$ kubectl get secret argocd-initial-admin-secret -n argocd -o json \
| jq -r '.data.password='\"$ARGOCD_ADMIN_INIT_PW\"'' \
| kubectl replace -f -
secret/argocd-initial-admin-secret replaced

$ kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
argocdadminpassword

$ export ARGOCD_ADMIN_PW=$(htpasswd -nbBC 12 admin argocdadminpassword | sed -e 's/^admin\://g')

$ echo $ARGOCD_ADMIN_PW
$2y$12$2V8rwKFh4ZwclLzyStDK4.tcegvpcskzQrPHwmj7sbyZIzh.MggWS

$ kubectl -n argocd patch secret argocd-secret -o json \
  -p '{"stringData": {
    "admin.password": "'$(echo $ARGOCD_ADMIN_PW)'",
    "admin.passwordMtime": "'$(date +%FT%T%Z)'"
  }}'
```

&nbsp;

## Official Website

- Website
    - [https://argoproj.github.io](https://argoproj.github.io/)
    - [https://argoproj.github.io/cd](https://argoproj.github.io/cd)
    - [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
        - High Availability (HA)
            - [https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
        - User Management with RBAC
            - [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
            - [https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- GitHub
    - [https://github.com/argoproj/argo-cd/](https://github.com/argoproj/argo-cd/)
    - Operator : [https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual](https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual)
- Artifact Hub
    - [https://artifacthub.io/packages/helm/argo/argo-cd](https://artifacthub.io/packages/helm/argo/argo-cd)

&nbsp;

## Reference

- [https://velog.io/@borab/Argocd-helm-으로-설치하기](https://velog.io/@borab/Argocd-helm-%EC%9C%BC%EB%A1%9C-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)
- [https://devocean.sk.com/blog/techBoardDetail.do?ID=163103](https://devocean.sk.com/blog/techBoardDetail.do?ID=163103)
- [https://medium.com/finda-tech/eks-cluster에-argo-cd-배포-및-세팅하는-법-eec3bef7b69b](https://medium.com/finda-tech/eks-cluster%EC%97%90-argo-cd-%EB%B0%B0%ED%8F%AC-%EB%B0%8F-%EC%84%B8%ED%8C%85%ED%95%98%EB%8A%94-%EB%B2%95-eec3bef7b69b)
- [https://aws.amazon.com/ko/blogs/korea/new-application-load-balancer-support-for-end-to-end-http-2-and-grpc/](https://aws.amazon.com/ko/blogs/korea/new-application-load-balancer-support-for-end-to-end-http-2-and-grpc/)
- [https://www.cncf.io/blog/2020/10/09/automating-kubernetes-multi-cluster-config-with-argo-cd/](https://www.cncf.io/blog/2020/10/09/automating-kubernetes-multi-cluster-config-with-argo-cd/)
- [https://medium.com/geekculture/create-a-new-user-in-argocd-using-the-cli-and-configmap-8cbb27cf5904](https://medium.com/geekculture/create-a-new-user-in-argocd-using-the-cli-and-configmap-8cbb27cf5904)

&nbsp;

##

**END**