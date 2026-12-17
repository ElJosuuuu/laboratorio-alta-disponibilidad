# Evidencia 2.3: ConfigMaps, Secrets y autoescalado con HPA

## Qué se realizó

1. Se creó el ConfigMap `inventory-config` (3 datos) y el Secret `inventory-secrets` (2 datos).
2. Se actualizó el Deployment para inyectar esas variables como variables de entorno.
3. Se verificó la inyección dentro del Pod (con la contraseña tapada).
4. Se habilitó `metrics-server` en Minikube.
5. Se creó el HPA `inventory-hpa` (mínimo 2, máximo 6 réplicas, objetivo de CPU 50%).
6. Se generó carga (20 procesos concurrentes durante 180 s) y se observó el escalamiento automático.

## Pasos y comandos (PowerShell)

```powershell
cd unidad-2-kubernetes\02-laboratorio\proyecto-base-unidad-02\inventory-service

# Paso 1: ConfigMap y Secret
kubectl apply -f k8s\config-secrets.yaml
kubectl get configmap inventory-config
kubectl get secret inventory-secrets

# Paso 2: Deployment con la sección env (configMapKeyRef y secretKeyRef)
kubectl apply -f k8s\deployment-service.yaml
kubectl get pods -l app=inventory-service --watch

# Paso 3: verificar variables (contraseña tapada)
$POD_NAME = kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}'
kubectl exec $POD_NAME -- env | Select-String -CaseSensitive "^(APP_ENVIRONMENT|INVENTORY_DB_HOST|LOG_LEVEL|DB_PASSWORD)=" | ForEach-Object { $_ -replace '(DB_PASSWORD=).*', '$1********' }

# Paso 4: Metrics Server
minikube addons enable metrics-server
kubectl get pods -n kube-system | Select-String "metrics-server"
kubectl top pods

# Paso 5: HPA
kubectl apply -f k8s\hpa.yaml
kubectl get hpa inventory-hpa

# Paso 6: carga (3 terminales)
# Terminal 1: kubectl get hpa inventory-hpa --watch
# Terminal 2: kubectl get pods -l app=inventory-service --watch
# Terminal 3:
kubectl create -f k8s\load-generator.yaml
kubectl wait --for=condition=Ready pod/inventory-load-gen --timeout=90s
kubectl logs -f inventory-load-gen

# Al terminar
kubectl describe hpa inventory-hpa | Select-String "SuccessfulRescale"
kubectl get pod inventory-load-gen
```

## Evidencias

**2.3.1 ConfigMap y Secret.** `inventory-config` con 3 datos e `inventory-secrets` (tipo `Opaque`) con 2.

![ConfigMap y Secret](evidencia2.3.1.png)

**2.3.2 Pods recreados con las variables.** Al aplicar el Deployment, los Pods se reemplazan con un rolling update (`5586b99dcc-...`).

![Pods recreados](evidencia2.3.2.png)

**2.3.3 Variables inyectadas y Metrics Server.** `APP_ENVIRONMENT=production-k8s`, `INVENTORY_DB_HOST=db.acme.local`, `LOG_LEVEL=INFO` y `DB_PASSWORD=********`. Después se habilita el addon `metrics-server`.

![Variables y Metrics Server](evidencia2.3.3.png)

**2.3.4 Métricas disponibles.** `metrics-server` en `1/1 Running` y `kubectl top pods` muestra CPU (5m por Pod de inventario) y memoria.

![kubectl top pods](evidencia2.3.4.png)

**2.3.5 HPA creado.** `cpu: 4%/50%`, mínimo 2, máximo 6, réplicas actuales 2.

![HPA creado](evidencia2.3.5.png)

**2.3.6 Inicio de la carga.** Comprobación inicial `HTTP/1.1 200 OK` con el JSON del servicio e inicio de 20 procesos durante 180 s.

![Inicio de la carga](evidencia2.3.6.png)

**2.3.7 Pods creados por el HPA.** Aparecen `2pnls`, `ss7g6`, `jmh9k` y `s2s4w` hasta llegar a 6 Pods.

![Escalamiento de Pods](evidencia2.3.7.png)

**2.3.8 HPA bajo carga.** El CPU sube a `226%/50%` y las réplicas pasan de 2 a 4.

![HPA bajo carga](evidencia2.3.8.png)

**2.3.9 Fin de la prueba.** Cada proceso completó unas 950 peticiones y la carga terminó sin errores. Los eventos del HPA muestran los cambios de tamaño a 4, a 6 (CPU arriba del objetivo) y de regreso a 2 (*All metrics below target*). El generador quedó en `Completed`.

![Fin de la prueba](evidencia2.3.9.png)

## Qué se observa y cómo explicarlo

- **ConfigMap vs Secret:** el ConfigMap guarda datos no confidenciales y el Secret guarda credenciales. El Secret solo está codificado en base64 (no cifrado), así que en producción se debe activar el cifrado en `etcd` y restringir el acceso con RBAC. La misma imagen sirve para varios ambientes cambiando solo la configuración.
- **Cálculo del HPA:** compara el uso promedio de CPU contra el `request` del contenedor (100m). Réplicas deseadas = réplicas actuales × (CPU actual / CPU objetivo). Con 226% en 2 Pods: 2 × 226 / 50 ≈ 9, limitado por `maxReplicas: 6`. Escala por pasos (2 → 4 → 6).
- **Reducción:** al terminar la carga, el HPA espera una ventana de estabilización de unos 5 minutos antes de reducir, para no quitar Pods por una baja momentánea. Después regresa a `minReplicas: 2`.
