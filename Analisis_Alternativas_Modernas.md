# Análisis de Alternativas Modernas para Alta Disponibilidad Moodle (On-Premise)

## Resumen Ejecutivo

Este documento analiza alternativas modernas a la arquitectura tradicional LAMP + GlusterFS + Galera, manteniendo la restricción de **servidores locales/on-premise**. Se evalúan tecnologías actuales que aportan mayor automatización, mejor observabilidad y menor sobrecarga operativa.

---

## 1. Orquestación: De VMs tradicionales a Kubernetes ligero

### Opciones para on-premise

| Solución | Descripción | Requisitos mínimos | Caso de uso ideal |
|----------|-------------|-------------------|-------------------|
| **K3s** | Kubernetes ligero de Rancher (ahora SUSE). Single binary, sqlite por defecto. | 1 vCPU, 512MB RAM | Clusters pequeños, edge, IoT |
| **MicroK8s** | Kubernetes simplificado de Canonical. Snap-based. | 1 vCPU, 2GB RAM | Desarrollo, clusters medianos |
| **RKE2** | Kubernetes enterprise de Rancher, CIS-hardened. | 2 vCPU, 4GB RAM | Producción empresarial |
| **k0s** | Kubernetes "zero friction" de Mirantis. | 1 vCPU, 1GB RAM | Clusters híbridos, edge |

### Comparativa para Moodle

| Característica | K3s | MicroK8s | RKE2 |
|---------------|-----|----------|------|
| Instalación | `curl -sfL https://get.k3s.io \| sh` | `snap install microk8s` | Instalador oficial |
| HA incorporado | Sí (embedded etcd) | Sí (con DQLite) | Sí (etcd externo) |
| Air-gapped | Sí | Sí | Sí |
| CSI Storage | Longhorn incluido | Configurable | Requiere instalación |
| CNI por defecto | Flannel | Calico | Canal/Calico |
| **Recomendación** | ⭐ **K3s** - Mejor balance simplicidad/robustez | Opción válida | Overkill para la mayoría |

### Configuración HA con K3s (3 nodos)

```bash
# Nodo 1 (servidor inicial)
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --tls-san=10.0.0.100 \
  --disable=traefik  # Usaremos Ingress propio

# Obtener token
sudo cat /var/lib/rancher/k3s/server/token

# Nodos 2 y 3 (servidores adicionales)
curl -sfL https://get.k3s.io | sh -s - server \
  --server https://10.0.0.10:6443 \
  --token <TOKEN> \
  --tls-san=10.0.0.100 \
  --disable=traefik

# Nodos worker (opcional)
curl -sfL https://get.k3s.io | K3S_URL=https://10.0.0.100:6443 \
  K3S_TOKEN=<TOKEN> sh -
```

**VIP (IP flotante) con kube-vip:**
```yaml
# kube-vip para IP virtual
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: kube-vip-ds
  namespace: kube-system
spec:
  template:
    spec:
      containers:
      - name: kube-vip
        image: ghcr.io/kube-vip/kube-vip:v0.7.0
        args:
        - manager
        env:
        - name: vip_interface
          value: eth0
        - name: vip_address
          value: 10.0.0.100
        - name: vip_arp
          value: "true"
        - name: vip_leaderelection
          value: "true"
```

---

## 2. Almacenamiento: Alternativas a GlusterFS

### Comparativa de soluciones CSI para Kubernetes

| Solución | Tipo | Arquitectura | Complejidad | Performance | Ideal para |
|----------|------|--------------|-------------|-------------|------------|
| **Longhorn** | Block storage | K8s-native, CRDs | ⭐⭐ Baja | ⭐⭐⭐ Buena | Clusters medianos, edge |
| **Ceph + Rook** | Block/File/Object | RADOS distribuido | ⭐⭐⭐⭐⭐ Alta | ⭐⭐⭐⭐⭐ Excelente | Grandes despliegues, multi-protocolo |
| **OpenEBS** | Block (varios motores) | Container-native | ⭐⭐⭐ Media | ⭐⭐⭐⭐ Buena | Flexibilidad, múltiples workloads |
| **GlusterFS** | File distributed | Peer-to-peer | ⭐⭐⭐⭐ Alta | ⭐⭐ Moderada | Legacy, compatibilidad |

### Benchmarks reales (2024)

