# Evidencia 2.2: Despliegue multiservicios con health checks y rolling updates

## Qué se realizó

1. Se creó `inventory-service` desde cero con Quarkus (endpoint `/v1/inventory`).
2. Se empaquetó en Docker y se publicó en Docker Hub (`eljosuu/inventory-service:1.0.0`).
3. Se desplegaron `catalog-service` (1 réplica) e `inventory-service` (2 réplicas, `RollingUpdate` con `maxSurge: 1` y `maxUnavailable: 0`).
4. Se validaron las tres probes: Startup (`/health/started`), Readiness (`/health/ready`) y Liveness (`/health/live`).
5. Se demostró la autorreparación borrando un Pod.
6. Se actualizó a `v1.1.0` con tráfico continuo y luego se hizo rollback a `v1.0.0`.

## Pasos y comandos (PowerShell)

```powershell
cd unidad-2-kubernetes\02-laboratorio\proyecto-base-unidad-02

# Paso 2: crear el servicio
mvn io.quarkus.platform:quarkus-maven-plugin:3.38.0:create "-DprojectGroupId=com.ecom" "-DprojectArtifactId=inventory-service" "-DclassName=com.ecom.inventory.InventoryResource" "-Dpath=/v1/inventory" "-Dextensions=rest-jackson,smallrye-health,smallrye-fault-tolerance"

# Paso 3: después de editar InventoryResource.java y application.properties
cd inventory-service
mvn clean package -DskipTests

# Paso 4: imagen en Docker Hub
docker login
docker build -t eljosuu/inventory-service:1.0.0 .
docker push eljosuu/inventory-service:1.0.0
docker tag catalog-service:1.0.0 eljosuu/catalog-service:1.0.0
docker push eljosuu/catalog-service:1.0.0

# Paso 5: desplegar ambos servicios
kubectl apply -f ..\catalog-service\k8s\01-deployment.yaml -f ..\catalog-service\k8s\02-service.yaml
kubectl apply -f k8s\deployment-service.yaml
kubectl get pods
kubectl get svc

# Paso 6: health checks
$POD_NAME = kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}'
kubectl describe pod $POD_NAME | Select-String "Liveness|Readiness|Startup"
kubectl exec -it $POD_NAME -- curl localhost:8080/health/started
kubectl exec -it $POD_NAME -- curl localhost:8080/health/ready
kubectl exec -it $POD_NAME -- curl localhost:8080/health/live

# Paso 7: autorreparación (con kubectl get pods -l app=inventory-service --watch en otra terminal)
$TARGET_POD = kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}'
kubectl delete pod $TARGET_POD
kubectl get events --sort-by='.metadata.creationTimestamp' | Select-String "inventory"

# Paso 8: rolling update a v1.1.0 (se agregó el campo "version" al record)
mvn clean package -DskipTests
docker build -t eljosuu/inventory-service:1.1.0 .
docker push eljosuu/inventory-service:1.1.0

# Terminal 1: tráfico continuo
kubectl run load-gen --image=busybox -- sh -c 'while true; do TS=$(date +%H:%M:%S); RESULT=$(wget -q -O- http://inventory-service/v1/inventory 2>&1 || echo error); echo [$TS] $RESULT; sleep 1; done'
kubectl logs -f load-gen
# Terminal 2: kubectl get pods -l app=inventory-service --watch
# Terminal 3:
kubectl set image deployment/inventory-service inventory-service=eljosuu/inventory-service:1.1.0
kubectl rollout status deployment/inventory-service
kubectl rollout history deployment/inventory-service
kubectl get rs -l app=inventory-service

# Paso 9: rollback
kubectl rollout undo deployment/inventory-service
kubectl rollout status deployment/inventory-service
kubectl rollout history deployment/inventory-service
kubectl get pods -l app=inventory-service

# Limpieza
kubectl delete pod load-gen --grace-period=0 --force
```

## Evidencias

**2.2.1 Compilación de `inventory-service`.** `BUILD SUCCESS`.

![Compilación](evidencia2.2.1.png)

