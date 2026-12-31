# 🧭 Ítaca · Script 2027

Aplicación web progresiva (PWA) diseñada para el seguimiento diario de hábitos durante 2027, con persistencia en la nube, autenticación privada y operación sin costo de servidor.

🔗 **Acceso a la app:** [https://andresj5.github.io/Itaca-2027/](https://andresj5.github.io/Itaca-2027/)

---

## 🛠️ Arquitectura y Stack

* **Frontend:** Monolito en HTML5, CSS3 y JavaScript puro (`index.html`), configurado como PWA (`manifest.json`, `icon.svg`).
* **Backend y Base de Datos:** Supabase (Authentication + PostgreSQL con Row Level Security habilitado para el rol `authenticated`).
* **Despliegue:** GitHub Pages (rama `main`).
* **Mantenimiento automático:** GitHub Actions (`.github/workflows/keep-alive.yml`) ejecuta un *ping* cada 4 días a las 12:00 UTC para evitar que el plan gratuito de Supabase pause la base de datos por inactividad.

---

## 📱 Manual de Uso

### 1. Instalación como App (Móvil / Tablet / PC)
1. Abre la URL de la aplicación en Chrome o tu navegador principal.
2. Abre el menú del navegador (`⋮`) y selecciona **"Agregar a la pantalla principal"** o **"Instalar aplicación"**.
3. Inicia sesión con tu correo y contraseña registrados en Supabase.

### 2. Gestión diaria de hábitos
* **Registro diario:** Marca cada hábito completado del día. Los cambios se sincronizan automáticamente con PostgreSQL en tiempo real.
* **Hábitos base 2027:**
  * **Movimiento:** Soporta niveles **MVP** (mínimo viable diario) y **Full** (sesión completa).
  * **Lectura:** Seguimiento de hábito diario de lectura.
* **Multi-dispositivo:** Puedes marcar hábitos desde el celular, la tablet o el PC; al recargar, el estado se sincroniza desde la nube.

---

## ⚙️ Estructura del Repositorio

```text
Itaca-2027/
├── .github/
│   └── workflows/
│       └── keep-alive.yml   # Cron cada 4 días para mantener activo Supabase
├── icon.svg                 # Ícono vectorial de la PWA
├── index.html               # Aplicación completa (UI, lógica y conexión Supabase)
├── manifest.json            # Configuración de instalación PWA
└── README.md                # Documentación y manual de uso
