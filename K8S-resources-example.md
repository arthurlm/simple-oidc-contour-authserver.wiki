# K8S Example

This is an example of K8S resources to create in order to use this app:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: auth-server
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: auth-server
  name: auth-server
spec:
  ports:
    - name: auth
      port: 9443
      protocol: TCP
      targetPort: 50051
  selector:
    app.kubernetes.io/name: auth-server
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/name: auth-server
  name: auth-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: auth-server
  template:
    metadata:
      labels:
        app.kubernetes.io/name: auth-server
    spec:
      containers:
        - image: arthurlm/simple-oidc-contour-authserver:0.1.0
          imagePullPolicy: Always
          workingDir: /tls
          name: auth-server
          env:
            - name: AUTH_JWK_URL
              value: "https://login.microsoftonline.com/common/discovery/v2.0/keys"
            - name: RUST_LOG
              value: info
          ports:
            - containerPort: 50051
              name: auth
              protocol: TCP
          resources:
            limits:
              cpu: 100m
              # Keep an huge margin for memory limit:
              # real life app use around 2.5Mi of memory
              memory: 20Mi
          volumeMounts:
            - mountPath: /tls
              name: tls
              readOnly: true
      serviceAccountName: auth-server
      volumes:
        - name: tls
          secret:
            secretName: auth-server
```

**Please note**: secrets TLS certificate creation is not details here.

Finally create the `ExtensionService` that link everything together:

```yaml
apiVersion: projectcontour.io/v1alpha1
kind: ExtensionService
metadata:
  name: auth-server
spec:
  protocol: h2
  services:
    - name: auth-server
      port: 9443
```

If you want to add extra security check, add following env variable to deployment spec:

```yaml
- name: AUTH_VALIDATE_LEEWAY
  value: "10"
- name: AUTH_VALIDATE_ISS
  value: https://issuer.com/xxxxx-xxxxxx-xxxxxx-xxxxxxx/
- name: AUTH_VALIDATE_AUD
  value: xxxx-xxxxxxx-xxxxxxx-xxxxxx-xxxx
- name: AUTH_REQUIRED_ROLE
  value: admin
```