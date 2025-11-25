# Django ORM y SQL Avanzado

Este proyecto es un ejercicio práctico diseñado para explorar a fondo la interacción entre Django y bases de datos relacionales (MySQL). Abarca desde el uso básico del ORM hasta técnicas avanzadas de optimización y ejecución de SQL crudo.

## 🚀 Contenido del Proyecto

El proyecto contiene la aplicación `productos` y scripts de prueba ejecutados en la *Django Shell* que demuestran:

*   **ORM Básico:** Creación de modelos y recuperación de registros (`.all()`).
*   **Filtrado:** Uso de `filter` con lookups (`__gt`, `__startswith`).
*   **SQL Crudo:** Ejecución de consultas seguras con `.raw()` y uso de parámetros para evitar inyecciones SQL.
*   **Optimización:**
    *   Uso de **Índices** (`db_index=True`) para acelerar búsquedas.
    *   Carga diferida de campos con `.defer()`.
*   **Cálculos en BD:** Uso de `annotate`, `F()` y `ExpressionWrapper` para campos calculados.
*   **Cursores:** Manipulación directa de la base de datos (SELECT y UPDATE masivos) usando `connection.cursor()`.
*   **Stored Procedures:** Creación e invocación de procedimientos almacenados en MySQL desde Django.

## 🛠️ Requisitos

*   Python 3.x
*   Django
*   mysqlclient
*   Servidor MySQL activo

## ⚙️ Instalación y Ejecución

1.  **Clonar el repositorio:**
    ```bash
    git clone <url-del-repositorio>
    ```

2.  **Instalar dependencias:**
    ```bash
    pip install django mysqlclient
    ```

3.  **Configurar Base de Datos:**
    Asegurar que las credenciales en `settings.py` coincidan con tu instancia local de MySQL.

4.  **Migraciones:**
    ```bash
    python manage.py migrate
    ```

5.  **Pruebas:**
    Para probar los ejercicios, utilizar la consola interactiva:
    ```bash
    python manage.py shell
    ```