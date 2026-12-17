# Laboratorio Unidad 2: Orquestación con Kubernetes

Repositorio con los pasos, el código y las evidencias de los laboratorios de la **Unidad 2** de *Arquitectura de despliegue de alta disponibilidad* (ITQ). Se trabajó con Minikube en Windows 11, Docker Desktop, Java 25 (Temurin), Maven 3.9.16 y Quarkus.

Imágenes publicadas en Docker Hub:

- `eljosuu/catalog-service:1.0.0`
- `eljosuu/inventory-service:1.0.0`
- `eljosuu/inventory-service:1.1.0`

## Entorno

| Herramienta | Versión |
|---|---|
| Windows | 11 |
| Docker Desktop | 4.102.0 (backend WSL 2) |
| Minikube | v1.39.0 (Kubernetes v1.37.0, driver docker) |
| kubectl | v1.36.1 |
| Java | OpenJDK 25.0.5.1 (Temurin) |
| Maven | 3.9.16 |

El clúster se inició con:

```powershell
minikube start --driver=docker --cpus=4 --memory=4096
```

## Laboratorios

### 1. Laboratorio 2.1: Arquitectura y componentes de Kubernetes

- Pasos y evidencias: [evidencia/evidencia2.1](evidencia/evidencia2.1/README.md)
- Manifiesto: `unidad-2-kubernetes/02-laboratorio/demo-deployment.yaml`
- Resultado: se inspeccionó el Control Plane, se desplegaron 2 réplicas de `core-demo-quarkus`, se rastreó la secuencia de eventos, se comprobó que cada Pod tiene su propia IP (`10.244.0.x`) y que un Pod llega a otro por IP directa sin NAT (`/health` respondió `UP`).

### 2. Laboratorio 2.2: Despliegue multiservicios, health checks y rolling updates

- Pasos y evidencias: [evidencia/evidencia2.2](evidencia/evidencia2.2/README.md)
- Código: `unidad-2-kubernetes/02-laboratorio/proyecto-base-unidad-02/inventory-service/`
- Manifiestos: `inventory-service/k8s/deployment-service.yaml` y `catalog-service/k8s/`
- Resultado: `catalog-service` (1 réplica) e `inventory-service` (2 réplicas) desplegados con Startup, Readiness y Liveness probes. Al borrar un Pod, el ReplicaSet lo recreó solo. La actualización de v1.0.0 a v1.1.0 se hizo con tráfico continuo y **cero errores**, y el rollback regresó a v1.0.0 también sin cortes.

### 3. Laboratorio 2.3: ConfigMaps, Secrets y autoescalado (HPA)

- Pasos y evidencias: [evidencia/evidencia2.3](evidencia/evidencia2.3/README.md)
- Manifiestos: `inventory-service/k8s/config-secrets.yaml`, `hpa.yaml` y `load-generator.yaml`
- Resultado: la configuración y la contraseña se inyectan desde un ConfigMap y un Secret. Con 20 procesos concurrentes durante 180 s, el CPU llegó a **226%/50%** y el HPA escaló de **2 a 4 y luego a 6 réplicas**. Al terminar la carga regresó a **2**. El generador completó unas 19,000 peticiones sin errores.

## Cambios respecto a la guía

- **`kubectl get componentstatuses`** está obsoleto en Kubernetes 1.37. Para revisar la salud del Control Plane se usó `kubectl get pods -n kube-system` y `kubectl get --raw='/readyz?verbose'`.
- **Imagen de `catalog-service`:** no venía de la Unidad 1, así que se compiló con Maven y se publicó en Docker Hub como `eljosuu/catalog-service:1.0.0`. La carpeta `catalog-service` de la Unidad 2 ya trae los patrones de resiliencia, por eso no se copió la de la Unidad 1 (Paso 1 del Lab 2.2).
- **PowerShell:** algunos comandos de la guía están escritos para bash. Se adaptaron a PowerShell (por ejemplo, el generador de tráfico del Lab 2.2 sin comillas dobles internas, porque PowerShell 5 las elimina al pasarlas a `kubectl`), y los archivos se guardaron en UTF-8 sin BOM, porque Java no acepta el BOM.
- **Contraseña en las evidencias:** la variable `DB_PASSWORD` se muestra tapada (`********`) en las capturas, siguiendo la recomendación de no exponer credenciales.
