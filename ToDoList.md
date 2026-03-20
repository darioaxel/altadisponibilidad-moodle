# Estudio sobre sistemas de alta disponibilidad

## Cluster LAMP + GlusterFS + Galera (comunidad Moodle)

Escenario típico en universidades de tamaño medio que quieren un stack 100 % open-source.
Arquitectura:
* 2-3 nodos web idénticos (Apache+PHP-FPM) detrás de HAProxy/Pacemaker.
* GlusterFS en réplica 2:1 para moodledata; cualquier nodo puede fallar sin pérdida de ficheros.
* MariaDB Galera Cluster (sincrónico) para la BD; cada nodo es lector/escritor.
* Keepalived o Corosync ofrece IP flotante; fail-over < 30 s.

Documentación de referencia: aparece en foros de Moodle y en repositorios de Ansible de la propia comunidad. [documentacion](https://www.andresmartinezsoto.eu/automatizar-instalacion-moodle-con-ansible/)

Sí, puedes **sustituir ClusterControl + varias máquinas físicas/VM por contenedores Docker (o Podman) dentro de una misma máquina**, pero hay que tener claro **qué funciones dejas de tener** y **qué riesgos nuevos aparecen**.

---

### ✅ ¿Qué se puede meter en contenedores?
| Rol tradicional | Imagen/contenedor ya disponible | ¿Se puede colapsar todo en un solo host? |
|-----------------|---------------------------------|------------------------------------------|
| **MariaDB Galera** | `mariadb:10.11` | Sí (usa `network_mode: bridge` y distintos puertos) |
| **HAProxy** | `haproxy:lts-alpine` | Sí |
| **ClusterControl** | `severalnines/clustercontrol` (best-effort) | Sí, pero **no es oficialmente soportado en prod**  |
| **GlusterFS** | No hay imagen oficial; suele montarse en el host | Mejor dejarlo fuera o usar volúmenes locales bind-mount |
| **Moodle** | `moodlehq/moodle-php-apache` | Sí; tantas réplicas como CPUs |

---

### ⚠️ Límites reales al ponerlo todo “en una caja”
1. **Alta disponibilidad = 0**  
   Si el kernel del host se *paniquea* o reinotas, **se cae todo** (BBDD, balanceador, Moodle, monitoring).  
   Con ClusterControl en máquinas separadas perderías un nodo, pero el servicio seguía.

2. **Recursos compartidos**  
   - La memoria de **mysqld** y **php-fpm** comparten el mismo cgroup; un *memory leak* de Moodle puede hacer que el OOM-killer mate la BD.  
   - El **disco** es único; si se llena el volumen de logs, todos los contenedores quedan en *read-only*.

3. **Red**  
   - Los contenedores ven la misma NIC física; un *loop* de broadcast o un ataque DDoS afecta a todos.  
   - En Galera real necesitas latencia < 5 ms entre nodos; dentro del mismo host la latencia es baja, pero **ya no estás probando el comportamiento real de red**.

4. **Persistencia y réplica**  
   - GlusterFS pierde sentido (no hay nodos que replicar).  
   - La réplica de Galera sigue funcionando, pero **todos los “nodos” usan el mismo pool de discos**; un `fsck` o pérdida del volumen arrasa las 3 copias.

---

### 🧪 Caso de uso válido
Un stack “todo-en-uno” en contenedores **sí es útil** para:
- Laboratorios de CI/CD (test de Ansible, backups, etc.).  
- Demos internas que puedan reconstruirse en minutos.  
- Desarrollo local donde el programador quiera levantar Moodle + Galera con un `docker compose up`.

---

### 🔧 Esqueleto de docker-compose.yml (1-archivo-demo)
```yaml
version: "3.9"
services:
  db1:
    image: mariadb:10.11
    environment:
      MARIADB_ROOT_PASSWORD: root
      MARIADB_GALERA_CLUSTER_BOOTSTRAP: "yes"
    volumes:
      - db1:/var/lib/mysql
  db2:
    image: mariadb:10.11
    environment:
      MARIADB_ROOT_PASSWORD: root
      MARIADB_GALERA_CLUSTER_ADDRESS: gcomm://db1,db2,db3
    volumes:
      - db2:/var/lib/mysql
  db3:
    image: mariadb:10.11
    environment:
      MARIADB_ROOT_PASSWORD: root
      MARIADB_GALERA_CLUSTER_ADDRESS: gcomm://db1,db2,db3
    volumes:
      - db3:/var/lib/mysql
  haproxy:
    image: haproxy:lts-alpine
    ports:
      - "3306:3306"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg
  clustercontrol:
    image: severalnines/clustercontrol
    ports:
      - "9999:9999"
  moodle:
    image: moodlehq/moodle-php-apache
    ports:
      - "8080:80"
    environment:
      MOODLE_DB_HOST: haproxy
      MOODLE_DB_NAME: moodle
      MOODLE_DB_USER: moodle
      MOODLE_DB_PASSWORD: moodle
volumes:
  db1:
  db2:
  db3:
```

Arrancar: `docker compose up -d` y en 2-3 min tienes el “mini-clúster” local.

---

### 📌 Recomendación final
- **Pruebas y desarrollo** → Contenedores en una sola máquina: **vale**.  
- **Pre-producción o producción** → Mínimo **tres hosts físicos/VM** con ClusterControl o Kubernetes; de lo contrario **estás simulando alta disponibilidad pero sin garantía real**.

