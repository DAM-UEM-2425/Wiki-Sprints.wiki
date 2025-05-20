
# 📘 Manual de Usuario – Aplicación de Gestión de Incidencias

## 🧾 Índice

1. [Introducción](#introducción)  
2. [Requisitos del sistema](#requisitos-del-sistema)  
3. [Instalación](#instalación)  
4. [Ejecución del programa](#ejecución-del-programa)  
5. [Funciones principales](#funciones-principales)  
6. [Preguntas frecuentes (FAQ)](#preguntas-frecuentes-faq)  
7. [Créditos](#créditos)

---

## Introducción

Esta aplicación permite a estudiantes, profesores y personal de la Universidad Europea **reportar, visualizar y gestionar incidencias** dentro del campus. Está diseñada como una red social interna, donde los usuarios pueden publicar incidencias, ver actualizaciones, comentar y cambiar el estado de resolución.

---

## Requisitos del sistema

- **Java JDK 17** o superior  
- **IntelliJ IDEA** (Community o Ultimate Edition)  
- **MySQL Server** o una base de datos compatible  
- Sistema operativo: Windows 10/11, Linux o macOS  
- Conexión a Internet (si la base de datos está alojada de forma remota)

---

## Instalación

1. Clona el repositorio:
   ```bash
   git clone https://github.com/usuario/repositorio-incidencias.git
   ```

2. Abre IntelliJ IDEA y selecciona **"Open"** para abrir la carpeta del proyecto.

3. Configura el SDK:  
   Ve a `File > Project Structure > Project SDK` y selecciona **Java 17**.

4. Configura la base de datos en el archivo `DBConnection.java` con tus credenciales:
   ```java
   String url = "jdbc:mysql://localhost:3306/nombre_base_datos";
   String user = "usuario";
   String password = "contraseña";
   ```

5. Verifica que todas las dependencias están correctamente importadas. Puedes usar Maven o simplemente añadir los `.jar` necesarios al classpath si es un proyecto simple.

---

## Ejecución del programa

1. Una vez abierto el proyecto en IntelliJ, busca la clase `Main.java` (o el archivo que contiene el método `main`).

2. Haz clic derecho y selecciona **"Run 'Main'"** para ejecutar la aplicación.

3. Se abrirá la interfaz gráfica principal de la aplicación.

---

## Funciones principales

### 🔐 Inicio de sesión
- Cada usuario debe ingresar sus credenciales (correo y contraseña) para acceder.

### 🆕 Publicar incidencia
- Desde la pantalla principal, pulsa **"Nueva Incidencia"**.
- Rellena el formulario con título, descripción, ubicación, etc.
- Haz clic en **"Publicar"**.

### 🔍 Ver incidencias
- Todas las incidencias publicadas se muestran en la pantalla principal.
- Se puede filtrar por estado, prioridad o fecha.

### ✅ Actualizar estado
- Los usuarios autorizados pueden cambiar el estado de una incidencia (pendiente, en proceso, resuelta).

---

## Preguntas frecuentes (FAQ)

**❓ No se conecta a la base de datos**  
- Verifica que MySQL esté activo y que los datos en `DBConnection.java` sean correctos.

**❓ ¿Puedo usar otro gestor de base de datos?**  
- Sí, pero deberás cambiar la URL de conexión y asegurarte de que el driver JDBC correspondiente esté en el classpath.

**❓ ¿Qué hago si no abre la interfaz?**  
- Verifica que el método `main` esté correctamente definido y que las dependencias de Swing/JavaFX estén activas (según cómo se haya construido la interfaz).

---

## Créditos

Proyecto desarrollado por estudiantes de la Universidad Europea:

- 👤 Gonzalo Carrasco
- 👤 Pablo Recio
- 👤 Eduardo Garrido
- 👤 Gonzalo Velasco 

