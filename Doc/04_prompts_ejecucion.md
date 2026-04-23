# 🤖 NoteFlow — Prompts de Ejecución

> **Instrucciones:** Ejecuta cada prompt en orden con tu asistente de IA (Claude, ChatGPT, Copilot, etc.). Al terminar cada fase, el asistente generará un **resumen automático** que debes pegar en `03_estado_ejecucion.md`.

---

## Cómo usar este documento

1. Copia el prompt de la fase que corresponde
2. Pégalo en el chat con tu IA favorita
3. Ejecuta las instrucciones paso a paso
4. Al final de cada prompt hay una instrucción para generar el resumen
5. Pega ese resumen en `03_estado_ejecucion.md` en la sección correspondiente

---

## 🔵 PROMPT 1 — Setup Inicial del Proyecto

```
Estoy construyendo NoteFlow, una app web para tomar notas rápidas.
Stack: React 18 + Vite, TailwindCSS, Supabase, Vercel.

Ayúdame a hacer el setup inicial:

1. Muéstrame el comando exacto para crear el proyecto con Vite usando la plantilla React.
2. Dame la lista de dependencias a instalar (Supabase client, React Router, Tailwind).
3. Muéstrame la configuración completa de tailwind.config.js y el index.css con los @tailwind imports.
4. Muéstrame cómo crear el archivo src/lib/supabaseClient.js usando variables de entorno de Vite (import.meta.env).
5. Muéstrame cómo debe quedar el .gitignore incluyendo .env.local.

Al terminar, genera un resumen de esta fase con este formato exacto:
---RESUMEN FASE 1 (SETUP)---
✅ Qué se completó:
⚠️ Qué quedó pendiente:
🔗 Dependencias instaladas:
📁 Archivos creados:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 2 — Base de Datos en Supabase

```
Estoy configurando la base de datos de NoteFlow en Supabase.

Ayúdame con lo siguiente:

1. Dame el SQL completo para crear la tabla "notes" con estos campos:
   - id (UUID, primary key, autogenerado)
   - user_id (UUID, foreign key a auth.users)
   - title (TEXT, requerido)
   - content (TEXT, opcional)
   - category (TEXT, default 'general')
   - created_at (TIMESTAMP con timezone, auto)
   - updated_at (TIMESTAMP con timezone, auto)

2. Dame el SQL para habilitar Row Level Security (RLS) en la tabla notes.

3. Dame las políticas RLS para que cada usuario solo pueda ver, crear, editar y eliminar SUS PROPIAS notas.

4. Dame una función o trigger SQL para actualizar automáticamente updated_at cuando se edita un registro.

5. Dame un INSERT de ejemplo con datos de prueba para verificar que todo funciona.

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 2 (BASE DE DATOS)---
✅ Tablas creadas:
✅ Políticas RLS configuradas:
✅ Triggers activos:
⚠️ Pendientes o advertencias:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 3 — Lógica CRUD (Hook useNotes)

```
Estoy construyendo NoteFlow con React + Supabase.

Crea el hook personalizado completo "useNotes" en src/hooks/useNotes.js con:

1. Estado: notes (array), loading (boolean), error (string o null)
2. Función fetchNotes: obtiene todas las notas del usuario autenticado, ordenadas por updated_at descendente
3. Función createNote(title, content, category): inserta una nota nueva
4. Función updateNote(id, { title, content, category }): actualiza una nota existente y el campo updated_at
5. Función deleteNote(id): elimina una nota por su id
6. Función searchNotes(query): filtra notas por título o contenido (búsqueda local en el array)
7. El hook debe importar supabase desde '../lib/supabaseClient'
8. Incluye manejo de errores en todas las operaciones async

Usa la sintaxis moderna de React (hooks, async/await). No uses clases.

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 3 (CRUD / HOOK)---
✅ Funciones implementadas:
✅ Manejo de errores:
⚠️ Limitaciones o TODOs:
💡 Sugerencias de mejora futura:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 4 — Componentes de UI

```
Estoy construyendo NoteFlow con React 18 + TailwindCSS.

Crea estos componentes en la carpeta src/components/:

1. NoteCard.jsx
   - Props: note (objeto), onEdit (función), onDelete (función)
   - Muestra: título, preview del contenido (máx 3 líneas), categoría como badge de color, fecha de actualización
   - Botones: Editar y Eliminar con estilos apropiados
   - Diseño limpio con sombra suave, esquinas redondeadas

2. NoteEditor.jsx
   - Props: note (null para crear, objeto para editar), onSave (función), onCancel (función)
   - Campos: título (input), contenido (textarea), categoría (select con opciones: general, trabajo, estudio, personal)
   - Botones: Guardar y Cancelar
   - Si recibe una nota, pre-rellena los campos para editar

3. SearchBar.jsx
   - Props: onSearch (función que recibe el texto)
   - Input de búsqueda con ícono y estilo moderno
   - Actualiza en tiempo real con onChange

4. Navbar.jsx
   - Muestra el logo "NoteFlow" a la izquierda
   - Botón "Nueva Nota" a la derecha
   - Botón de cerrar sesión si hay usuario autenticado

Usa solo TailwindCSS para estilos, sin CSS externo.

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 4 (COMPONENTES UI)---
✅ Componentes creados:
✅ Props de cada componente:
⚠️ Componentes pendientes:
🎨 Notas de diseño:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 5 — Autenticación con Supabase

