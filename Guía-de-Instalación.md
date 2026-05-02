# 🛠️ Guía de Instalación – Edna Moda Workshop

Esta guía explica cómo instalar y ejecutar el proyecto en tu entorno local.

---

## 📋 Requisitos previos

- **Java 17** o superior  
- **MySQL 8**  
- **Eclipse / IntelliJ**  
- **Git**  
- Conexión a Internet

---

## 📥 Instalación paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/hecsol94-oss/RHGR-BUILD-Proyecto-integrador.git
```

### 2. Configurar la base de datos

* Abre MySQL Workbench.

* Crea una base de datos llamada:

```bash
CREATE DATABASE edna_moda;
```

* Importa el archivo SQL incluido en /codigo/.

### 3. Configurar variables de entorno

* Crea un archivo .env con:

```bash
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASS=tu_contraseña
DB_NAME=edna_moda
```

### 4. Importar el proyecto en Eclipse/IntelliJ

* Archivo → Importar → Proyecto Maven/Java existente

* Espera a que se descarguen las dependencias

### 5. Ejecutar la aplicación

* Ejecuta la clase principal:

```bash
src/main/java/Main.java
````

* Si todo está correcto, verás la pantalla de inicio.