ONLINESTORE — CÓMO EJECUTAR EL PROYECTO

REQUISITOS
- Python 3.10 o superior
- pip (gestor de paquetes de Python)
- (Opcional) virtualenv o venv para aislar dependencias

INSTALACIÓN Y EJECUCIÓN (PASO A PASO)
1) Ir a la carpeta del proyecto (donde está manage.py).
2) (Opcional) Crear y activar entorno virtual:
   - Linux/Mac:
       python -m venv venv
       source venv/bin/activate
   - Windows (PowerShell):
       python -m venv venv
       .\venv\Scripts\Activate.ps1
3) Instalar dependencias:
       pip install -r requirements.txt
   Si no tienes requirements.txt, instala al menos Django:
       pip install "Django>=5,<6"
   (Si usas Python 3.13, usa Django 5.1+):
       pip install "Django>=5.1,<6"

4) Aplicar migraciones (crear/actualizar la base de datos):
       python manage.py makemigrations
       python manage.py migrate

5) Crear la carpeta para archivos subidos (necesaria para imágenes):
       mkdir media

6) Ejecutar el servidor de desarrollo:
       python manage.py runserver

ACCESO EN EL NAVEGADOR
- Inicio:              http://127.0.0.1:8000/
- Subida con DI:       http://127.0.0.1:8000/image/
- Subida sin DI:       http://127.0.0.1:8000/imagenotdi/
- Carrito (sesiones):  http://127.0.0.1:8000/cart/

NOTAS ÚTILES
- Asegúrate de que la app "pages" esté en INSTALLED_APPS (onlinestore/settings.py).
- Con DEBUG=True (por defecto), Django sirve /media/ en desarrollo.
- Si ves el error "OperationalError: no such table: ...", repite el paso de migraciones:
      python manage.py makemigrations
      python manage.py migrate
