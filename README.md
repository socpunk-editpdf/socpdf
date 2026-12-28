socPDF free
Editor PDF profesional 100 % local que funciona en el navegador.
Edita texto, selecciona áreas, firma, añade formularios, une, divide y exporta sin subir archivos a ningún servidor. Todo se procesa en tu propio equipo.
🌐 Sitio: https://socpdf.ct.ws 👤 Autor: Simón OC — Galiza

✨ Qué es
socPDF free es una aplicación de edición de PDF que se ejecuta por completo en el lado del cliente (client-side). No hay backend ni subida de ficheros: los PDF se cargan, se modifican y se vuelven a generar con JavaScript en tu navegador.
    • 🔒 Privacidad total — ningún documento sale de tu equipo.
    • 📦 Sin instalación — abre el archivo HTML y trabaja.
    • 🧩 Basado en librerías contrastadas — PDF-Lib, PDF.js, Tesseract.js y JSZip.
    • 🇪🇸 Interfaz íntegramente en español.

🚀 Funcionalidades
Edición de texto
    • Bloques de texto redimensionables con 8 tiradores; al escalar por la esquina, el tamaño de fuente se ajusta proporcionalmente (6–120 px).
    • Barra flotante de formato: negrita, cursiva, subrayado, tachado, mayúsculas/minúsculas.
    • Listas con viñetas y listas numeradas.
    • Tipografías: Inter, Arial, Helvetica, Times, Georgia, Courier.
    • Color de texto, fondo opaco (máscara), interlineado (0.8–3), espaciado entre letras (-2 a 15) y alineación.
Dibujo y formas
    • Estilos de trazo: subrayar, línea, rectángulo, círculo y borrador de trazo.
    • Color, grosor (1–24) y opacidad (0.1–1) configurables.
    • Imágenes PNG/JPG insertables; redimensionado con proporción (Shift para libre).
Selección de área y borrado inteligente
    • Selecciona un rectángulo y expórtalo como PNG (1x / 2x / 3x, 2x por defecto).
    • Copia al portapapeles el área como imagen o como texto.
    • Goma inteligente: muestrea el color de fondo y crea una máscara con el color mediano para tapar contenido.
Firma electrónica
    • Firma a mano alzada: lienzo con colores predefinidos, selector libre, grosor 1–10, deshacer trazo y limpiar.
    • Firma o imagen desde archivo local.
    • Búsqueda de imágenes libres en Wikimedia Commons.
    • AutoFirma (protocolo afirma://) con alternativa de sello visual «FIRMADO DIGITALMENTE» con nombre y fecha.
Formularios PDF
    • Campos de texto, casillas (checkbox), botones de radio y listas desplegables sobre la página actual.
    • Limpieza de campos por página.
Texto: detección, OCR y extracción
    • Detección de texto nativo (hasta 80 fragmentos por página): genera una máscara con el color de fondo muestreado y convierte el texto en editable.
    • OCR con Tesseract.js (idioma spa) sobre la página actual.
    • Extracción de texto plano de todo el documento, con opción de copiar al portapapeles.
Organización de páginas
    • Añadir página en blanco (A4, 595,28 × 841,89 pt), duplicar, rotar 90° y eliminar (no permite dejar el documento vacío).
    • Miniaturas de alta definición clicables.
    • Numeración configurable: posición (arriba/abajo × izquierda/centro/derecha), formato («1, 2, 3…», «Página 1 de N», «1 / N»), número inicial, tamaño (8–36), margen (6–80) y color.
Unir, dividir y exportar
    • Unir: combina varios PDF en uno.
    • Dividir: por rangos (p. ej. 1-3,5) o cada N páginas; salida en ZIP o archivos sueltos.
    • Exportar: a Word (.doc), páginas como PNG o JPEG en ZIP.
    • Optimizar el tamaño del PDF reconstruido.
Navegación y experiencia
    • Zoom: por defecto 150 %, rango 0,5–3,5, con Ctrl + rueda, Ctrl/+/- y Ctrl+0 para restablecer.
    • Búsqueda en todo el documento con contador y navegación siguiente/anterior.
    • Modo claro y modo oscuro.
    • Historial de deshacer con hasta 30 instantáneas.
    • Panel de Capas con lista de textos y objetos de la página.
    • Menú contextual con clic derecho y avisos tipo toast.

⌨️ Atajos de teclado
Atajo	Acción
Ctrl + F	Buscar texto en el PDF
Ctrl + Z	Deshacer
Ctrl + C	Copiar área, texto u objeto seleccionado
Ctrl + + / Ctrl + -	Zoom +/−
Ctrl + 0	Restablecer zoom (150 %)
Ctrl + rueda	Zoom continuo
Esc	Cerrar selección o menú contextual
Supr / Retroceso	Eliminar objeto seleccionado
Shift + arrastrar	Redimensionar sin mantener proporción


🛠️ Stack técnico
Componente	Uso	Licencia
PDF-Lib	Reconstrucción y generación del PDF	Propia del proyecto
PDF.js (3.11.174)	Renderizado y lectura de páginas	Apache 2.0
Tesseract.js	OCR en lenguaje natural	Apache 2.0
JSZip	Empaquetado de ZIP	MIT / GPLv3
Tailwind CSS 3.4.17	Estilos de la interfaz	MIT
Inter	Tipografía principal	OFL

Cada librería conserva su propia licencia; revisa los ficheros incluidos en la carpeta _files antes de redistribuir.

📂 Estructura del proyecto
socPDF free — Editor PDF profesional local.html   # Aplicación completa
_files/                                            # Librerías y recursos locales
La aplicación es un único archivo HTML que carga sus dependencias desde _files/. Algunas librerías (PDF.js) tienen fallback a CDN, por lo que puede funcionar sin la carpeta local, aunque se recomienda servir todo localmente para mantener el uso 100 % offline.
Cómo ejecutarlo
    1. Descarga el repositorio.
    2. Mantén _files/ junto al HTML.
    3. Ábrelo directamente en el navegador o, mejor, sírvelo con un servidor local:
# Python 3
python -m http.server 8000
# o Node
npx serve .
    4. Accede a http://localhost:8000 y abre el archivo de la aplicación.
Se recomienda un navegador basado en Chromium actualizado: las funciones de guardado usan la File System Access API con descarga clásica como alternativa, y el portapapeles usa ClipboardItem con respaldo execCommand.

💾 Datos almacenados
Todo el trabajo se mantiene en memoria. En localStorage solo se guardan preferencias de interfaz:
Clave	Contenido
socpdf_theme	Tema claro / oscuro
socpdf_left_w	Ancho del panel izquierdo
socpdf_right_w	Ancho del panel derecho

No se envía ningún dato a servidores externos. La única petición de red es la búsqueda de imágenes en la API pública de Wikimedia Commons, que realiza el propio navegador y solo cuando el usuario la solicita.

🗺️ Registro de cambios (18/12/26)
    • Firma a mano alzada.
    • Mejora en la escritura de texto.
    • Mejora en la detección de texto y objetos.
    • Nueva barra de formato de texto enriquecido.
    • Numerar páginas.
    • Insertar formularios.
    • Seleccionar área y exportar PNG.
    • Modo oscuro, zoom con rueda y compartir.

📄 Licencia
El titular del diseño y del código es Simón OC; la aplicación se ofrece «tal cual», sin garantías.

✉️ Contacto
    • Web: https://socpdf.ct.ws
    • Correo: simon.frighten588@passfwd.com
Hecho en Galiza por Simón OC.
