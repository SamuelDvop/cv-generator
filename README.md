# CV Generator

Generador de hojas de vida (CV) en formato A4 con edicion en vivo, multiple versiones, plantillas, paletas de colores y analisis ATS.

## Caracteristicas

- Edicion en vivo con previsualizacion instantanea
- Multiples versiones del mismo CV (hasta 3)
- 4 plantillas: Clasico, Moderno, Minimalista, Creativo
- 20 paletas de colores
- 7 estilos de barra lateral (solido, gradiente, tarjeta, etc.)
- Correccion ortografica de tildes en espanol
- Deteccion de oraciones largas (>20 palabras)
- Modo oscuro para el CV y para el editor
- Analisis ATS (compatibilidad con sistemas de seguimiento)
- Modo entrevista con preguntas frecuentes
- Exportacion a PDF y PNG
- Impresion directa
- Arrastrar y soltar para reordenar secciones
- Modo "sin experiencia laboral"
- Compartir via enlace con datos codificados
- Compatible con dispositivos moviles

## Como usar

1. Abre `index.html` en tu navegador o despliega en Vercel
2. Completa los campos del formulario en el panel izquierdo
3. El CV se actualiza automaticamente en la vista previa
4. Usa las pestanas superiores para crear multiples versiones
5. Exporta a PDF o PNG con los botones inferiores

## Despliegue en Vercel

### Opcion 1: Cli de Vercel

```bash
npm install -g vercel
vercel login
cd ruta-del-proyecto
vercel --prod
```

### Opcion 2: Importar desde GitHub

1. Sube el repositorio a GitHub
2. Ve a https://vercel.com/new
3. Importa el repositorio
4. Vercel detectara automaticamente que es un proyecto estatico
5. Haz clic en "Deploy"

No requiere configuracion adicional. El proyecto es HTML/CSS/JS puro, sin frameworks ni build steps.

## Estructura

```
cv-generator/
  index.html   -- Aplicacion completa (HTML, CSS y JS en un solo archivo)
  README.md    -- Este archivo
```

## Tecnologias

- HTML5, CSS3, JavaScript vanilla
- html2pdf.js (exportacion PDF)
- html2canvas (exportacion PNG)
- SortableJS (drag & drop)
- LocalStorage (persistencia de datos)
