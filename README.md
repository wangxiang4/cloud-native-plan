把微服务通信换成云原生

gRPC TODO
Kubernetes + gRPC + Envoy + Service Mesh（Istio）


Service Mesh（Istio）管理Envoy
Envoy 流量管理


Kubernetes 将docker所有的配置换成kubernates



网关换成 apisix


处理Kubernetes在写Kubernetes容器的yml

v1.34.3 生产稳定版 TODO 未知情况
底层网络插件 Calico


kubectl apply -f apisix-k8s.yaml
kubectl get pods -n apisix -w
kubectl logs -f -n apisix -l app=apisix
kubectl logs apisix-7c9654f7f4-zbvs7 -n apisix

kubectl describe pod <mysql-pod-name> -n mysql

kubectl delete deployment

kubeadm join 192.168.0.15:6443 --token q8bwg0.v93j2tq7q2bz5gxy \
        --discovery-token-ca-cert-hash sha256:2c39b16a23a9f933c2bf26931d06316ec47f5ef0c1301b1e55aab040237d33c2 

kubectl debug -it <pod-name> \ --image=busybox \ --target=<container-name>

kubectl get svc

helm install apisix apisix/apisix -f values.yaml
helm upgrade apisix apisix/apisix -f values.yaml


kubectl patch svc apisix-admin -p '{"spec":{"type":"NodePort","ports":[{"port":9180,"targetPort":9180,"nodePort":32001}]}}'



k9s 





