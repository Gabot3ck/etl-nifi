# ETL Apache NiFi — SAP B1 (MSSQL) → PostgreSQL

> Documentación de ambiente de desarrollo local  
> Sistema Operativo: Windows 11 + Docker Desktop  
> Versión NiFi: 2.9.0

---

## Índice

1. [Requisitos previos](#1-requisitos-previos)
2. [Estructura del proyecto](#2-estructura-del-proyecto)
3. [Configuración Docker — NiFi](#3-configuración-docker--nifi)
4. [Configuración Docker — PostgreSQL](#4-configuración-docker--postgresql)
5. [Drivers JDBC](#5-drivers-jdbc)
6. [Levantar el ambiente](#6-levantar-el-ambiente)
7. [Configuración de red Docker](#7-configuración-de-red-docker)
8. [Controller Services en NiFi](#8-controller-services-en-nifi)
9. [Flujo ETL: MSSQL → PostgreSQL](#9-flujo-etl-mssql--postgresql)
10. [Consultas de verificación PostgreSQL](#10-consultas-de-verificación-postgresql)
11. [Comandos útiles](#11-comandos-útiles)
12. [Solución de problemas frecuentes](#12-solución-de-problemas-frecuentes)

---

## 1. Requisitos previos

| Herramienta | Versión | Notas |
|---|---|---|
| Windows 11 | 22H2+ | WSL 2 habilitado |
| Docker Desktop | 4.x+ | Con WSL 2 backend |
| pgAdmin 4 | 7.x+ | Para administrar PostgreSQL |

### Habilitar WSL 2 (si no está activo)

```powershell
# Ejecutar como Administrador
wsl --install
wsl --set-default-version 2
```

---

## 2. Estructura del proyecto

```
C:\Users\gcastillo\Desktop\nifi-etl\
├── docker-compose.yml          ← configuración principal
├── .env                        ← variables sensibles (NO subir a Git)
├── nifi-data\                  ← datos persistentes de NiFi (flujos)
├── nifi-logs\                  ← logs de NiFi
├── nifi-drivers\               ← drivers JDBC
│   ├── mssql-jdbc-13.4.0.jre11.jar
│   └── postgresql-42.7.11.jar
└── nifi-input\                 ← archivos CSV/JSON/Excel para ingesta
```

> ⚠️ **Nunca elimines `nifi-data\`** — ahí viven todos tus flujos configurados en NiFi.

---

## 3. Configuración Docker — NiFi

### docker-compose.yml

```yaml
services:
  nifi:
    image: apache/nifi:2.9.0
    container_name: nifi-etl
    ports:
      - "8443:8443"
    environment:
      - NIFI_WEB_HTTPS_PORT=8443
      - NIFI_WEB_HTTPS_HOST=0.0.0.0
      - SINGLE_USER_CREDENTIALS_USERNAME=admin
      - SINGLE_USER_CREDENTIALS_PASSWORD=admin1234567
      - NIFI_JVM_HEAP_INIT=2g
      - NIFI_JVM_HEAP_MAX=8g
    volumes:
      - ./nifi-data:/opt/nifi/nifi-current/data
      - ./nifi-logs:/opt/nifi/nifi-current/logs
      - ./nifi-drivers:/opt/nifi/drivers
      - ./nifi-input:/opt/nifi/input
    restart: unless-stopped
    mem_limit: 4g
```

> ⚠️ La contraseña debe tener **mínimo 12 caracteres** o NiFi 2.x falla al iniciar.

### Acceso a la interfaz web

```
URL:      https://localhost:8443/nifi
Usuario:  admin
Password: admin1234567
```

El navegador mostrará advertencia de certificado autofirmado → clic en **Avanzado → Continuar**.

---

## 4. Configuración Docker — PostgreSQL

### Datos del contenedor actual

| Campo | Valor |
|---|---|
| **Nombre del contenedor** | `intranet_postgres_dev` |
| **Imagen** | `postgres:16.14-alpine3.23` |
| **Puerto expuesto** | `5432:5432` |
| **Usuario administrador** | `intranet_admin` |
| **Base de datos por defecto** | `postgres` |
| **Base de datos NiFi** | `db_scanavini` |
| **Volumen de datos** | Volumen nombrado Docker (gestionado internamente) |

> ⚠️ Este contenedor es **compartido con otros proyectos** — no lo elimines ni modifiques la configuración base sin coordinar con el equipo.

---

### docker-compose.yml del contenedor PostgreSQL

```yaml
services:
  postgres:
    image: postgres:16.14-alpine3.23
    container_name: intranet_postgres_dev
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=intranet_admin
      - POSTGRES_PASSWORD=TU_PASSWORD_ADMIN
      - POSTGRES_DB=postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

> 📁 Este `docker-compose.yml` vive en un proyecto separado al de NiFi.  
> 🔒 Las credenciales reales se almacenan en un archivo `.env` en la misma carpeta del compose. No subir `.env` a Git.

---

### Base de datos y usuario para NiFi

La base de datos de prueba es `db_scanavini` y el usuario `gcastillo` para el proyecto ETL.

> **Nota:** Todos los comandos `psql` usan `-d postgres` para conectarse a la base de datos por defecto definida en el `docker-compose.yml`. Sin este flag, `psql` intenta conectarse a una base de datos con el nombre del usuario (`intranet_admin`), que no existe, y falla con `FATAL: database "intranet_admin" does not exist`.

#### Paso 1 — Verificar que el contenedor está corriendo
```powershell
docker ps | findstr intranet_postgres_dev
```

#### Paso 2 — Crear la base de datos
```powershell
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "CREATE DATABASE db_scanavini;"
```

#### Paso 3 — Crear el usuario para NiFi
```powershell
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "CREATE USER gcastillo WITH PASSWORD 'TU_PASSWORD';"
```

#### Paso 4 — Dar permisos sobre la base de datos
```powershell
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "GRANT ALL PRIVILEGES ON DATABASE db_scanavini TO gcastillo;"
```

#### Paso 5 — Dar permisos sobre el schema public

> Estos comandos usan `-d db_scanavini` porque los permisos de schema se otorgan dentro de la base de datos destino.

```powershell
docker exec -it intranet_postgres_dev psql -U intranet_admin -d db_scanavini -c "GRANT ALL ON SCHEMA public TO gcastillo;"

docker exec -it intranet_postgres_dev psql -U intranet_admin -d db_scanavini -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO gcastillo;"

docker exec -it intranet_postgres_dev psql -U intranet_admin -d db_scanavini -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO gcastillo;"
```

#### Paso 6 — Crear las tablas del proyecto
```powershell
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "
CREATE TABLE IF NOT EXISTS facturas_sap (
    doc_num    INTEGER,
    card_name  VARCHAR(200),
    doc_total  NUMERIC(18,6)
);"
```

#### Paso 7 — Verificar que todo quedó bien
```powershell
# Ver la base de datos creada
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\l"

# Ver el usuario creado
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\du"

# Probar conexión con el nuevo usuario
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "SELECT current_user, current_database();"

# Verificar que la tabla existe
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "\dt public.*"
```

El tercer comando debe responder:

```
 current_user | current_database
--------------+-----------------
 gcastillo    | db_scanavini
```

---

### Conexión desde pgAdmin 4

| Campo | Valor |
|---|---|
| **Host** | `localhost` |
| **Port** | `5432` |
| **Maintenance DB** | `postgres` |
| **Username** | `intranet_admin` |
| **Password** | `TU_PASSWORD_ADMIN` |
| **Nombre de la conexión** | `Postgres Docker` |

---

### Regla de nomenclatura de columnas

> ⚠️ **Usar siempre snake_case** para nombres de columnas en PostgreSQL (`doc_num`, `card_name`, `doc_total`).  
> En la query del `ExecuteSQL` de NiFi, los campos de SAP B1 deben llevar alias en snake_case:

```sql
-- ✅ Correcto
SELECT T0.DocNum AS doc_num, T0.CardName AS card_name

-- ❌ Incorrecto — causa error "None of the fields map to the columns"
SELECT T0.DocNum, T0.CardName
```

---

## 5. Drivers JDBC

### Archivos necesarios

| Driver | Archivo | Descarga |
|---|---|---|
| SQL Server (SAP B1) | `mssql-jdbc-13.4.0.jre11.jar` | [Microsoft JDBC](https://learn.microsoft.com/en-us/sql/connect/jdbc/download-microsoft-jdbc-driver-for-sql-server) |
| PostgreSQL | `postgresql-42.7.11.jar` | [PostgreSQL JDBC](https://jdbc.postgresql.org/download/) |

> ⚠️ Usar siempre el `.jre11.jar` para MSSQL — NiFi 2.x corre sobre Java 11.

### Verificar que NiFi los reconoce

```powershell
docker exec nifi-etl ls /opt/nifi/drivers/
# Resultado esperado:
# mssql-jdbc-13.4.0.jre11.jar
# postgresql-42.7.11.jar
```

---

## 6. Levantar el ambiente

```powershell
# Posicionarse en la carpeta del proyecto
cd C:\Users\gcastillo\Desktop\nifi-etl

# Levantar NiFi
docker compose up -d

# Ver logs (esperar mensaje "NiFi has started", tarda ~2-3 min)
docker logs -f nifi-etl

# Detener
docker compose stop

# Detener y eliminar contenedores (no elimina volúmenes)
docker compose down
```

---

## 7. Configuración de red Docker

### Problema

NiFi y PostgreSQL corren en **redes Docker distintas** por defecto y no se ven entre sí.

| Contenedor | Red |
|---|---|
| `nifi-etl` | `nifi-etl_default` |
| `intranet_postgres_dev` | `bridge` |

### Solución — conectar PostgreSQL a la red de NiFi

```powershell
# Conectar el contenedor Postgres a la red de NiFi
docker network connect nifi-etl_default intranet_postgres_dev

# Verificar que quedó en ambas redes
docker inspect intranet_postgres_dev --format='{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
# Resultado esperado: bridge nifi-etl_default

# Verificar conectividad desde NiFi hacia Postgres
docker exec nifi-etl bash -c "curl -v telnet://intranet_postgres_dev:5432" 2>&1 | head -5
# Resultado esperado: "Connected to intranet_postgres_dev ... port 5432"
```

> ⚠️ Este comando debe ejecutarse **cada vez que se reinicia el contenedor Postgres** — la conexión de red no es persistente entre reinicios.

### Solución permanente (recomendada)

Agregar la red al `docker-compose.yml` de Postgres o crear una red compartida:

```powershell
# Crear red compartida una sola vez
docker network create nifi-postgres-network

# Conectar ambos contenedores
docker network connect nifi-postgres-network nifi-etl
docker network connect nifi-postgres-network intranet_postgres_dev
```

---

## 8. Controller Services en NiFi

### Regla fundamental

> ⚠️ **Siempre crear los Controller Services desde dentro del processor** usando **"Create new service"** en el campo correspondiente. Esto garantiza que quedan en el scope correcto del canvas y NiFi los reconoce sin errores de ID externo.

### Cómo acceder a los Controller Services del canvas

```
Canvas → clic derecho en área vacía → Configure → Controller Services
```

> ❌ NO usar: ☰ → Controller Settings → Management Controller Services  
> (esos son de scope global y los processors del canvas no los pueden usar)

---

### 8.1 DBCPConnectionPool — SAP B1 (MSSQL Server)

| Propiedad | Valor |
|---|---|
| **Database Connection URL** | `jdbc:sqlserver://IP_SERVIDOR:1433;databaseName=SBO_EMPRESA;encrypt=false;trustServerCertificate=true` |
| **Database Driver Class Name** | `com.microsoft.sqlserver.jdbc.SQLServerDriver` |
| **Database Driver Location(s)** | `/opt/nifi/drivers/mssql-jdbc-13.4.0.jre11.jar` |
| **Database User** | `sa` (o usuario SQL dedicado) |
| **Password** | `TU_PASSWORD_SAP` |
| **Validation Query** | `SELECT 1` |
| **Max Total Connections** | `10` |

**Cadenas de conexión según escenario:**

```
# Instancia por defecto (puerto 1433)
jdbc:sqlserver://IP_SERVIDOR:1433;databaseName=SBO_EMPRESA;encrypt=false;trustServerCertificate=true

# Instancia nombrada
jdbc:sqlserver://IP_SERVIDOR;instanceName=SQLEXPRESS;databaseName=SBO_EMPRESA;encrypt=false;trustServerCertificate=true

# Puerto personalizado
jdbc:sqlserver://IP_SERVIDOR:PUERTO;databaseName=SBO_EMPRESA;encrypt=false;trustServerCertificate=true
```

---

### 8.2 DBCPConnectionPool — PostgreSQL

| Propiedad | Valor |
|---|---|
| **Database Connection URL** | `jdbc:postgresql://intranet_postgres_dev:5432/db_scanavini` |
| **Database Driver Class Name** | `org.postgresql.Driver` |
| **Database Driver Location(s)** | `/opt/nifi/drivers/postgresql-42.7.11.jar` |
| **Database User** | `gcastillo` |
| **Password** | `TU_PASSWORD_POSTGRES` |
| **Validation Query** | `SELECT 1` |
| **Max Total Connections** | `10` |

---

### 8.3 Servicios de Record

| Servicio | Uso | Configuración |
|---|---|---|
| `AvroReader` | Leer salida de `ExecuteSQL` | Todo por defecto |
| `JsonRecordSetWriter` | Convertir Avro → JSON | Todo por defecto |
| `JsonTreeReader` | Leer JSON en `PutDatabaseRecord` | Todo por defecto |
| `CSVReader` | Leer archivos CSV | Schema Access Strategy: `Use String Fields From Header` |

---

## 9. Flujo ETL: MSSQL → PostgreSQL

### Arquitectura

```
[SAP B1 MSSQL]
      │
      ▼
 ExecuteSQL          ← extrae datos via SQL
      │ success
      ▼
 ConvertRecord       ← convierte Avro → JSON
      │ success
      ▼
 PutDatabaseRecord   ← inserta en PostgreSQL
      │
[PostgreSQL]
```

---

### 9.1 Processor: ExecuteSQL

| Propiedad | Valor |
|---|---|
| **Database Connection Pooling Service** | DBCPConnectionPool MSSQL |
| **SQL select query** | *(ver queries abajo)* |
| **Max Rows Per Flow File** | `0` (todos en un FlowFile) |
| **Output Batch Size** | `0` |
| **Fetch Size** | `1000` |

**Relationships:**

| Relación | Acción |
|---|---|
| `success` | Conectar a ConvertRecord |
| `failure` | ✅ terminate |

**Query de extracción — Facturas SAP B1:**

```sql
SELECT TOP 100
    T0.DocNum    AS doc_num,
    T0.CardName  AS card_name,
    T0.DocTotal  AS doc_total
FROM OINV T0
ORDER BY T0.DocDate DESC
```

> ⚠️ **Importante:** Usar aliases en snake_case (`AS doc_num`) para que coincidan exactamente con las columnas de PostgreSQL y evitar el error `None of the fields in the record map to the columns`.

---

### 9.2 Processor: ConvertRecord

| Propiedad | Valor |
|---|---|
| **Record Reader** | `AvroReader` |
| **Record Writer** | `JsonRecordSetWriter` |

**Relationships:**

| Relación | Acción |
|---|---|
| `success` | Conectar a PutDatabaseRecord |
| `failure` | ✅ terminate |

---

### 9.3 Processor: PutDatabaseRecord

| Propiedad | Valor |
|---|---|
| **Record Reader** | `JsonTreeReader` |
| **Database Connection Pooling Service** | DBCPConnectionPool PostgreSQL |
| **Statement Type** | `INSERT` |
| **Schema Name** | `public` |
| **Table Name** | `facturas_sap` |
| **Column Name Translation Strategy** | `NO_TRANSLATION` |
| **Unmatched Field Behavior** | `Ignore Unmatched Fields` |
| **Unmatched Column Behavior** | `Ignore Unmatched Columns` |
| **Translate Field Names** | `false` |

**Relationships:**

| Relación | Acción |
|---|---|
| `success` | ✅ terminate |
| `failure` | ✅ terminate |
| `retry` | ✅ terminate |

---

### 9.4 Tabla destino en PostgreSQL

```sql
CREATE TABLE IF NOT EXISTS facturas_sap (
    doc_num    INTEGER,
    card_name  VARCHAR(200),
    doc_total  NUMERIC(18,6)
);
```

---

### 9.5 Scheduling recomendado (ExecuteSQL)

| Propiedad | Valor |
|---|---|
| **Scheduling Strategy** | `Timer driven` |
| **Run Schedule** | `60 sec` (desarrollo) |
| **Concurrent Tasks** | `1` |

---

## 10. Consultas de verificación PostgreSQL

```sql
-- Verificar carga
SELECT COUNT(*) AS total_facturas FROM facturas_sap;

-- Ver primeros registros
SELECT * FROM facturas_sap ORDER BY doc_num LIMIT 20;

-- Total facturado
SELECT
    COUNT(*)                 AS cantidad_facturas,
    SUM(doc_total)           AS total_facturado,
    ROUND(AVG(doc_total),2)  AS promedio,
    MIN(doc_total)           AS minimo,
    MAX(doc_total)           AS maximo
FROM facturas_sap;

-- Top 10 clientes
SELECT
    card_name,
    COUNT(*)        AS facturas,
    SUM(doc_total)  AS total
FROM facturas_sap
GROUP BY card_name
ORDER BY total DESC
LIMIT 10;

-- Clientes con más de una factura
SELECT card_name, COUNT(*) AS facturas, SUM(doc_total) AS total
FROM facturas_sap
GROUP BY card_name
HAVING COUNT(*) > 1
ORDER BY facturas DESC;
```

---

## 11. Comandos útiles

### Docker

```powershell
# Ver contenedores activos
docker ps

# Ver logs en tiempo real
docker logs -f nifi-etl

# Ver logs con filtro de errores
docker logs nifi-etl --tail=100 | findstr /i "error\|ERROR\|warn"

# Reiniciar NiFi
docker compose restart nifi

# Ver redes de un contenedor
docker inspect intranet_postgres_dev --format='{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'

# Ver IP de un contenedor
docker inspect intranet_postgres_dev --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'

# Listar redes Docker
docker network ls

# Conectar contenedor a una red
docker network connect nifi-etl_default intranet_postgres_dev
```

### PostgreSQL desde consola

```powershell
# Conectarse como administrador
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres

# Conectarse a la base de datos de NiFi
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini

# Listar todas las bases de datos
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\l"

# Listar usuarios
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\du"

# Listar tablas del schema public
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "\dt public.*"

# Ejecutar query directa
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "SELECT COUNT(*) FROM facturas_sap;"

# Ver tamaño de la base de datos
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "SELECT pg_size_pretty(pg_database_size('db_scanavini'));"
```

### Verificar drivers en NiFi

```powershell
docker exec nifi-etl ls -la /opt/nifi/drivers/
```

---

## 12. Solución de problemas frecuentes

### ❌ NiFi no inicia — bootstrap.conf not found

**Causa:** Carpeta `nifi-conf` montada vacía sobreescribe la configuración interna.  
**Solución:** No montar el volumen `nifi-conf` — usar volúmenes nombrados para `data` y `logs`.

---

### ❌ Controller Service disabled / ID externo

**Causa:** Los servicios fueron creados en el scope incorrecto (Management en vez de Canvas).  
**Solución:** Crear siempre desde dentro del processor con **"Create new service"**.  
Si persiste, detener NiFi y limpiar el flow cacheado:

```powershell
docker compose stop nifi
docker run --rm -v nifi-etl_nifi-data:/data alpine sh -c "rm -f /data/conf/flow.json.gz"
docker compose start nifi
```

---

### ❌ Failed password authentication (PostgreSQL)

**Causa:** Contraseña incorrecta o usuario no existe.  
**Verificar:**

```powershell
# Listar usuarios (usar -d postgres para evitar error de base de datos inexistente)
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\du"

# Verificar que la base de datos existe
docker exec -it intranet_postgres_dev psql -U intranet_admin -d postgres -c "\l"

# Probar conexión con el usuario NiFi
docker exec -it intranet_postgres_dev psql -U gcastillo -d db_scanavini -c "SELECT current_user, current_database();"
```

> 💡 Siempre incluir `-d postgres` (o `-d db_scanavini`) al conectarse con `psql`. Sin este flag, `psql` intenta conectarse a una base de datos con el nombre del usuario, que puede no existir.

---

### ❌ Connection refused al puerto 5432

**Causa:** NiFi y PostgreSQL están en redes Docker distintas.  
**Solución:**

```powershell
docker network connect nifi-etl_default intranet_postgres_dev
```

---

### ❌ None of the fields map to the columns

**Causa:** Los nombres de campos del JSON (CamelCase) no coinciden con las columnas PostgreSQL (snake_case).  
**Solución:** Usar aliases en la query del `ExecuteSQL`:

```sql
SELECT T0.DocNum AS doc_num, T0.CardName AS card_name, T0.DocTotal AS doc_total
FROM OINV T0
```

---

### ❌ REMOVE_UNDERSCORE elimina columnas

**Causa:** `Column Name Translation Strategy` configurado como `REMOVE_UNDERSCORE`.  
**Solución:** Cambiar a `NO_TRANSLATION` en el `PutDatabaseRecord`.

---

## Tablas principales SAP B1 (referencia)

| Tabla | Contenido |
|---|---|
| `OINV` | Facturas de clientes (cabecera) |
| `INV1` | Líneas de facturas |
| `ORDR` | Órdenes de venta (cabecera) |
| `RDR1` | Líneas de órdenes de venta |
| `OCRD` | Clientes y proveedores |
| `OITM` | Maestro de artículos |
| `OIVL` | Movimientos de inventario |
| `OJDT` | Asientos contables |

---

*Última actualización: Mayo 2026 — Ambiente de desarrollo Windows 11*