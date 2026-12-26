# Django CoderHouse

Ejercicios del curso de Django de CoderHouse (2022). Cada carpeta es un proyecto independiente:

- `IMC/`: calculadora de índice de masa corporal (app `AppCoder`).
- `Proyecto1/`: CRUD básico con vistas basadas en clases.
- `ProyectoBootstrap/`: app con formularios y estilos de Bootstrap.
- `ProyectoCoder/`: autenticación de usuarios (login, registro).

Para correr uno de ellos:

```bash
cd IMC            # o la carpeta del proyecto que quieras
python -m venv .venv
source .venv/bin/activate
pip install django
export DJANGO_SECRET_KEY='<una-clave-larga-y-aleatoria>'
python manage.py migrate
python manage.py runserver
```

La `SECRET_KEY` se lee de la variable de entorno `DJANGO_SECRET_KEY`. Las bases SQLite locales ya no están en el repositorio: `migrate` crea una nueva.
Son proyectos de práctica con `DEBUG = True`. No los uses en producción.
