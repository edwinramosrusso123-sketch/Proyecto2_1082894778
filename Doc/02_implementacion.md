# ⚙️ NoteFlow — Plan de Implementación

> **Versión:** 1.0 | **Fase:** 2 de 4 | **Depende de:** `01_arquitectura.md`

---

## 1. Prerequisitos

Antes de comenzar, asegúrate de tener instalado:

- [ ] Node.js 18+ (`node --version`)
- [ ] npm o pnpm (`npm --version`)
- [ ] Git (`git --version`)
- [ ] Cuenta en [supabase.com](https://supabase.com) (gratis)
- [ ] Cuenta en [vercel.com](https://vercel.com) (gratis)
- [ ] Cuenta en [github.com](https://github.com)

---

## 2. Configuración del Proyecto

### Paso 1 — Crear proyecto React con Vite

```bash
npm create vite@latest noteflow -- --template react
cd noteflow
npm install
```

### Paso 2 — Instalar dependencias

```bash
npm install @supabase/supabase-js react-router-dom
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### Paso 3 — Configurar TailwindCSS

En `tailwind.config.js`:
```js
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: { extend: {} },
  plugins: [],
}
```

En `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## 3. Configuración de Supabase

### Paso 4 — Crear proyecto en Supabase

1. Ir a [supabase.com](https://supabase.com) → New Project
2. Guardar: `Project URL` y `anon public key`

### Paso 5 — Crear la tabla `notes`

En el SQL Editor de Supabase:

```sql
CREATE TABLE notes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content TEXT,
  category TEXT DEFAULT 'general',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Habilitar RLS
ALTER TABLE notes ENABLE ROW LEVEL SECURITY;

-- Políticas de seguridad
CREATE POLICY "Users manage own notes" ON notes
FOR ALL USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);
```

### Paso 6 — Variables de entorno

Crear `.env.local` en la raíz del proyecto:

```env
VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
VITE_SUPABASE_ANON_KEY=tu-anon-key-aqui
```

> ⚠️ Agregar `.env.local` al `.gitignore` para no exponer credenciales.

### Paso 7 — Cliente Supabase

Crear `src/lib/supabaseClient.js`:

```js
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseKey)
```

---

## 4. Implementación de Componentes

### Paso 8 — Hook de notas (`useNotes.js`)

```js
import { useState, useEffect } from 'react'
import { supabase } from '../lib/supabaseClient'

export function useNotes(userId) {
  const [notes, setNotes] = useState([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!userId) return
    fetchNotes()
  }, [userId])

  async function fetchNotes() {
    const { data } = await supabase
      .from('notes')
      .select('*')
      .order('updated_at', { ascending: false })
    setNotes(data || [])
    setLoading(false)
  }

  async function createNote(title, content, category) {
    const { data } = await supabase
      .from('notes')
      .insert([{ title, content, category, user_id: userId }])
      .select()
    setNotes(prev => [data[0], ...prev])
  }

  async function updateNote(id, updates) {
    const { data } = await supabase
      .from('notes')
      .update({ ...updates, updated_at: new Date() })
      .eq('id', id)
      .select()
    setNotes(prev => prev.map(n => n.id === id ? data[0] : n))
  }

  async function deleteNote(id) {
    await supabase.from('notes').delete().eq('id', id)
    setNotes(prev => prev.filter(n => n.id !== id))
  }

  return { notes, loading, createNote, updateNote, deleteNote, fetchNotes }
}
```

### Paso 9 — Componente NoteCard

```jsx
export function NoteCard({ note, onEdit, onDelete }) {
  return (
    <div className="bg-white rounded-xl shadow p-4 flex flex-col gap-2">
      <h3 className="font-bold text-lg">{note.title}</h3>
      <p className="text-gray-500 text-sm line-clamp-3">{note.content}</p>
      <span className="text-xs bg-blue-100 text-blue-600 rounded px-2 py-0.5 w-fit">
        {note.category}
      </span>
      <div className="flex gap-2 mt-2">
        <button onClick={() => onEdit(note)}
          className="text-sm text-blue-500 hover:underline">Editar</button>
        <button onClick={() => onDelete(note.id)}
          className="text-sm text-red-400 hover:underline">Eliminar</button>
      </div>
    </div>
  )
}
```

---

## 5. Deploy en Vercel

### Paso 10 — Subir a GitHub

```bash
git init
git add .
git commit -m "feat: initial NoteFlow setup"
git branch -M main
git remote add origin https://github.com/tu-usuario/noteflow.git
git push -u origin main
```

### Paso 11 — Conectar con Vercel

1. Ir a [vercel.com](https://vercel.com) → Import Project
2. Seleccionar el repo `noteflow`
3. Agregar las variables de entorno:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Click en **Deploy** → ¡Tu app estará en línea en ~2 minutos!

---

## 6. Cronograma Estimado

| Semana | Tareas |
|---|---|
| 1 | Setup del proyecto, Supabase, variables de entorno |
| 2 | CRUD de notas, hook useNotes, componentes básicos |
| 3 | Autenticación (login/register), protección de rutas |
| 4 | Búsqueda, categorías, diseño final con Tailwind |
| 5 | Deploy en Vercel, pruebas, correcciones |

---

## ✅ Resumen de Fase — Implementación

- [x] Proyecto Vite + React configurado
- [x] Supabase conectado con RLS
- [x] Variables de entorno definidas
- [x] Hook `useNotes` con CRUD completo
- [x] Componentes base creados
- [x] Deploy en Vercel configurado

> **Próximo paso:** Ver `03_estado_ejecucion.md`
