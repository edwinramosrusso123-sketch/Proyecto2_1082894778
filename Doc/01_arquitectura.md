# 🏗️ NoteFlow — Plan de Arquitectura

> **Versión:** 1.0 | **Fecha:** 2026-04-23 | **Estado:** Planificación

---

## 1. Visión General

NoteFlow es una aplicación web para crear, editar, organizar y buscar notas rápidas en la nube. Su arquitectura sigue el patrón **cliente-servidor desacoplado**, con un frontend en React y un backend como servicio (BaaS) usando **Supabase**.

```
┌─────────────────────────────────────────────────────┐
│                   USUARIO (Browser)                 │
│                                                     │
│   ┌──────────────────────────────────────────────┐  │
│   │          Frontend — React + Vite             │  │
│   │  Componentes UI │ Estado Global │ Router     │  │
│   └────────────────────┬─────────────────────────┘  │
│                        │ HTTPS / REST                │
└────────────────────────┼────────────────────────────┘
                         ▼
          ┌──────────────────────────┐
          │   Supabase (BaaS)        │
          │  ┌────────────────────┐  │
          │  │  Auth (JWT)        │  │
          │  ├────────────────────┤  │
          │  │  PostgreSQL DB     │  │
          │  ├────────────────────┤  │
          │  │  REST API Auto     │  │
          │  └────────────────────┘  │
          └──────────────────────────┘
                         │
          ┌──────────────────────────┐
          │   Vercel (Deploy)        │
          │   CDN + SSL automático   │
          └──────────────────────────┘
```

---

## 2. Stack Tecnológico

| Capa | Tecnología | Razón |
|---|---|---|
| Frontend | React 18 + Vite | Rápido, componentes reutilizables |
| Estilos | TailwindCSS | Diseño rápido y responsivo |
| Backend/DB | Supabase | BaaS gratis, PostgreSQL + Auth incluido |
| Autenticación | Supabase Auth | Email/Password, sin código backend |
| Deploy | Vercel | Gratis, CI/CD automático desde GitHub |
| Control de versiones | GitHub | Repositorio del proyecto |

---

## 3. Estructura de Carpetas

```
noteflow/
├── public/
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── NoteCard.jsx          # Tarjeta individual de nota
│   │   ├── NoteEditor.jsx        # Editor de crear/editar nota
│   │   ├── SearchBar.jsx         # Barra de búsqueda
│   │   ├── CategoryFilter.jsx    # Filtros por categoría
│   │   └── Navbar.jsx            # Barra de navegación
│   ├── pages/
│   │   ├── Home.jsx              # Vista principal con lista de notas
│   │   ├── Login.jsx             # Autenticación
│   │   └── Register.jsx          # Registro de usuario
│   ├── hooks/
│   │   └── useNotes.js           # Hook personalizado para CRUD de notas
│   ├── lib/
│   │   └── supabaseClient.js     # Configuración de Supabase
│   ├── App.jsx
│   └── main.jsx
├── .env.local                    # Variables de entorno (NO subir a GitHub)
├── package.json
└── vite.config.js
```

---

## 4. Modelo de Base de Datos

### Tabla: `notes`

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | UUID (PK) | Identificador único |
| `user_id` | UUID (FK) | Referencia al usuario dueño |
| `title` | TEXT | Título de la nota |
| `content` | TEXT | Contenido de la nota |
| `category` | TEXT | Categoría (ej: trabajo, personal) |
| `created_at` | TIMESTAMP | Fecha de creación (auto) |
| `updated_at` | TIMESTAMP | Fecha de última edición |

### Tabla: `users` (manejada por Supabase Auth)

> Supabase crea y administra la tabla `auth.users` automáticamente.

---

## 5. Flujo de Autenticación

```
Usuario → Login/Register → Supabase Auth → JWT Token
         ↓
   Token almacenado en localStorage
         ↓
   Cada request lleva el token en header
         ↓
   Supabase valida y filtra datos por user_id (Row Level Security)
```

---

## 6. Seguridad (Row Level Security en Supabase)

```sql
-- Los usuarios solo pueden ver sus propias notas
CREATE POLICY "Users see own notes"
ON notes FOR SELECT
USING (auth.uid() = user_id);

-- Solo pueden insertar sus propias notas
CREATE POLICY "Users insert own notes"
ON notes FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

---

## 7. Decisiones de Arquitectura

| Decisión | Alternativa descartada | Razón |
|---|---|---|
| Supabase como BaaS | Node.js + Express propio | Menos código, auth incluida |
| React + Vite | Next.js | Simplicidad para MVP |
| Vercel para deploy | Netlify, Render | Integración nativa con GitHub |
| TailwindCSS | Bootstrap | Más flexible y moderno |

---

## ✅ Resumen de Fase — Arquitectura

- [x] Stack definido: React + Supabase + Vercel
- [x] Modelo de datos diseñado
- [x] Estructura de carpetas planificada
- [x] Seguridad con RLS definida
- [x] Flujo de autenticación mapeado

> **Próximo paso:** Ver `02_implementacion.md`
