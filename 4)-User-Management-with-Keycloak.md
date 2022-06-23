---

2022.03. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

## Overview

이 문서는 Argo CD의 사용자 관리를 내장된 기능 Keycloak으로 인증에 사용하도록 ArgoCD를 구성하는 방법에 대하여 알아 보겠습니다.

&nbsp;

## Requirements

- Keycloak

Keycloak 설치 방법에 대해서는 다루지 않으니 아래 링크의 내용을 참조 하세요.

🌐 [https://awx.notion.site/Keycloak-4ce45cfb62404f329865860dbc8a6613](https://www.notion.so/Keycloak-4ce45cfb62404f329865860dbc8a6613)

&nbsp;

## Step 1.  Creating a new client in Keycloak

### Setp 1.1. Setting up a Client ID

Keycloak에서 ArgoCD에 사용 할 Client ID를 생성 합니다.

![keycloak_and_argocd_001.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_001.png)

좌측의 Clients를 클릭하고 우측 상단에 있는 Create 버튼을 클릭 합니다.

![keycloak_and_argocd_002.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_002.png)

Client ID에 argocd, Clitn Protocol을 openid-connect로 선택합니다.

Root URL에는 Argo CD API Server의 hostname을 입력하고 Save 버튼을 클릭합니다.

### Step 1.2. Change Callback URI and Base URI

![keycloak_and_argocd_003.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_003.png)

Access Type을 confidential로 설정 합니다.

Valid Redirect URIs에는 Argo CD API Server의 hostname의 callback url을 *https://{hostname}/auth/callback (또는 보안 수준이 낮은 https://{hostname}/* 로도 가능)*와 같이 설정 합니다.

Base URL은 /applications 으로 설정 합니다.

### Step 1.3. Checking Keycloak Credentials Secret

![keycloak_and_argocd_004.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_004.png)

Credentials tab으로 이동하여 Secret를 메모지 또는 메모장에 작성합니다. Secret는 뒤에 다룰 *argocd-secret*에 필요한 값 입니다.

### Step 1.4. Creating a Client Scope

Client Scope를 생성 합니다.

Client Scope는 Keycloak과 클라이언트(Argo CD) 간에 정보를 전달 하는데 사용 되며, ArgoCD ConfitMap 내에서 RBAC(역할 기반 접근 제어)를 연결하기 위한 그룹 식별에 사용 됩니다.

![keycloak_and_argocd_005.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_005.png)

![keycloak_and_argocd_006.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_006.png)

그룹 이름에 groups를 입력하고 save 버튼을 클릭 합니다.

### Step 1.5. ****Associate the Client Scope “Groups” to ArgoCD Client ID****

새로 생성한 Client Scope를 사용하려면 Client ID에 새로 생성한 Client Scope을 추가해야 합니다.

![keycloak_and_argocd_007.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_007.png)

Client로 이동하고 Step 1.1)에서 생성한 Client를 찾아 클릭 합니다.

![keycloak_and_argocd_008.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_008.png)

사용 가능한 그룹에서 생성한 그룹을 선택하고 Add selected 하여 Assign 합니다.

### Step 1.6. ****Associate the Client Scope to a Mapper****

이제 Client Scope를 사용하기 위해 그룹을 매핑합니다.

![keycloak_and_argocd_009.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_009.png)

Mappers를 클릭한 다음 Create 버튼을 클릭합니다.

Name과 Token Claim Name은 생성한 그룹 이름 “groups”를 추가하고 Mapper Type을 “Group Membership”으로 변경 합니다.

Token Claim Name는 Argo CD와 Keycloak 간에 통신하는데 사용되는 Key 이름 입니다.

그리고 Full group path를 해제 합니다.

### Step 1.7. Creating Users and Groups

Argo CD 인증에 사용 할 Keycloak 사용자와 그룹을 생성 합니다.

![keycloak_and_argocd_010.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_010.png)

그룹 이름에 “ArgoCDAdmins”로 입력합니다.

![keycloak_and_argocd_011.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_011.png)

Username에 Keycloak 인증에 사용 할 사용자 이름을 입력 합니다.

Email, First Name, Last Name은 옵션으로 필요하지 않으면 생략도 가능합니다.

Groups에서 위에서 생성한 “ArgoCDAdmins”를 찾아 선택후 Save 버튼을 클릭하여 사용자를 생성 합니다.

지금까지 Keycloak의 설정을 완료 하였고 다음 step에서 Argo CD OIDC를 설정하겠습니다.

![keycloak_and_argocd_015.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_015.png)

ArgoCD가 Keycloak 인증을 통해 로그인을 할 때 사용하는 사용자 계정의 암호를 설정 합니다.

## Step 2. Configuring ArgoCD OIDC

### Step 2.1. Setting up ConfigMap for Communication

Keycloak 인증을 활성화 하기 위해 ArgoCD ConfigMap을 구성 합니다.

```bash
$ kubectl edit configmap argocd-cm -n argocd

apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  oidc.config: |
    name: Keycloak
    issuer: https://keycloak.awx.kr/auth/realms/awx   # https://<keycloak url>/auth/realms/<realm name>
    clientID: argocd   # <client id from keycloak>
    clientSecret: $oidc.keycloak.clientSecret
    requestedScopes: ["openid", "profile", "email", "groups"]
  url: https://argocd.awx.kr  # https://<argocd Web url>
```

### Step 2.2. Encode the Keycloak Credentials and Add the Secret to ArgoCD Secret

