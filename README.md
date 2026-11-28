<h1 align="center"> 🌐 Portafolio – David Mondaca</h1>

<p align="center">
  <img src="./public/gifs/hide-cat.gif" width="200"/>
</p>

Bienvenido a mi portafolio web. Aquí reúno mis proyectos, mi stack tecnológico y mis medios de contacto, con un enfoque en diseño limpio, responsive y buenas prácticas.

## 🧑‍💻 Sobre mí
Soy desarrollador Fullstack, Técnico de Nivel Superior en Programación y Análisis de Sistemas. Me enfoco en construir productos completos, de punta a punta: desde el modelo de datos y la lógica de negocio hasta la experiencia de usuario.

## ⭐ Proyectos destacados
- **Atelier Book** – SaaS multi-tenant de reservas y gestión para salones de belleza, estudios de tatuaje y profesionales independientes: reservas online, anticipos y reembolsos con Flow, reportes financieros, avisos por correo y asistente de reservas con IA.
  👉 [atelierbook.cl](https://atelierbook.cl)
- **Mind Flow** – Aplicación full stack de productividad con tablero Kanban (drag & drop) y autenticación con JWT.
  👉 [Demo](https://capturador-de-ideas.vercel.app/) · [Repositorio](https://github.com/David-HxH/capturador-de-ideas)

## 🎯 Objetivo del proyecto
Una landing page moderna que funcione como presentación personal, mostrando:
- Información sobre mí
- Proyectos destacados
- Stack tecnológico
- Formulario y medios de contacto

## 🚀 Tecnologías utilizadas en este portafolio
- **HTML5 / CSS3 / JavaScript**
- **Tailwind CSS**
- **Handlebars (hbs)** – renderizado del lado del servidor con partials
- **Node.js + Express**
- **PostgreSQL + Sequelize**
- **Material Symbols y Font Awesome** (íconos)
- **Git & GitHub**
- **Vercel** (despliegue)

## 🛠️ Funcionalidades principales
- **Diseño responsive**: se adapta a distintos tamaños de pantalla.
- **Contenido centralizado**: los datos (hero, sobre mí, proyectos, stack y contacto) se definen en un solo lugar (`src/routes/views.routes.js`) y se renderizan con partials de Handlebars.
- **Animaciones al hacer scroll**: las secciones aparecen con efecto reveal usando `IntersectionObserver`.
- **Descarga de CV** en PDF.
- **Formulario de contacto**.

## 📂 Estructura
```
├── app.js                  # Punto de entrada: conexión a la DB y arranque del servidor
├── server.js               # Configuración de Express y Handlebars
├── config/db.js            # Conexión a PostgreSQL con Sequelize
├── public/                 # Archivos estáticos (imágenes, CSS, CV)
└── src/
    ├── models/             # Modelos de Sequelize
    ├── routes/             # Rutas y datos del portafolio
    └── views/              # Layout, vista principal y partials (.hbs)
```

## 🔗 Demo en línea
👉 **https://portafolio-david-mondaca.vercel.app/**

## 📸 Vista previa
![Captura](public/images/web-portafolio.png)

## ⚙️ Cómo ejecutarlo localmente
1. Clona el repositorio:
```bash
git clone https://github.com/David-HxH/portafolio-example.git
cd portafolio-example
```
2. Instala las dependencias:
```bash
pnpm install
```
3. Crea un archivo `.env` en la raíz:
```env
DB_URI=postgres://usuario:contraseña@localhost:5432/nombre_db
PORT=4000
```
4. Inicia el servidor en modo desarrollo:
```bash
pnpm dev
```
Luego abre `http://localhost:4000`.

## 📬 Contacto
- **Email:** [David Mondaca](mailto:David_ems@live.cl)
- **LinkedIn:** [David Mondaca](https://www.linkedin.com/in/davidmondacasaavedra/)
- **Instagram:** [@david_ems.88](https://www.instagram.com/david_ems.88/)
