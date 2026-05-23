# ArgoCd installation
kubectl create ns argocd

# install argocd using helm
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd 

# check the pods and services are running
kubectl get pods -n argocd
kubectl get svc -n argocd

# LoadBalancer / Ingress (production)
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

# Internal LoadBalancer

kubectl patch svc argocd-server -n argocd -p \
'{"metadata": {"annotations": {"service.beta.kubernetes.io/aws-load-balancer-internal": "true"}}, "spec": {"type": "LoadBalancer"}}'

service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
service.beta.kubernetes.io/aws-load-balancer-internal: "true"


# Get initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d

Username: admin



## create a secret for authenticating the gitlab
apiVersion: v1
kind: Secret
metadata:
  name: yournamespace
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://gitlab.yourgit.in/helm-charts/yournamespace.git
  # Use a personal access token in place of a password.
  password: password
  username: username


## create project yournamespace
cat <<'EOF'> yournamespace-project.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: yournamespace
  namespace: argocd
  # Finalizer that ensures that project is not deleted until it is not referenced by any application
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  # Project description
  description: yournamespace Project

  # Allow manifests to deploy from any Git repos
  sourceRepos:
  - 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'

  # Only permit applications to deploy to the guestbook namespace in the same cluster
  # Destination clusters can be identified by 'server', 'name', or both.
  destinations:
  - namespace: crypto
    server: 'https://kubernetes.default.svc'
    name: yournamespace
EOF



## create the application 

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: yournamespace-events-capture
  namespace: argocd
  labels:
    argocd.argoproj.io/instance: yournamespace
spec:
  syncPolicy:
    automated:
      selfHeal: true
      allowEmpty: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
      - PruneLast=true
  project: yournamespace
  source:
    repoURL: 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'
    path: events-capture
    targetRevision: master
    helm:
      valueFiles:
        - values.yaml
        - ../common/common-values.yaml
        - ../common/image.yaml
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: crypto

### if you just want to expose to external load balancer just patch service file i did on above



### I deleted the svc and created svc as I required below because I want to expose using nginx reverse proxy by creating the internal LoadBalancer

apiVersion: v1
kind: Service
metadata:
  name: argocd-server
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
    service.beta.kubernetes.io/aws-load-balancer-security-groups: "sg-0112ec055"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
    - name: https
      port: 443
      targetPort: 8080
      protocol: TCP
# ArgoCd installation
kubectl create ns argocd

# install argocd using helm
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd 

# check the pods and services are running
kubectl get pods -n argocd
kubectl get svc -n argocd

# LoadBalancer / Ingress (production)
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

# Internal LoadBalancer

kubectl patch svc argocd-server -n argocd -p \
'{"metadata": {"annotations": {"service.beta.kubernetes.io/aws-load-balancer-internal": "true"}}, "spec": {"type": "LoadBalancer"}}'

service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
service.beta.kubernetes.io/aws-load-balancer-internal: "true"


# Get initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d

Username: admin



## create a secret for authenticating the gitlab
apiVersion: v1
kind: Secret
metadata:
  name: yournamespace
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://gitlab.yourgit.in/helm-charts/yournamespace.git
  # Use a personal access token in place of a password.
  password: password
  username: username


## create project yournamespace
cat <<'EOF'> yournamespace-project.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: yournamespace
  namespace: argocd
  # Finalizer that ensures that project is not deleted until it is not referenced by any application
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  # Project description
  description: yournamespace Project

  # Allow manifests to deploy from any Git repos
  sourceRepos:
  - 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'

  # Only permit applications to deploy to the guestbook namespace in the same cluster
  # Destination clusters can be identified by 'server', 'name', or both.
  destinations:
  - namespace: crypto
    server: 'https://kubernetes.default.svc'
    name: yournamespace
EOF



## create the application 

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: yournamespace-events-capture
  namespace: argocd
  labels:
    argocd.argoproj.io/instance: yournamespace
spec:
  syncPolicy:
    automated:
      selfHeal: true
      allowEmpty: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
      - PruneLast=true
  project: yournamespace
  source:
    repoURL: 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'
    path: events-capture
    targetRevision: master
    helm:
      valueFiles:
        - values.yaml
        - ../common/common-values.yaml
        - ../common/image.yaml
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: crypto

### if you just want to expose to external load balancer just patch service file i did on above



### I deleted the svc and created svc as I required below because I want to expose using nginx reverse proxy by creating the internal LoadBalancer

apiVersion: v1
kind: Service
metadata:
  name: argocd-server
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
    service.beta.kubernetes.io/aws-load-balancer-security-groups: "sg-0112ec055"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
    - name: https
      port: 443
      targetPort: 8080
      protocol: TCP
# ArgoCd installation
kubectl create ns argocd

# install argocd using helm
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd 

# check the pods and services are running
kubectl get pods -n argocd
kubectl get svc -n argocd

# LoadBalancer / Ingress (production)
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

# Internal LoadBalancer

kubectl patch svc argocd-server -n argocd -p \
'{"metadata": {"annotations": {"service.beta.kubernetes.io/aws-load-balancer-internal": "true"}}, "spec": {"type": "LoadBalancer"}}'

service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
service.beta.kubernetes.io/aws-load-balancer-internal: "true"


# Get initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d

Username: admin



## create a secret for authenticating the gitlab
apiVersion: v1
kind: Secret
metadata:
  name: yournamespace
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://gitlab.yourgit.in/helm-charts/yournamespace.git
  # Use a personal access token in place of a password.
  password: password
  username: username


## create project yournamespace
cat <<'EOF'> yournamespace-project.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: yournamespace
  namespace: argocd
  # Finalizer that ensures that project is not deleted until it is not referenced by any application
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  # Project description
  description: yournamespace Project

  # Allow manifests to deploy from any Git repos
  sourceRepos:
  - 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'

  # Only permit applications to deploy to the guestbook namespace in the same cluster
  # Destination clusters can be identified by 'server', 'name', or both.
  destinations:
  - namespace: crypto
    server: 'https://kubernetes.default.svc'
    name: yournamespace
EOF



## create the application 

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: yournamespace-events-capture
  namespace: argocd
  labels:
    argocd.argoproj.io/instance: yournamespace
spec:
  syncPolicy:
    automated:
      selfHeal: true
      allowEmpty: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
      - PruneLast=true
  project: yournamespace
  source:
    repoURL: 'https://gitlab.yourgit.in/helm-charts/yournamespace.git'
    path: events-capture
    targetRevision: master
    helm:
      valueFiles:
        - values.yaml
        - ../common/common-values.yaml
        - ../common/image.yaml
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: crypto

### if you just want to expose to external load balancer just patch service file i did on above



### I deleted the svc and created svc as I required below because I want to expose using nginx reverse proxy by creating the internal LoadBalancer

apiVersion: v1
kind: Service
metadata:
  name: argocd-server
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
    service.beta.kubernetes.io/aws-load-balancer-security-groups: "sg-0112ec055"
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: argocd-server
    app.kubernetes.io/instance: argocd
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
    - name: https
      port: 443
      targetPort: 8080
      protocol: TCP