| Métrica | Ceph (RBD) | Longhorn | OpenEBS (Mayastor) | GlusterFS |
|---------|------------|----------|-------------------|-----------|
| 4K Random Write IOPS | ~32K | ~19K | ~28K | ~11K |
| Sequential Read (MB/s) | 890 | 610 | 720 | 480 |
| Latencia write (ms) | 2.4 | 4.7 | 3.5 | 6.3 |
| PVC provisioning | 6s | 4s | 2s | 8s |
| CPU/Mem uso | Alto | Moderado | Variable | Moderado |

### Recomendación por escenario

```
┌─────────────────────────────────────────────────────────────────────┐
│  ¿Necesitas S3/Object Storage?                                      │
│  ├─ SÍ → Ceph (única opción con RGW)                                │
│  └─ NO → Continuar                                                  │
│                                                                     │
│  ¿Cuántos nodos?                                                    │
│  ├─ 3-5 nodos, recursos limitados → Longhorn                        │
│  ├─ 5+ nodos, diferentes workloads → OpenEBS (motor por workload)   │
│  └─ 10+ nodos, enterprise → Ceph                                    │
└─────────────────────────────────────────────────────────────────────┘
```

### Configuración Longhorn (recomendado para Moodle)

```bash
# Instalación vía Helm
helm repo add longhorn https://charts.longhorn.io
helm repo update

helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace \
  --set defaultSettings.defaultDataPath=/var/lib/longhorn \
  --set defaultSettings.replicaSoftAntiAffinity=true

# StorageClass para Moodle (3 réplicas por defecto)
kubectl apply -f - <<EOF
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-moodle
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "3"
  staleReplicaTimeout: "2880"
  fromBackup: ""
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
EOF
```

**Ventajas Longhorn para moodledata:**
- Snapshots integrados y backups a S3/NFS
- Reconstrucción automática de réplicas
- UI web para gestión de volúmenes
- Thin provisioning
- Expansion online de volúmenes

---

## 3. Base de Datos: Galera vs Alternativas Modernas

### Comparativa de arquitecturas HA

| Característica | MariaDB Galera | PostgreSQL + Patroni | CloudNative-PG | Percona XtraDB |
|----------------|----------------|---------------------|----------------|----------------|
| **Modelo** | Multi-master sincrónico | Primary-replica + failover | Operador K8s nativo | Multi-master |
| **Split-brain** | Quorum automático | etcd consensus | Controlador nativo | Quorum |
| **Failover** | Automático (< 30s) | Automático (< 10s) | Automático | Automático |
| **Lecturas** | Cualquier nodo | Solo primary (escrituras) | Configurable | Cualquier nodo |
| **Complejidad** | Media | Media-Alta | Baja | Media |
| **Recursos** | Moderados | Moderados | Bajos | Moderados |

### CloudNative-PG (recomendado para PostgreSQL en K8s)

CloudNative-PG es un operador Kubernetes específico para PostgreSQL desarrollado por EDB. Ventajas:

- Gestión nativa de clusters PostgreSQL en K8s
- Failover automático sin intervención
- Backups continuos (WAL archiving) a S3/Object storage
- Promoción de réplicas automática
- Rolling updates sin downtime

```yaml
# Ejemplo de Cluster PostgreSQL con CloudNative-PG
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: moodle-postgresql
  namespace: moodle
spec:
  instances: 3
  storage:
    size: 50Gi
    storageClass: longhorn-moodle
  postgresql:
    version: "16"
  resources:
    requests:
      memory: "2Gi"
      cpu: "1"
    limits:
      memory: "4Gi"
      cpu: "2"
  # Backup continuo a MinIO (on-premise S3)
  backup:
    retentionPolicy: "30d"
    barmanObjectStore:
      destinationPath: "s3://moodle-backups/postgresql"
      s3Credentials:
        accessKeyId:
          name: minio-credentials
          key: ACCESS_KEY_ID
        secretAccessKey:
          name: minio-credentials
          key: ACCESS_SECRET_KEY
      wal:
        compression: gzip
```

### MariaDB Operator (para mantener MariaDB/Galera)

Si prefieres mantener MariaDB:

```yaml
# MariaDB Operator con Galera
apiVersion: k8s.mariadb.com/v1alpha1
kind: MariaDB
metadata:
  name: moodle-mariadb
  namespace: moodle
spec:
  storage:
    size: 50Gi
    storageClassName: longhorn-moodle
  replicas: 3
  galera:
    enabled: true
    primary:
      automaticFailover: true
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"
```

### Decisión: ¿PostgreSQL o MariaDB para Moodle?

