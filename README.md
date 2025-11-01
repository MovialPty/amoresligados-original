# Amores Ligados - Versión Original

Clon fiel del diseño original del sitio web **amoresligados.com** recuperado de Wayback Machine (snapshot de febrero 2025).

## 🎨 Características del Diseño Original

Este proyecto es una **réplica exacta** del diseño original que tenía el sitio web, con las siguientes características:

### Esquema de Colores
- **Fondo:** Negro/gris oscuro (#1a1a1a)
- **Texto:** Blanco/gris claro
- **Acentos:** Rojo (#c41e3a) y Rosa (#ff1493)
- **Botón CTA:** Verde (#28a745)

### Tipografía
- **Logo:** Dancing Script (cursiva)
- **Cuerpo:** Roboto

### Estructura
- Layout de una columna
- Diseño vertical largo (long scroll)
- Múltiples CTAs telefónicos
- Testimonios con capturas de WhatsApp
- Imágenes originales de velas y rituales

## 📦 Contenido

- **18 imágenes originales** descargadas del Wayback Machine
- **Contenido exacto** del sitio original
- **Estructura HTML** fiel al diseño WordPress original

## 🚀 Despliegue en Netlify

### Método 1: Netlify CLI (Recomendado)

```bash
# Instalar Netlify CLI
npm install -g netlify-cli

# Build del proyecto
npm install
npm run build

# Deploy
netlify deploy --prod --dir=dist
```

### Método 2: Arrastrar y soltar

1. Ejecutar: `npm install && npm run build`
2. Ir a https://app.netlify.com/drop
3. Arrastrar la carpeta `dist/`

### Método 3: Git + Netlify

1. Subir el proyecto a GitHub
2. Conectar el repositorio en Netlify
3. Build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`

## 🔧 Desarrollo Local

```bash
npm install
npm run dev
```

Abre [http://localhost:4321](http://localhost:4321)

## 📝 Notas

Este es el **diseño original fiel** recuperado de Wayback Machine. Para una versión moderna mejorada, consulta el proyecto `amoresligados-moderno`.

---

**Creado por:** MiniMax Agent  
**Fecha:** 1 de noviembre de 2025  
**Fuente:** Wayback Machine (snapshot feb 2025)
