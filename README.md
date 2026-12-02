# 📋 Plataforma de Procesos Transversales — Grupo IMEMSA

Sistema configurable para la creación, gestión y seguimiento de procesos transversales del Grupo IMEMSA.

## 🏗️ Arquitectura

| Componente | Tecnología |
|------------|------------|
| Frontend | Streamlit |
| Backend | Google Sheets (gspread) |
| Archivos | Cloudinary |
| Notificaciones | Gmail SMTP |
| Deploy | Streamlit Cloud |

## 📁 Estructura del Proyecto

```
imemsa-procesos/
├── app.py                  # Aplicación principal
├── config.py               # Constantes y configuración
├── sheets_manager.py       # Operaciones con Google Sheets
├── notifications.py        # Motor de notificaciones por correo
├── styles.py               # CSS personalizado y componentes visuales
├── requirements.txt        # Dependencias Python
├── secrets_template.toml   # Plantilla de secrets
└── .streamlit/
    └── config.toml         # Configuración de Streamlit
```


## 👥 Roles

| Rol | Permisos |
|-----|----------|
| **Admin** | Acceso total, inicializar BD, gestionar usuarios |
| **PM** | Generar autorizaciones, dashboard global, ver todos los procesos |
| **Gerente** | Crear plantillas, lanzar instancias, ver sus procesos |
| **Responsable** | Ver y completar sus tareas, subir evidencias |

## 📋 Flujo de Uso

1. **PM** genera un número de confirmación para el gerente
2. **Gerente** sube su Excel con las actividades del proceso
3. El sistema crea la plantilla y registra nuevos usuarios automáticamente
4. **Gerente** lanza una instancia desde la plantilla
5. **Responsables** reciben notificaciones y completan sus tareas
6. El sistema avanza secuencialmente y notifica en cada paso

## 🔧 Dominios Permitidos

- @imemsa.com.mx
- @equipodelmar.com.mx
- @imeembarcaciones.com.mx
- @equiposeamex.com.mx