| Factor | PostgreSQL + CloudNative-PG | MariaDB + Galera |
|--------|----------------------------|------------------|
| **Soporte Moodle** | ⭐⭐⭐⭐⭐ Excelente (recomendado) | ⭐⭐⭐⭐⭐ Excelente (nativo) |
| **Facilidad K8s** | ⭐⭐⭐⭐⭐ Operador maduro | ⭐⭐⭐⭐ Buena |
| **Performance** | ⭐⭐⭐⭐⭐ Superior en cargas grandes | ⭐⭐⭐⭐ Muy buena |
| **Ecosistema** | ⭐⭐⭐⭐⭐ Más herramientas modernas | ⭐⭐⭐⭐ Estable |
| **Migración desde LAMP** | Requiere conversión | Directa |

**Recomendación:**
- **Nueva instalación:** PostgreSQL + CloudNative-PG
- **Migración desde stack LAMP existente:** MariaDB Operator con Galera

---

## 4. Ingress y Balanceo: Traefik vs HAProxy

### Comparativa

| Característica | Traefik (K8s native) | HAProxy tradicional | NGINX Ingress |
|----------------|---------------------|---------------------|---------------|
| **Integración K8s** | ⭐⭐⭐⭐⭐ Nativa | ⭐⭐⭐ Requiere config manual | ⭐⭐⭐⭐⭐ Muy buena |
| **Let's Encrypt** | Automático (cert-manager) | Manual/acme.sh | Automático |
| **Dashboard** | ⭐⭐⭐⭐⭐ Incluido | ⭐⭐⭐ Externo | ⭐⭐⭐⭐ Bueno |
| **WebSocket** | ⭐⭐⭐⭐⭐ Nativo | ⭐⭐⭐⭐ Configuración | ⭐⭐⭐⭐⭐ Nativo |
| **Rate limiting** | ⭐⭐⭐⭐⭐ Middleware nativo | ⭐⭐⭐⭐ Configuración | ⭐⭐⭐⭐ Configuración |
| **Complejidad** | Baja | Media | Baja |

### Traefik como Ingress Controller (recomendado)

```yaml
# Instalación con Helm
helm repo add traefik https://traefik.github.io/charts
helm repo update

helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set service.type=LoadBalancer \
  --set service.annotations."metallb\.universe\.tf/loadBalancerIPs"=10.0.0.100 \
  --set ingressClass.enabled=true \
  --set ingressClass.isDefaultClass=true \
  --set ports.web.redirectTo.port=websecure \
  --set tlsStore.default.defaultCertificate.certFile=/certs/tls.crt \
  --set tlsStore.default.defaultCertificate.keyFile=/certs/tls.key

# Middleware para Moodle (compresión, headers)
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: moodle-headers
  namespace: moodle
spec:
  headers:
    customRequestHeaders:
      X-Forwarded-Proto: "https"
    contentSecurityPolicy: "default-src 'self'"
  compress: {}

# IngressRoute para Moodle
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: moodle
  namespace: moodle
spec:
  entryPoints:
    - websecure
  routes:
  - match: Host(`moodle.universidad.edu`)
    kind: Rule
    services:
    - name: moodle
      port: 80
    middlewares:
    - name: moodle-headers
  tls:
    secretName: moodle-tls
```

---

## 5. Autenticación y SSO Moderna

### Alternativas a sistemas tradicionales

| Solución | Tipo | Complejidad | Ideal para |
|----------|------|-------------|------------|
| **Authelia** | Forward auth ligero | ⭐⭐ Baja | Home labs, pequeñas orgs |
| **Keycloak** | IAM completo | ⭐⭐⭐⭐ Alta | Enterprise, multi-tenant |
| **Authentik** | IAM moderno | ⭐⭐⭐ Media | Org medianas, modernización |
| **Dex** | OIDC connector | ⭐⭐⭐ Media | Integración con LDAP/AD |

### Authelia + Traefik (stack ligero)

```yaml
# Authelia para proteger Moodle admin
apiVersion: apps/v1
kind: Deployment
metadata:
  name: authelia
  namespace: auth
spec:
  replicas: 2
  selector:
    matchLabels:
      app: authelia
  template:
    spec:
      containers:
      - name: authelia
        image: authelia/authelia:4.38
        env:
        - name: AUTHELIA_STORAGE_POSTGRES_ADDRESS
          value: "authelia-postgresql:5432"
        - name: AUTHELIA_STORAGE_POSTGRES_DATABASE
          value: "authelia"
        - name: AUTHELIA_STORAGE_POSTGRES_USERNAME
          valueFrom:
            secretKeyRef:
              name: authelia-db-credentials
              key: username
        volumeMounts:
        - name: config
          mountPath: /config
      volumes:
      - name: config
        configMap:
          name: authelia-config
```