**2.2.2 Imagen publicada en Docker Hub.** `docker build` y `docker push` de `eljosuu/inventory-service:1.0.0`. Las capas compartidas se reutilizaron de `eljosuu/catalog-service` (*Mounted from*).

![Push de la imagen](evidencia2.2.2.png)

**2.2.3 Despliegue de ambos servicios.** Los Pods pasan de `ContainerCreating` a `1/1 Running`.

![Despliegue en curso](evidencia2.2.3.png)

**2.2.4 Pods y Services.** 1 Pod de `catalog-service` y 2 de `inventory-service` en `1/1 Running`. Services `ClusterIP`: `catalog-service` (8080) e `inventory-service` (80).

![Pods y Services](evidencia2.2.4.png)

**2.2.5 Health probes.** Las tres probes configuradas y los tres endpoints responden `"status": "UP"`.

![Health probes](evidencia2.2.5.png)

**2.2.6 Autorreparación (watch).** Se borró `dkmx8` (Terminating) y el ReplicaSet creó `6h6qq` (Pending → ContainerCreating → `1/1 Running`), mientras `jtg98` seguía atendiendo.

![Autorreparación](evidencia2.2.6.png)

**2.2.7 Autorreparación (eventos).** `Killing` del Pod borrado, `SuccessfulCreate` del reemplazo, y los avisos de las probes durante el cambio.

![Eventos de autorreparación](evidencia2.2.7.png)

**2.2.8 Compilación de v1.1.0.** `BUILD SUCCESS` con el campo `version` agregado.

![Compilación v1.1.0](evidencia2.2.8.png)

**2.2.9 Push de v1.1.0.** `1.1.0: digest: sha256:...`

![Push v1.1.0](evidencia2.2.9.png)

**2.2.10 Rolling update.** `successfully rolled out`, 2 revisiones en el historial, el ReplicaSet viejo queda en 0 y el nuevo en 2.

![Rolling update](evidencia2.2.10.png)

**2.2.11 Pods durante el rolling update.** Cada Pod nuevo (`5cc8f5cffb-...`) llega a `1/1` antes de que un Pod viejo (`549df494b9-...`) pase a `Terminating`.

![Pods durante la actualización](evidencia2.2.11.png)

**2.2.12 Tráfico durante el rolling update.** Hasta `15:39:05` responde v1.0.0; entre `15:39:07` y `15:39:14` las respuestas salen mezcladas (conviven ambas versiones); desde `15:39:15` todas son `"version":"v1.1.0"`. No hay ningún `error`: **cero downtime**.

![Transición de versiones](evidencia2.2.12.png)

**2.2.13 Rollback.** `rollout undo` completado: el historial muestra las revisiones 2 y 3 y los Pods vuelven al ReplicaSet de v1.0.0.

![Rollback](evidencia2.2.13.png)

**2.2.14 Tráfico durante el rollback.** Las respuestas pasan de `v1.1.0` a v1.0.0 (sin campo `version`), también sin errores.

![Tráfico durante el rollback](evidencia2.2.14.png)

## Qué se observa y cómo explicarlo

- **Probes:** la Startup Probe da hasta 60 s para que arranque la JVM; la Readiness Probe decide si el Pod recibe tráfico del Service; la Liveness Probe reinicia el contenedor si se queda colgado.
- **Autorreparación:** el ReplicaSet compara las réplicas deseadas (2) con las reales y crea un Pod nuevo en cuanto falta una, sin intervención manual.
- **Rolling update sin downtime:** con `maxUnavailable: 0`, Kubernetes nunca baja de 2 Pods listos; con `maxSurge: 1`, crea un Pod extra, espera a que pase la Readiness Probe y solo entonces termina uno viejo.
- **Rollback:** el ReplicaSet anterior se conserva escalado a 0, así que `rollout undo` solo vuelve a escalarlo. El *Warning* de `kubectl apply` que aparece al hacer rollback es informativo.
- El estado `Error` en Pods que se están borrando es normal: Java termina con un código distinto de 0 al recibir la señal de apagado.
