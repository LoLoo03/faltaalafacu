# Scripts de Ejecución

## Backend Django

### 1. Activar entorno virtual
```bash
.\venv\Scripts\Activate.ps1
```

### 2. Ejecutar migraciones
```bash
python manage.py migrate
```

### 3. Crear superuser (administrador)
```bash
python manage.py createsuperuser
```

### 4. Ejecutar servidor de desarrollo
```bash
python manage.py runserver
```

El servidor estará disponible en: `http://localhost:8000`
Admin en: `http://localhost:8000/admin/`

### 5. Coleccionar archivos estáticos (para producción)
```bash
python manage.py collectstatic
```

## Docker Compose (PostgreSQL + Redis)

Para levantar PostgreSQL y Redis usando Docker:

```bash
# Dentro de la carpeta raíz del proyecto
docker-compose up -d

# Ver logs
docker-compose logs -f

# Detener servicios
docker-compose down
```

## Frontend React

```bash
cd frontend
npm install
npm run dev
```

El frontend estará disponible en: `http://localhost:5173`

## Producción

### Instalar dependencias adicionales
```bash
pip install gunicorn whitenoise
```

### Ejecutar con Gunicorn
```bash
gunicorn config.wsgi:application --bind 0.0.0.0:8000
```

### Ejecutar Celery (si necesitas tareas async)
```bash
celery -A config worker -l info
```