Step 1.3)에서 메모 해두었던 Keycloak Credentials Secret을 인코딩 하고 ArgoCD Secret에 추가 합니다.

```bash
$ echo -n "LEHRFKYdKBzGF47jkO1TCb9YMrtUBHxx" | base64
TEVIUkZLWWRLQnpHRjQ3amtPMVRDYjlZTXJ0VUJIeHg=
```

```bash
$ kubectl edit secret/argocd-secret -n argocd
apiVersion: v1
kind: Secret
type: Opaque
metadata:
  name: argocd-secret
  namespace: argocd
data:
  admin.password: JDJhJDEwJDlzS0xadndTMGZsZS9mTWlwOGlzY2V6cm9vb0R0SDFIbHJKSy9xZVpFLmM5algzUUtWS0FM
  admin.passwordMtime: MjAyMi0wMy0yMFQxNzoxMzo0MFM=
  oidc.keycloak.clientSecret: TEVIUkZLWWRLQnpHRjQ3amtPMVRDYjlZTXJ0VUJIeHgK
  server.secretkey: d1RCa3pYZGgzWUNYbWd2b3ZsTnZvNm5GZk9adE9GUXZBNjBiN3QrVU9yMD0=
```

base64로 인코딩 된 Keycloak Credentials Secret을 *data.oidc.keycloak.clientSecert*에 추가 합니다.

### Step 2.3. Setting up RBAC for Users

argocd-cm ConfigMap을 사용하여 Keycloak 그룹을 제공하는 인증이 활성화 되었으니 이 그룹에 정책을 적용 합니다.

```bash
$ kubectl edit configmap argocd-rbac-cm -n argocd

apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    g, ArgoCDAdmins, role:admin
    p, role:org-admin, applications, *, */*, allow
    p, role:org-admin, clusters, get, *, allow
    p, role:org-admin, repositories, get, *, allow
    p, role:org-admin, repositories, create, *, allow
    p, role:org-admin, repositories, update, *, allow
    p, role:org-admin, repositories, delete, *, allow
  policy.default: role:''
```

ArgoCDAdmins의 그룹의 모든 사용자에게 role:admin 역할을 부여 했습니다.

## Step 3. Login using Keycloak OIDC authentication

이제 Keycloak IDC 인증을 사용하여 로그인을 해보겠습니다.

### Step 3.1. Comparing without Keycloak and with Keycloak

- **without Keycloak**
    
    ![keycloak_and_argocd_012.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_012.png)
    
- with Keycloak
    
    ![keycloak_and_argocd_013.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_013.png)
    

Keycloak을 적용한 로그인 화면과 적용하지 않은 로그인 화면의 차이가 보이시나요?

적용한 로그인 화면의 경우 LOG IN VIA KEYCLOAK 버튼이 활성화 됩니다.

### Step 3.2. Login via Keycloak

![keycloak_and_argocd_014.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_014.png)

Step 1.7) 에서 생성한 Keycloak 사용자 ID 또는 email을 사용하여 로그인 합니다.

![login_argocd_server_02.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/login_argocd_server_02.png)
![keycloak_and_argocd_016.png](https://github.com/jangjaelee/tutorials-argocd/blob/main/img/keycloak_and_argocd_016.png)

Wow!! Keycloak 인증을 사용하여 로그인에 성공 했습니다.

여기까지 수고하셨습니다.

&nbsp;

## Official Website

- Website
    - [https://argoproj.github.io](https://argoproj.github.io/)
    - [https://argoproj.github.io/cd](https://argoproj.github.io/cd)
    - [https://argo-cd.readthedocs.io/](https://argo-cd.readthedocs.io/)
        - User Management
            - Overview : [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)
            - Keycloak : [https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/keycloak/](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/keycloak/)
            - RBACK : [https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
        - RBAC rules for managing GnuPG keys
            - [https://argo-cd.readthedocs.io/en/stable/user-guide/gpg-verification/#rbac-rules-for-managing-gnupg-keys](https://argo-cd.readthedocs.io/en/stable/user-guide/gpg-verification/#rbac-rules-for-managing-gnupg-keys)
- GitHub
    - [https://github.com/argoproj/argo-cd/](https://github.com/argoproj/argo-cd/)
    - Operator : [https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual](https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual)
- Artifact Hub
    - [https://artifacthub.io/packages/helm/argo/argo-cd](https://artifacthub.io/packages/helm/argo/argo-cd)

&nbsp;

## Reference

- [https://www.linkedin.com/pulse/building-local-setup-argocd-keycloak-integration-using-sirohi/](https://www.linkedin.com/pulse/building-local-setup-argocd-keycloak-integration-using-sirohi/)
- [https://medium.com/geekculture/integrate-keycloak-and-argocd-within-kubernetes-with-ease-6871c620d3b3](https://medium.com/geekculture/integrate-keycloak-and-argocd-within-kubernetes-with-ease-6871c620d3b3)
- [https://medium.com/@charled.breteche/kind-keycloak-and-argocd-with-sso-9f3536dd7f61](https://medium.com/@charled.breteche/kind-keycloak-and-argocd-with-sso-9f3536dd7f61)
- [https://www.youtube.com/watch?v=qTrCr7DCfHA](https://www.youtube.com/watch?v=qTrCr7DCfHA)
- [https://ichi.pro/ko/argo-cd-kubernetes-eseo-sijag-mich-silhaeng-50095509234788](https://ichi.pro/ko/argo-cd-kubernetes-eseo-sijag-mich-silhaeng-50095509234788)

&nbsp;

##

**END**