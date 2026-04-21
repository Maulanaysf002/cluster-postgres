# siapkan file deployment.yaml

```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: hasura-chm-maulana
    hasuraService: custom
  name: hasura-chm-maulana
  namespace: maulanaysf
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hasura-chm-maulana
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: hasura-chm-maulana
    spec:
      containers:
        - name: hasura-chm-maulana
          image: hasura/graphql-engine:v2.46.0
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: HASURA_GRAPHQL_DATABASE_URL
              value: >-
                postgres://hasura_core:hasura123@10.100.14.239:5432/hasura
            - name: HASURA_GRAPHQL_METADATA_DATABASE_URL
              value: >-
                postgres://hasura_core:hasura123@10.100.14.239:5432/hasura_chm_k8s
            - name: HASURA_GRAPHQL_ENABLE_CONSOLE
              value: 'true'
            - name: HASURA_GRAPHQL_DEV_MODE
              value: 'true'
          resources:
            limits:
              cpu: '1'
              memory: 1Gi
            requests:
              cpu: 500m
              memory: 512Mi
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 10
            periodSeconds: 15
            successThreshold: 1
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
              scheme: HTTP
            initialDelaySeconds: 60
            timeoutSeconds: 10
            periodSeconds: 15
            successThreshold: 1
            failureThreshold: 3
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          imagePullPolicy: IfNotPresent
      restartPolicy: Always
      terminationGracePeriodSeconds: 60
      dnsPolicy: ClusterFirst
      securityContext: {}
      schedulerName: default-scheduler
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
  revisionHistoryLimit: 10
  progressDeadlineSeconds: 600
```

# siapkan file svc.yaml

```
kind: Service
apiVersion: v1
metadata:
  name: hasura-chm-maulana
  namespace: maulanaysf
  labels:
    app: hasura-chm-maulana
spec:
  ports:
    - name: http
      protocol: TCP
      port: 8080
      targetPort: http
  selector:
    app: hasura-chm-maulana
  type: ClusterIP
```

# step deployment

## 1. tambahkan host ke C:\Windows\System32\drivers\etc\hosts

```
10.100.14.3	oidc.alldataint.com
10.100.14.3 kubernetes.alldataint.com
10.100.14.3 hasura-chm-maulana.alldataint.com
```

## 2. connect ke pritunl vpn adi

![deployment-connect-pritunl-adi](/img/deployment/deployment-connect-pritunl-adi.png)

## 3. akses dashboard kubernetes adi kubernetes.alldataint.com

login menggunakan email kantor maulana.yusuf@alldataint.com

buat namespace maulanaysf

![deployment-akses-dashboard-kube-adi](/img/deployment/deployment-akses-dashboard-kube-adi.png)

## 4. masuk ke workload > deployment > create new deployment (namespace: maulanaysf)

upload file deployment.yaml atau copas isinya

![deployment-create-new-hasura-deployment](/img/deployment/deployment-create-new-hasura-deployment.png)

## 5. masuk ke network > create new servce (namespace: maulanaysf)

upload file svc.yaml atau copas isinya

![deployment-create-new-service-hasura](/img/deployment/deployment-create-new-service-hasura.png)

## 6. tunggu sampai pod ready

![deployment-log-pod-hasura-ready](/img/deployment/deployment-log-pod-hasura-ready.png)

## 7. create ingress 

gunakan template

```
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
  name: hasura-chm-maulana
  namespace: maulanaysf
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - hasura-chm-maulana.alldataint.com
      secretName: wildcard-tls
  rules:
    - host: hasura-chm-maulana.alldataint.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hasura-chm-maulana
                port:
                  number: 8080
```

![deployment-setup-ingress-hasura-chm-maulana](/img/deployment/deployment-setup-ingress-hasura-chm-maulana.png)

# source
- https://hasura.io/docs/2.0/deployment/deployment-guides/kubernetes/