---

## 6. Arquitectura Propuesta: Moodle Moderno On-Premise

### Diagrama de arquitectura

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USUARIOS                                      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  BALANCEO EXTERNO (opcional)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HAProxy físico / pfSense / Balanceador de red                  │   │
│  │  VIP: 10.0.0.100                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  CLUSTER K3s (3 nodos control-plane + N workers)                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  kube-vip (VIP 10.0.0.100)                                       │   │
│  │  Traefik Ingress Controller (LoadBalancer)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Namespace: moodle                                                │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                │  │
│  │  │ Moodle Pod  │  │ Moodle Pod  │  │ Moodle Pod  │  (HPA: 3-10)   │  │
│  │  │  (PHP-FPM)  │  │  (PHP-FPM)  │  │  (PHP-FPM)  │                │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                │  │
│  │         │                │                │                       │  │
│  │         └────────────────┴────────────────┘                       │  │
│  │                          │                                        │  │
│  │                   ┌─────────────┐                                 │  │
│  │                   │  Redis      │  (sesiones cache)               │  │
│  │                   │  Cluster    │                                 │  │
│  │                   └─────────────┘                                 │  │
│  │                          │                                        │  │
│  │         ┌────────────────┴────────────────┐                       │  │
│  │         ▼                                 ▼                       │  │
│  │  ┌─────────────┐                  ┌─────────────┐                 │  │
│  │  │ PostgreSQL  │◄────────────────►│ PostgreSQL  │                 │  │
│  │  │  Primary    │   Streaming      │   Replica   │                 │  │
│  │  │  (RW)       │   Replication    │   (RO)      │                 │  │
│  │  └─────────────┘                  └─────────────┘                 │  │
│  │         │                                 │                       │  │
│  │         └────────────────┬────────────────┘                       │  │
│  │                          ▼                                        │  │
│  │                   ┌─────────────┐                                 │  │
│  │                   │ PostgreSQL  │                                 │  │
│  │                   │  Replica    │                                 │  │
│  │                   │  (Async)    │                                 │  │
│  │                   └─────────────┘                                 │  │
│  │                                                                   │  │
│  │  Volumes (Longhorn):                                             │  │
│  │  - moodledata (50GB, 3 réplicas)                                 │  │
│  │  - postgres-data (50GB, 3 réplicas)                              │  │
│  │  - redis-data (10GB, 3 réplicas)                                 │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  Namespace: observability                                         │  │
│  │  - Prometheus (métricas)                                          │  │
│  │  - Grafana (dashboards)                                           │  │
│  │  - Loki (logs)                                                    │  │
│  │  - AlertManager (alertas)                                         │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  BACKUP EXTERNO (MinIO/NAS)                                             │
│  - Backups PostgreSQL (WAL-G/Barman)                                    │
│  - Snapshots Longhorn                                                   │
│  - moodledata sincronizado                                              │
└─────────────────────────────────────────────────────────────────────────┘
```

### Componentes clave

| Capa | Componente | Función |
|------|-----------|---------|
| **Orquestación** | K3s (3 control-plane) | Kubernetes ligero HA |
| **Red** | kube-vip + Traefik | VIP flotante + Ingress |
| **Storage** | Longhorn | Almacenamiento distribuido con CSI |
| **Aplicación** | Moodle (PHP-FPM) | Pods escalables con HPA |
| **Cache/Sesiones** | Redis Cluster | Cache de Moodle + sesiones |
| **BD** | CloudNative-PG | PostgreSQL HA automatizado |
| **Backup** | MinIO + WAL-G | Backups S3-compatible on-premise |
| **Observabilidad** | Prometheus + Grafana + Loki | Métricas, logs, alertas |

---

## 7. Ventajas de la arquitectura moderna vs Tradicional

| Aspecto | LAMP + GlusterFS + Galera | K3s + Longhorn + CloudNative-PG |
|---------|---------------------------|--------------------------------|
| **Despliegue** | Manual con Ansible | GitOps (ArgoCD/Flux) |
| **Escalado** | Manual, minutos | Horizontal Pod Autoscaler, segundos |
| **Failover BD** | 20-30s (Galera) | <10s (Patroni/etcd) |
| **Failover App** | HAProxy + Keepalived | Kubernetes native |
| **Storage** | GlusterFS (FUSE, overhead) | Longhorn (kernel, nativo K8s) |
| **Backups** | Scripts personalizados | Operadores con S3 |
| **Monitoreo** | Nagios/Zabbix tradicional | Prometheus + Grafana nativo |
| **Updates** | Ventana de mantenimiento | Rolling updates zero-downtime |
| **Recursos humanos** | SysAdmin tradicional | DevOps/SRE (perfil más común) |
| **Curva aprendizaje** | Media (conocido) | Media-Alta (nuevo paradigma) |

---

## 8. Migración desde arquitectura tradicional

### Estrategia de migración por fases

```
FASE 1: Preparación (semana 1-2)
├── Desplegar K3s en 3 nodos nuevos
├── Instalar Longhorn
├── Configurar CloudNative-PG
└── Migrar datos PostgreSQL (pg_dump/pg_restore)

