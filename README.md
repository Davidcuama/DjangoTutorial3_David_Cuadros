ONLINESTORE — GUÍA RÁPIDA PARA EJECUTAR

REQUISITOS
- Python 3.10 o superior
- pip (gestor de paquetes)
- (Opcional) entorno virtual con venv

PASOS (COPIA Y PEGA EN TU CONSOLA)

1) Ubícate en la carpeta del proyecto (donde está manage.py).
   Ejemplo:
     cd onlinestore_project

2) (Opcional) Crear y activar entorno virtual
   - Linux/Mac:
       python -m venv venv
       source venv/bin/activate
   - Windows (PowerShell):
       python -m venv venv
       .\venv\Scripts\Activate.ps1

3) Instalar dependencias
       pip install -r requirements.txt
   Si no existe requirements.txt, instala al menos Django:
       pip install "Django>=5,<6"
   (Si usas Python 3.13, usa Django 5.1+):
       pip install "Django>=5.1,<6"

4) Preparar la base de datos (migraciones)
       python manage.py makemigrations
       python manage.py migrate

5) Crear carpeta para archivos subidos
       mkdir media

6) INICIAR EL PROGRAMA (servidor de desarrollo)
       python manage.py runserver
   Alternativas:
       python manage.py runserver 8001           (otro puerto)
       python manage.py runserver 0.0.0.0:8000   (acceso desde tu red)

7) ABRIR EN EL NAVEGADOR
   - Inicio:              http://127.0.0.1:8000/
   - Subida con DI:       http://127.0.0.1:8000/image/
   - Subida sin DI:       http://127.0.0.1:8000/imagenotdi/
   - Carrito (sesiones):  http://127.0.0.1:8000/cart/

CÓMO DETENER EL PROGRAMA
- En la terminal donde corre el servidor, presiona CTRL + C.

(Optativo) Panel de administración
       python manage.py createsuperuser
   Luego entra a:
       http://127.0.0.1:8000/admin/

TROUBLESHOOTING RÁPIDO
- Error "OperationalError: no such table: ..." → Repite migraciones:
       python manage.py makemigrations
       python manage.py migrate
- Si el puerto 8000 está en uso → usa otro:
       python manage.py runserver 8001