```
Agrego autenticación a NoteFlow usando Supabase Auth.

1. Crea src/pages/Login.jsx:
   - Formulario con email y password
   - Botón "Iniciar Sesión"
   - Link a la página de registro
   - Manejo de error si las credenciales son incorrectas
   - Usa supabase.auth.signInWithPassword()

2. Crea src/pages/Register.jsx:
   - Formulario con email y password
   - Botón "Crear cuenta"
   - Link a login
   - Usa supabase.auth.signUp()

3. Crea src/components/PrivateRoute.jsx:
   - Verifica si hay sesión activa con supabase.auth.getSession()
   - Si no hay sesión, redirige a /login
   - Si hay sesión, renderiza los children

4. Muéstrame cómo configurar React Router en App.jsx con:
   - Ruta pública: /login y /register
   - Ruta privada: / (home con notas)
   - Redirección por defecto a /

5. Muéstrame cómo escuchar cambios de sesión con supabase.auth.onAuthStateChange()

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 5 (AUTENTICACIÓN)---
✅ Páginas de auth creadas:
✅ Protección de rutas:
✅ Gestión de sesión:
⚠️ Consideraciones de seguridad:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 6 — Página Principal y Ensamblaje

```
Estoy ensamblando la página principal de NoteFlow.

Crea src/pages/Home.jsx que integre todos los componentes:

1. Importa y usa: useNotes, NoteCard, NoteEditor, SearchBar, CategoryFilter, Navbar
2. Estado local: showEditor (boolean), selectedNote (null o nota), searchQuery (string), activeCategory (string)
3. Lógica:
   - Al hacer click en "Nueva Nota" → showEditor = true, selectedNote = null
   - Al hacer click en "Editar" de una NoteCard → showEditor = true, selectedNote = esa nota
   - Al guardar en NoteEditor → llama createNote o updateNote según si hay selectedNote
   - La lista de notas se filtra por searchQuery y activeCategory en tiempo real
   - Al eliminar → llamar deleteNote con confirmación (window.confirm)
4. Layout:
   - Navbar arriba
   - SearchBar y CategoryFilter debajo del navbar
   - Grid de NoteCards (responsive: 1 col móvil, 2 col tablet, 3 col desktop)
   - Modal o panel lateral para el NoteEditor

Usa TailwindCSS. El diseño debe ser limpio y profesional.

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 6 (PÁGINA PRINCIPAL)---
✅ Funcionalidades integradas:
✅ Filtros activos:
✅ UX implementada:
⚠️ Mejoras sugeridas para v2:
---FIN RESUMEN---
```

---

## 🔵 PROMPT 7 — Deploy en Vercel

```
Voy a hacer el deploy de NoteFlow en Vercel.

Ayúdame paso a paso:

1. ¿Qué debo revisar antes del build? (variables de entorno, imports, errores comunes en React + Vite)
2. Muéstrame cómo ejecutar npm run build y qué output debo esperar
3. Explícame cómo conectar el repositorio de GitHub con Vercel (paso a paso)
4. ¿Qué variables de entorno debo agregar en el panel de Vercel y con qué nombres exactos?
5. ¿Cómo configuro un dominio personalizado si tengo uno? (opcional)
6. ¿Cómo verifico que el deploy fue exitoso y la app funciona en producción?
7. ¿Qué debo hacer si el deploy falla? (errores comunes y soluciones)

Al terminar, genera un resumen con este formato:
---RESUMEN FASE 7 (DEPLOY)---
✅ URL de producción:
✅ Variables de entorno en Vercel:
✅ Estado del deploy:
⚠️ Problemas encontrados y soluciones:
📋 Checklist post-deploy:
---FIN RESUMEN---
```

---

## 🔵 PROMPT BONUS — Mejoras Futuras (v2)

```
NoteFlow v1 está completo. Ahora quiero planear la versión 2.

Sugiere y explica cómo implementar estas mejoras para NoteFlow:

1. Modo oscuro con toggle (Tailwind dark mode)
2. Notas con formato enriquecido (bold, italic, listas) usando una librería ligera
3. Etiquetas/tags adicionales por nota (además de categorías)
4. Compartir una nota con un link público
5. Exportar notas a PDF o TXT
6. Notificaciones/recordatorios (Supabase Edge Functions)
7. Soporte offline con Service Workers o localStorage como caché

Para cada mejora indica:
- Dificultad estimada (Fácil / Media / Difícil)
- Librerías o herramientas necesarias
- Impacto en la experiencia del usuario

Al terminar, genera un resumen con este formato:
---RESUMEN BONUS (ROADMAP v2)---
🚀 Top 3 mejoras prioritarias:
💡 Mejora más impactante:
⏱️ Estimación total de tiempo para v2:
---FIN RESUMEN---
```

---

## 📋 Tracker de Prompts Ejecutados

Actualiza esta tabla a medida que avances:

| Prompt | Tema | Ejecutado | Resumen pegado en estado |
|---|---|---|---|
| 1 | Setup inicial | ⬜ | ⬜ |
| 2 | Base de datos | ⬜ | ⬜ |
| 3 | Hook CRUD | ⬜ | ⬜ |
| 4 | Componentes UI | ⬜ | ⬜ |
| 5 | Autenticación | ⬜ | ⬜ |
| 6 | Página principal | ⬜ | ⬜ |
| 7 | Deploy | ⬜ | ⬜ |
| Bonus | Roadmap v2 | ⬜ | ⬜ |

---

> 💡 **Tip:** Puedes ejecutar estos prompts directamente en Claude.ai. Cada prompt está diseñado para ser autónomo — no necesitas dar contexto adicional más allá de lo que ya está en el prompt.
