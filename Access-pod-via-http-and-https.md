## Steps for accessing Nginx via http and https. These steps are for Ubuntu 20.04
## Installing Nginx on a vm and accessing it via http and https
## Prerequisites.
1. Ubuntu vm
2. A user with sudo or root privileges
3. Access to Terminal window/ Command line

## Installing Nginx on ubuntu vm
1. Update Software Repositories:

```
sudo apt-get update
```

2. Install Nginx From Ubuntu Repositories:

```
sudo apt-get install nginx
```

3. Verify the Installation

```
nginx -v
```

4. checking the status of the Nginx service:

```
sudo systemctl status nginx
```

5. If Nginx is not running, use the following command to launch the Nginx service:

```
sudo systemctl start nginx
```

6. To set Nginx to load when the system starts, enter the following:

```
sudo systemctl enable nginx
```

7. To stop the Nginx service, enter the following:

```
sudo systemctl stop nginx
```

8. To prevent Nginx from loading when the system boots:

```
sudo systemctl disable nginx
```

9. To reload the Nginx service (used to apply configuration changes):

```
sudo systemctl reload nginx
```

10. For a hard restart of Nginx:

```
sudo systemctl restart nginx
```

11. Allow Nginx Traffic
Start by displaying the available Nginx profiles:

```
sudo ufw app list
```

12. To grant Nginx access through the default Ubuntu firewall

```
sudo ufw allow 'nginx http'
```

13. Refresh the firewall settings by entering:

```
sudo ufw reload
```

14. For encrypted (https) traffic, enter: 

```
sudo ufw allow 'nginx https'
```

15. To allow both,

```
sudo ufw allow 'nginx full'
```

### Access Nginx via http

Create a Domain name service record set in azure by entering the public ip address of the vm and domain name
1. First add a inbound rule Allow all http traffic port 80 in Network Security Group in Azure

### Enter the domain url in browser

### Accessing Nginx via HTTPS

1. Install Certbot

```
sudo apt install certbot python3-certbot-nginx
```

2. Check Nginx Configuration

```
sudo nano /etc/nginx/sites-available/example.com
```

locate the server_name directive and make sure it is set to your domain name. As you want to include the domain name with and without the www. prefix,
```
server_name <example.com> <www.example.com> -- #change the example to your Domain name
```

3. Obtain the SSL/TLS Certificate

```
sudo certbot --nginx -d example.com -d www.example.com` -- #change the example to your Domain name
```

The output asks you to configure your HTTPS settings. Enter your email address and agree to the terms of service to continue.
In Network Security Group add an Inbound rule with Allow all HTTPS traffic on port 443 

Enter Domain url in browser, the connection is secured.

# Steps for installing Nginx Ingress Controller, Ingress, and cert-manager

1. Create a cluster in aks

Installing Nginx Ingress Controller

### Create all yaml file in one name space

Yaml file link: 

https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml

1. To create the Nginx Ingress Controller 

```
kubectl create -f <file name>
```

Exposing Nginx Ingress Controller using Load Balancer the file is there in yaml file

Validate the Nginx Ingress Controller

```
kubectl get pods
```

```
kubectl get services
```

### Access pod using https

1. In Azure aks, go to Networking>enable http application routing and save

2. Installing cert-manager

Yaml file link:

https://github.com/jetstack/cert-manager/releases/download/v1.9.1/cert-manager.yaml

To create cert-manager 

```
kubectl create -f <file name>
```

Check pods are created 

```
kubectl get pods
```

3. Create Cluster Issuer

yaml file

``` 
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
  namespace: cert-manager
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <your email>
    privateKeySecretRef:
      name: letsencrypt
    solvers:
    - http01:
        ingress:
          class: nginx
```

In Yaml file provide your Email id

To create Cluster Issuer 

```
kubectl create -f <file name>
```

4. Create a Domain name service Record set.

Create an Ingress kind, 
yaml file 

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt"
spec:
  tls:
    - hosts:
      - <your domain URL>
      secretName: letsencrypt
  rules:
    - host: <your domain URL>
      http:
        paths:
        - path: /
          pathType: Prefix
          backend:
            service:
              name: app
              port:
                number: 80
```

In yaml file provide your Domain url

To create Ingress Kind 

```
kubectl create -f <file name>
```

Create a sample application pod,

Application Deployment Yaml file

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
  labels:
    app: app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
      - name: app
        image: nginx:latest
        ports:
        - containerPort: 80
```

Create sample application deployment 
```
kubectl create -f <file name>
```

Create a service for sample application

Application service Yaml file

```
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  selector:
    app: app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

create Application service kind 
```
kubectl create -f <file name>
```

Get Ingress kind IP address 

```
kubectl get Ingress
```

Create a Record set in Domain Name Service in Azure and provide the Ingress kind IP address and save

Enter Domain url in browser the connection is secured.

Reference Links.

1. https://phoenixnap.com/kb/how-to-install-nginx-on-ubuntu-20-04

2. https://platform9.com/learn/v1.0/tutorials/nginix-controller-via-yaml

3. https://cloud.yandex.com/en/docs/managed-kubernetes/tutorials/ingress-cert-manager#install-certs-manager

Reference Yaml files.

1. https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml

2. https://github.com/jetstack/cert-manager/releases/download/v1.9.1/cert-manager.yaml










