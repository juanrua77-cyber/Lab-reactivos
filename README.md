# ⚗️ LabReactivos — Laboratorio de Análisis Farmacológico
**Desarrollado por:** [Tu nombre]  
**Versión:** 1.0.0

---

## 🚀 Instalación en Vercel (5 minutos)

### Paso 1 — Crear cuenta en GitHub
1. Ve a **github.com** y crea una cuenta gratuita (si no tienes)
2. Haz clic en **"New repository"** (botón verde)
3. Nómbralo `lab-reactivos`
4. Marca **"Public"** → clic en **"Create repository"**

### Paso 2 — Subir los archivos
En la página de tu nuevo repositorio:
1. Haz clic en **"uploading an existing file"**
2. Arrastra TODOS los archivos de esta carpeta (manteniendo la estructura):
   ```
   lab-reactivos/
   ├── index.html
   ├── package.json
   ├── vite.config.js
   ├── vercel.json
   ├── public/
   │   ├── manifest.json
   │   └── icon.svg
   └── src/
       ├── main.jsx
       └── App.jsx
   ```
3. Haz clic en **"Commit changes"** (botón verde)

### Paso 3 — Conectar con Vercel
1. Ve a **vercel.com** → crea cuenta gratuita con tu cuenta de GitHub
2. Haz clic en **"Add New Project"**
3. Selecciona el repositorio `lab-reactivos`
4. Vercel detecta automáticamente que es Vite → haz clic en **"Deploy"**
5. ¡En 2 minutos tendrás tu URL! Ejemplo: `lab-reactivos.vercel.app`

### Paso 4 — Instalar en el celular
**Android (Chrome):**
- Abre la URL en Chrome → menú ⋮ → "Agregar a pantalla de inicio"

**iPhone (Safari):**
- Abre la URL en Safari → botón compartir 🔗 → "Agregar a inicio"

---

## 📊 Cómo usar la app

### Importar tu base de datos Excel
El Excel debe tener estas columnas (nombres exactos):
| Columna | Descripción |
|---------|-------------|
| Nombre | Nombre completo del reactivo |
| Lote | Número de lote |
| N CAS | Número CAS |
| Fecha Vencimiento | Fecha (YYYY-MM-DD o DD/MM/YYYY) |
| Estado | "En uso" o "Stock" |
| Cantidad | Cantidad numérica |
| Unidad | L, mL, g, kg, etc. |
| Fabricante | Nombre del fabricante |
| Clasificacion | Códigos H separados por coma (H225,H302) |
| Ubicacion | Gabinete o zona de almacenamiento |
| Categoria | Tipo de reactivo |
| Pureza | Pureza o concentración |
| Legislacion | Marco legal aplicable |

### Escáner de etiquetas
- Usa la cámara del celular para fotografiar cualquier etiqueta
- La IA extrae automáticamente todos los datos
- Compara contra tu base de datos
- Evalúa conformidad con Decreto 1496/2018

### Auditoría
- Marca cada criterio como Cumple / No Cumple / N/A
- Agrega observaciones y evidencias
- Exporta el informe completo en texto

---

## 🔒 Privacidad
- Todos los datos se guardan **localmente en tu dispositivo**
- Ningún reactivo sale de tu red
- El análisis de etiquetas usa la API de Claude (Anthropic)

---

*© 2025 Laboratorio de Análisis Farmacológico*
