# RE:ACTIVA Intranet — versión 2.2

Prototipo local de aprendizaje y bienestar digital con cuentas separadas, retos gamificados, historial de privacidad y extensión para Opera GX.

## 1. Requisitos e inicio
- Node.js 18 o superior.
- Opera GX.
- Para esta versión, web, API y extensión deben ejecutarse en la misma computadora.

En CMD, dentro de `reactiva_intranet`:

```cmd
npm install
npm run dev
```

Abre `http://127.0.0.1:5173`.

`npm run dev` inicia la web (Vite) y la API local (puerto 4174).

## 2. Cuenta demostrativa
La primera vez que se inicia el servidor se crea una cuenta de demostración, si el DNI no existe:

- DNI: `10874293`
- Contraseña: `jesuita78`
- Nombre mostrado: `Cuenta demostrativa`

La cuenta incluye medallas, ejercicios, rutas interactivas, días de uso de IA y alertas de privacidad simuladas. Los ejemplos de nombres y archivos son completamente ficticios:
- Nombres: `Alex Ejemplo`, `Andrea Demo`.
- Archivos: `DNI_DEMO_00000000.pdf`, `Nomina_DEMO_sin_datos_reales.xlsx`, `Contrato_DEMO_sin_datos_reales.pdf`, `Historia_Clinica_SIMULADA.pdf`.

**Estos ejemplos no representan personas, documentos ni incidentes reales.** Se muestran con la etiqueta `SIMULADO` en la intranet y en el reporte PDF.

La migración de la cuenta demostrativa es idempotente: al reiniciar el servidor, agrega los ejemplos que falten sin reemplazar el historial existente. Si ya existe una cuenta no demostrativa con ese DNI, el servidor no la modifica.

No uses estas credenciales en producción ni las publiques.

## 3. Instalar o actualizar la extensión en Opera GX
1. Abre `opera://extensions`.
2. Activa «Modo de desarrollador».
3. Elimina o desactiva la versión anterior de RE:ACTIVA.
4. Pulsa «Cargar descomprimida».
5. Selecciona la carpeta `extension` de esta versión.
6. Inicia sesión con la misma cuenta que utilizas en la intranet.

La extensión registra tiempo de pestaña visible y enfocada en ChatGPT, Gemini, Claude, Grok, Copilot, Perplexity y DeepSeek.

## 4. Reto de enfoque configurable
En el popup de la extensión puedes seleccionar:
- 10 segundos
- 5 minutos
- 10 minutos
- 15 minutos
- 30 minutos
- 45 minutos
- 60 minutos

Al cumplirse el intervalo, aparece una tarjeta sobre la pestaña con una pregunta sencilla de cuatro opciones relacionada con una empresa de videojuegos. Después de responder, explica la respuesta y sugiere respirar con calma, relajar los hombros y pensar por cuenta propia. El aviso se presenta como un reto de enfoque breve, no como una rutina de ejercicio.

## 5. Academia gamificada
La sección «Aprende jugando» incluye microlecciones en tarjetas tipo diapositiva y un cuestionario de cuatro alternativas por ruta:
- Organización y priorización.
- Objetivos SMART.
- Comunicación en equipo.
- Mejora continua con PDCA.
- Pensamiento crítico y evaluación de fuentes.

Cada ruta tiene ejemplos, una idea clave, progreso visual, retroalimentación y 30 XP al completarla. El avance se guarda en la cuenta del usuario. También se mantiene la sección de retos de análisis escrito.

## 6. Historial de privacidad y reporte PDF
La extensión realiza detección local de patrones que podrían indicar:
- DNI, correos o teléfonos.
- Nombres escritos con etiquetas como «Nombre:» o «Paciente:».
- Nombres de archivos que sugieren documentos oficiales.
- Archivos adjuntos.

El historial real guarda únicamente la categoría, plataforma, fecha y hora. No guarda el texto, nombres reales, nombres de archivo ni contenido del documento. La detección es heurística: puede omitir casos o generar falsos positivos y no confirma una filtración.

La cuenta demostrativa incluye ejemplos ficticios con nombres y archivos inventados, identificados como `SIMULADO`. En «Control de IA» puedes descargar el reporte PDF de alertas y ejemplos demostrativos.

## 7. Datos y actualización sin perder el historial
- Base de datos: `server/data/db.json`.
- Fotografías de prácticas: `server/uploads/`.

Al actualizar el código, conserva esas dos carpetas. No las reemplaces ni las borres si deseas mantener cuentas, progreso y fotografías.

La cuenta demostrativa se completa al arrancar el servidor si todavía faltan datos de ejemplo. Los datos simulados se distinguen de los registros reales.

## 8. Alcance y privacidad
Esta versión sigue siendo un prototipo local de una sola computadora. No es todavía un despliegue multiusuario institucional.

Antes de utilizar DNI reales o instalarla en una organización:
1. Configura una clave `DNI_SECRET` larga y privada en `.env`.
2. Despliega la API en un servidor interno seguro con HTTPS.
3. Restringe CORS, accesos y permisos de administración.
4. Define plazos de conservación, acceso y eliminación de alertas.
5. Informa a los usuarios y obtiene la autorización correspondiente para la monitorización.
6. Revisa el cumplimiento de la normativa peruana de protección de datos personales.

No expongas los puertos de desarrollo a Internet. La extensión solo detecta patrones en los campos que puede observar en las páginas compatibles; no lee ni verifica el contenido interno de archivos adjuntos.

## 9. Estructura
```text
reactiva_intranet/
├── index.html
├── package.json
├── vite.config.js
├── README.md
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   └── styles.css
├── server/
│   └── server.js
└── extension/
    ├── manifest.json
    ├── background.js
    ├── content.js
    ├── popup.html
    ├── popup.css
    ├── popup.js
    ├── blocked.html
    └── icon128.png
```
