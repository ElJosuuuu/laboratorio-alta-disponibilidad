# Evidencia 2.1: Inspección de arquitectura y componentes de Kubernetes

## Qué se realizó

1. Se inspeccionaron los componentes del Control Plane en el namespace `kube-system`.
2. Se desplegó `core-demo-quarkus` (2 réplicas con la imagen `catalog-service:1.0.0`) y se rastreó la secuencia de eventos.
3. Se revisaron las IPs asignadas a cada Pod.
4. Se probó la conectividad directa entre Pods (red plana, sin NAT).
5. Se revisó la jerarquía Deployment → ReplicaSet → Pods.

## Pasos y comandos (PowerShell)

Preparar la imagen de `catalog-service` y cargarla en Minikube:

```powershell
cd unidad-2-kubernetes\02-laboratorio\proyecto-base-unidad-02\catalog-service
mvn package -DskipTests
docker build -t catalog-service:1.0.0 .
minikube image load catalog-service:1.0.0
```

En `demo-deployment.yaml` se usó `image: catalog-service:1.0.0`.

```powershell
# Paso 1: Control Plane
kubectl get pods -n kube-system -o wide
kubectl get --raw='/readyz?verbose'

# Paso 2: Deployment y eventos
kubectl apply -f demo-deployment.yaml
kubectl get events --sort-by='.metadata.creationTimestamp' -n default

# Paso 3: IPs de los Pods
kubectl get pods -l app=core-demo -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName,STATUS:.status.phase

# Paso 4: conectividad directa entre Pods
$POD_1_IP = kubectl get pods -l app=core-demo -o jsonpath='{.items[0].status.podIP}'
$POD_2_NAME = kubectl get pods -l app=core-demo -o jsonpath='{.items[1].metadata.name}'
kubectl exec -it $POD_2_NAME -- curl -s http://${POD_1_IP}:8080/health

# Paso 5: jerarquía
kubectl get replicasets -l app=core-demo
kubectl get deployment,replicaset,pods -l app=core-demo
```

## Evidencias

**2.1.1 Componentes del Control Plane.** Todos en `1/1 Running`: `etcd`, `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `kube-proxy`, `coredns`, `kindnet` y `storage-provisioner`.

![Componentes del Control Plane](evidencia2.1.1.png)

**2.1.2 Eventos del Deployment.** Secuencia `ScalingReplicaSet` (0 → 2), `SuccessfulCreate`, `Scheduled`, `Pulled`, `Created` y `Started`.

![Eventos del Deployment](evidencia2.1.2.png)

**2.1.3 IPs de los Pods.** Cada Pod tiene su propia IP (`10.244.0.3` y `10.244.0.4`) en el nodo `minikube`.

![IPs de los Pods](evidencia2.1.3.png)

**2.1.4 Conectividad entre Pods.** El Pod 2 consultó `/health` del Pod 1 por su IP y respondió `"status": "UP"`.

![Curl entre Pods](evidencia2.1.4.png)

**2.1.5 Jerarquía Deployment → ReplicaSet → Pods.** Deployment `2/2`, ReplicaSet con `DESIRED 2 / CURRENT 2 / READY 2` y 2 Pods `Running`.

![Jerarquía de objetos](evidencia2.1.5.png)

## Qué se observa y cómo explicarlo

- **Modelo declarativo:** el YAML describe el estado deseado (2 réplicas). El `kube-apiserver` lo guarda en `etcd`, el `controller-manager` crea el ReplicaSet y los Pods, el `scheduler` los asigna a un nodo y el `kubelet` arranca los contenedores. Eso es lo que muestran los eventos.
- **Red plana:** cada Pod recibe una IP propia del rango `10.244.x.x` (asignada por la CNI `kindnet`) y puede comunicarse con cualquier otro Pod directamente, sin NAT.
- **Jerarquía:** el Deployment administra el ReplicaSet, y el ReplicaSet garantiza que siempre existan las réplicas indicadas.
