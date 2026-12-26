# ConTech Mobile

Aplicación web progresiva (PWA) en Python con Streamlit para digitalizar la gestión de obras de construcción. Se puede instalar en el móvil como una app nativa.

Desarrollo de **Miguel Lucero** / **METGO3D SpA**.

![Python](https://img.shields.io/badge/Python-3.8+-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Latest-red)
![License](https://img.shields.io/badge/License-MIT-blue)

## Características principales

- Instalable en móviles (PWA)
- Roles diferenciados: Admin, Trabajador y Cliente
- Dashboards con métricas y gráficos
- Gestión de múltiples proyectos
- Gestión documental (planos y documentos)
- Control de calidad con inspecciones fotográficas
- Seguimiento de presupuesto por proyecto
- Sistema de mejoras y sugerencias
- Persistencia local (JSON) con soporte opcional para Google Cloud

## Instalación rápida

### Opción 1: Ejecutar localmente

```bash
git clone https://github.com/miguellucero123/contech-mobile.git
cd contech-mobile

pip install -r requirements.txt

streamlit run construction_app.py
```

La app estará disponible en `http://localhost:8501`.

### Opción 2: Desplegar en Streamlit Cloud

1. Sube el código a GitHub
2. Ve a https://share.streamlit.io
3. Conecta el repositorio y despliega

Guía completa: [DEPLOY.md](DEPLOY.md)

## Instalar en el móvil

### Android (Chrome)

1. Abre la URL de la app en Chrome
2. Menú (⋮) → **Agregar a la pantalla principal**

### iOS (Safari)

1. Abre la URL de la app en Safari
2. Compartir → **Añadir a pantalla de inicio**

## Credenciales de prueba

| Rol | Usuario | Contraseña |
|-----|---------|------------|
| Jefe de obra | `jefe` | `admin123` |
| Trabajador | `obrero` | `obra123` |
| Cliente | `cliente` | `cliente123` |

## Funcionalidades por rol

### Jefe de obra (Admin)

- Dashboard ejecutivo con KPIs
- Gestión de múltiples proyectos
- Actividades, personal y presupuesto
- Hitos, mejoras e inspecciones
- Formularios de ingreso de datos

### Trabajador

- Dashboard personal
- Registro de entrada/salida
- Resumen semanal de horas
- Tareas asignadas
- Reporte de incidentes con foto
- Notificaciones

### Cliente

- Avance del proyecto
- Actividades e hitos
- Galería de fotos
- Mejoras implementadas
- Solicitudes y cambios

## Stack tecnológico

- **Frontend/Backend**: Python 3.8+ con Streamlit
- **Base de datos**: JSON local (soporte opcional para Firestore)
- **Almacenamiento**: sistema de archivos local (soporte opcional para Cloud Storage)
- **PWA**: instalable en móviles
- **Despliegue**: Streamlit Cloud, Railway, Render u otro servidor

## Estructura del proyecto

```
contech-mobile/
├── construction_app.py      # Aplicación principal
├── logogyh.jpeg             # Logo de la aplicación
├── requirements.txt         # Dependencias
├── manifest.json            # Configuración PWA
├── service-worker.js        # Service Worker (offline)
├── .streamlit/
│   ├── config.toml
│   └── static/
├── data/
│   └── database.json        # Base de datos local (se crea al ejecutar)
├── uploads/
│   ├── docs/
│   └── photos/
├── DEPLOY.md
├── LICENSE
└── README.md
```

## Configuración

### Variables de entorno

```bash
export STREAMLIT_ENV=production
```

### Google Cloud Platform (opcional)

1. Crea un proyecto en Google Cloud
2. Habilita Firestore y Cloud Storage
3. Crea una cuenta de servicio
4. Agrega las credenciales en `.streamlit/secrets.toml` o en Streamlit Cloud Secrets

## Base de datos

La aplicación usa `data/database.json` (se crea automáticamente). Cada proyecto mantiene sus datos por separado:

- Proyectos
- Actividades
- Personal
- Presupuesto
- Hitos
- Mejoras
- Alertas

## Despliegue

### Streamlit Cloud

1. Sube el código a GitHub
2. Ve a https://share.streamlit.io
3. Conecta el repositorio y despliega

### Otros servicios

- [Railway](https://railway.app)
- [Render](https://render.com)

Detalle: [DEPLOY.md](DEPLOY.md)

## Solución de problemas

### La app no se instala en el móvil

- Usa HTTPS (no HTTP)
- Comprueba que `manifest.json` sea accesible
- Revisa la consola del navegador

### Service Worker no funciona

- Verifica la ruta del archivo
- Revisa la consola del navegador
- Confirma que el servidor sirva archivos estáticos

### La app no carga

- Confirma las dependencias en `requirements.txt`
- Revisa los logs del servidor
- Verifica el puerto configurado

## Licencia

MIT License. Copyright (c) 2026 Miguel Lucero. Ver [LICENSE](LICENSE).

## Contribuciones

1. Haz fork del proyecto
2. Crea una rama (`git checkout -b feature/nombre`)
3. Commit y push
4. Abre un Pull Request

## Soporte

- Documentación de Streamlit: https://docs.streamlit.io
- Streamlit Cloud: https://docs.streamlit.io/streamlit-community-cloud
- Bugs: abre un issue en GitHub

---

**ConTech Mobile** — Miguel Lucero / METGO3D SpA
