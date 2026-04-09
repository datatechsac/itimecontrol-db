# itimecontrol-db

Repositorio de versionado de base de datos para el sistema **iTimeControl**.

Este proyecto gestiona la evolución de la base de datos mediante migraciones versionadas, permitiendo despliegues controlados, auditables y consistentes en entornos on-premise y distribuidos.

---

## 🧠 Objetivo

* Mantener una única fuente de verdad para la base de datos
* Versionar todos los cambios estructurales y de datos
* Facilitar upgrades incrementales en clientes
* Evitar ejecución manual de scripts SQL
* Garantizar compatibilidad entre versiones del sistema

---

## 🧱 Estructura del proyecto

```
/database
  /migrations
    V001__init_schema.sql
    V002__seed_ubigeo.sql
    V003__seed_roles.sql
    V004__create_attendance.sql
```

---

## 🔄 Estrategia de versionado

### ✔ Migraciones

* Cada archivo representa un cambio incremental
* Se ejecuta una sola vez
* Ordenado por versión (`V001`, `V002`, etc.)

**Reglas:**

* ❌ No modificar scripts ya ejecutados
* ❌ No eliminar scripts antiguos
* ✅ Crear nuevos scripts para cada cambio

---

### ✔ Tipos de cambios

Ejemplos:

* Creación de tablas
* Alteraciones de columnas
* Creación/modificación de procedimientos almacenados
* Inserción de datos semilla (catálogos)

---

## 🚀 Ejecución de migraciones

Las migraciones se ejecutan usando Flyway.

### 📌 Opciones

* CLI (recomendado para producción/on-premise)
* Integración en aplicaciones
* Pipeline CI/CD (opcional)

---

## 🖥️ Ejecución manual (on-premise)

El despliegue se realiza mediante un paquete que incluye:

* Flyway portable
* Java portable
* Scripts SQL
* Archivos de configuración

### ▶️ Pasos:

1. Realizar backup de la base de datos
2. Ejecutar:

```
run-migration.bat
```

3. Verificar resultado

---

## 🧾 Control de versiones

Este repositorio utiliza **tags de Git** para marcar versiones estables de la base de datos.

### 📌 Convención:

```
db-vX.X.X
```

Ejemplo:

```
db-v1.0.0
db-v1.1.0
```

---

## 🔗 Relación con aplicaciones

La base de datos es independiente de las APIs.

Cada versión del sistema define qué versión de base de datos requiere.

### 📊 Version Matrix

| App Version | DB Tag    | Scripts   |
| ----------- | --------- | --------- |
| v1.0.0      | db-v1.0.0 | V001–V003 |
| v1.1.0      | db-v1.1.0 | V001–V005 |
| v1.2.0      | db-v1.2.0 | V001–V007 |

---

## ⚠️ Buenas prácticas

* Ejecutar siempre migraciones antes de actualizar aplicaciones
* Mantener compatibilidad hacia atrás en cambios de BD
* Evitar cambios destructivos inmediatos
* Documentar cambios en cada versión

---

## 🔐 Seguridad

* No incluir credenciales sensibles en el repositorio
* Usar variables de entorno o archivos externos para configuración

---

## 🧪 Entornos

* DEV
* QA
* PROD

Las migraciones son las mismas para todos los entornos.

---

## 📌 Recomendaciones

* Usar numeración con ceros (`V001`, `V002`)
* Mantener scripts pequeños y específicos
* Separar estructura y datos masivos (ej: ubigeo)
* Automatizar despliegues cuando sea posible

---

## 👨‍💻 Autor

Proyecto desarrollado como parte de la arquitectura del sistema iTimeControl.

---
