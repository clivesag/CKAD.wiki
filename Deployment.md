apiVersion: apps/v1
kind: Deployment
metadata:
 name: nginx-pod10
 labels:
  app: nginx-app10
 namespace: web
spec:
 replicas: 4
 selector:
  matchLabels:
   app: nginx-app10
 template:
  metadata:
   labels:
    app: nginx-app10
  spec:
   containers:
   - name: nginx
     image: nginx
     command: ["sh", "-c", "echo $(MY_VAR) && sleep 3000"]
     env:
     - name: MY_VAR
       valueFrom:
        configMapKeyRef:
         name: myconfig
         key:  myvalue

apiVersion: v1
kind: ConfigMap
metadata:
 name: myconfig
 namespace: web
data: 
 myvalue: Myvalue
 anothervalue: Myvalue