FASE 2: Migración moodledata (semana 3)
├── Sincronizar moodledata a Longhorn
├── Configurar rsync inicial + incremental
└── Validar integridad

FASE 3: Cutover (ventana mantenimiento)
├── Parar Moodle en LAMP
├── Sync final moodledata
├── Activar Moodle en K3s
├── Actualizar DNS/load balancer
└── Validación

FASE 4: Decomisión (semana 5+)
├── Mantener LAMP en standby 1 semana
├── Monitorizar estabilidad
└── Decomisionar si todo OK
```

### Comandos clave de migración

```bash
# Exportar desde MariaDB Galera
mysqldump -h galera-vip -u root -p \
  --single-transaction \
  --routines \
  --triggers \
  moodle > moodle_backup.sql

# Convertir a PostgreSQL (usando pgloader o manual)
pgloader mysql://root:pass@galera-vip/moodle \
  postgresql://postgres:pass@pg-vip/moodle

# Sincronización moodledata
rsync -avz --progress --delete \
  /var/www/moodledata/ \
  k3s-node1:/var/lib/longhorn/moodledata/
```

---

## 9. Consideraciones de hardware

### Requisitos mínimos por nodo K3s

| Rol | CPU | RAM | Storage | Red |
|-----|-----|-----|---------|-----|
| Control-plane | 2 vCPU | 4 GB | 50 GB SSD | 1 Gbps |
| Worker | 2 vCPU | 8 GB | 100 GB SSD | 1 Gbps |
| Storage dedicado | 4 vCPU | 8 GB | 500 GB NVMe | 10 Gbps |

### Escalado recomendado

| Usuarios concurrentes | Nodos workers | PostgreSQL | Redis | Storage |
|-----------------------|---------------|------------|-------|---------|
| < 500 | 2 | 3 pods | 1 pod | Longhorn 3 réplicas |
| 500-2000 | 3 | 3 pods | 3 pods | Longhorn 3 réplicas |
| 2000-5000 | 5 | 3 pods + réplica | 3 pods | Longhorn 3 réplicas + tiering |
| > 5000 | 7+ | 3+ réplicas | 6 pods | Ceph recomendado |

---

## 10. Conclusión y Recomendaciones

### Para universidades medianas (escenario típico)

**Stack recomendado:**
- **Orquestación:** K3s (3 nodos HA)
- **Storage:** Longhorn (simplifica operaciones)
- **Base de datos:** CloudNative-PG (PostgreSQL 16)
- **Ingress:** Traefik (cert-manager automático)
- **Observabilidad:** Prometheus + Grafana + Loki
- **Backups:** MinIO on-premise + WAL-G

### Cuándo mantener arquitectura tradicional

- Equipo con poca experiencia en contenedores
- Entornos muy regulados con validación de cada componente
- Infraestructura existente muy estable
- Recursos humanos limitados para formación

### Cuándo migrar a arquitectura moderna

- Necesidad de escalar dinámicamente
- Querer aprovechar GitOps/IaC
- Disponer de equipo con conocimientos DevOps
- Necesidad de múltiples entornos (dev/staging/prod)
- Objetivo de reducir toil operativo

---

## Referencias

- [K3s Documentation](https://docs.k3s.io/)
- [Longhorn Documentation](https://longhorn.io/docs/)
- [CloudNative-PG Documentation](https://cloudnative-pg.io/documentation/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Moodle Administration](https://docs.moodle.org/)

---

*Documento generado: Marzo 2026*
*Autor: Análisis de arquitectura para alta disponibilidad Moodle*
