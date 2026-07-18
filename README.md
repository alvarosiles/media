Mi sugerencia para Media sería que Claude primero genere solo el frontend con datos simulados, y después agregar el backend de procesamiento. Así consigues una interfaz mucho más pulida antes de conectar la lógica.

y guiate de la imagen


Actúa como un Senior UI/UX Designer y Frontend Engineer experto en crear productos SaaS premium.

Quiero crear una aplicación web llamada:

MEDIA

Dominio:
media.alvrosiles.cloud

La aplicación será una herramienta moderna para descargar videos o convertirlos a MP3 desde enlaces compatibles.

IMPORTANTE:
No copies diseños existentes.
Crea una identidad visual propia, moderna y profesional.

La interfaz debe parecer un producto SaaS de alto nivel como Linear, Vercel, Raycast o Stripe.

----------------------------------------------------

OBJETIVO DEL PRODUCTO

Crear una página donde el usuario pueda:

1. Pegar un enlace de video.
2. Detectar automáticamente la información del contenido.
3. Elegir formato:
   - MP4 Video
   - MP3 Audio
4. Elegir calidad:
   - 1080p
   - 720p
   - 480p
   - Audio HD
5. Iniciar el proceso.
6. Ver progreso.
7. Descargar el resultado.

----------------------------------------------------

TECNOLOGÍAS

Utiliza:

Next.js 15
React
TypeScript
Tailwind CSS
shadcn/ui
Framer Motion
Lucide Icons

Código limpio y profesional.

----------------------------------------------------

IDENTIDAD VISUAL

Marca:

MEDIA

Slogan:

Download. Convert. Enjoy.

Estilo:

Minimalista
Premium
Moderno
Rápido
Elegante

Inspiración:

Linear
Vercel
Raycast
Apple

----------------------------------------------------

DISEÑO GENERAL

Crear una aplicación responsive.

Desktop:

Sidebar izquierda + contenido principal.

Mobile:

Bottom navigation.

----------------------------------------------------

SIDEBAR

Crear sidebar elegante:

Logo:

MEDIA

Icono:
Una combinación de nube + play + descarga.

Menú:

Dashboard

Download

History

Favorites

Settings

Help

Cada elemento con icono Lucide.

Agregar:

Usuario abajo.

Modo oscuro.

----------------------------------------------------

PÁGINA PRINCIPAL

Hero centrado:

Título grande:

Download Videos & MP3 Instantly

Subtítulo:

Paste a supported video link, choose your format and download your file in seconds.

----------------------------------------------------

CARD PRINCIPAL

Crear una tarjeta grande con:

Input URL:

Placeholder:

Paste your video URL here...

Botón:

Paste

Botón principal:

Download

Diseño:

Border radius 24px

Shadow suave

Glass effect ligero

----------------------------------------------------

DESPUÉS DE PEGAR LINK

Mostrar una tarjeta con:

Miniatura del video

Título

Autor

Duración

Tamaño estimado

Formato seleccionado

Ejemplo:

Video Title

00:05:32

1080p

MP4


Agregar botones:

Download MP4

Convert MP3

----------------------------------------------------

DOWNLOAD PROGRESS

Crear componente:

DownloadProgress

Mostrar:

Thumbnail

Nombre archivo

Estado:

Preparing

Downloading

Completed

Failed


Barra de progreso animada.

Velocidad:

4.5 MB/s

Tiempo restante:

00:30

----------------------------------------------------

HISTORIAL

Crear sección:

Recent Downloads

Mostrar tarjetas:

Imagen

Nombre

Formato

Fecha

Botones:

Download again

Delete

Share

----------------------------------------------------

ESTADÍSTICAS

Crear pequeñas tarjetas:

Total Downloads

Storage Saved

Videos Converted

Favorite Format


----------------------------------------------------

COLORES

Usar esta paleta:

Background:

#F8FAFC

Card:

#FFFFFF

Primary:

#6366F1

Accent:

#06B6D4

Text:

#111827

Secondary:

#64748B

Success:

#22C55E

Error:

#EF4444


----------------------------------------------------

ANIMACIONES

Usar Framer Motion:

Fade in

Slide up

Hover cards

Smooth transitions

Loading skeletons

Animated progress bars

Toast notifications


----------------------------------------------------

COMPONENTES

Crear estructura:

components/

Sidebar.tsx

Header.tsx

Hero.tsx

UrlInput.tsx

VideoPreview.tsx

FormatSelector.tsx

QualitySelector.tsx

DownloadButton.tsx

DownloadProgress.tsx

HistoryCard.tsx

StatsCard.tsx

ThemeToggle.tsx

Footer.tsx


----------------------------------------------------

SEO

Agregar:

Metadata

Open Graph

Twitter Cards

robots.txt

sitemap.xml

Manifest PWA


----------------------------------------------------

EXPERIENCIA DE USUARIO

Debe sentirse:

Rápida

Simple

Profesional

Intuitiva

El usuario debe entender la herramienta en menos de 5 segundos.


----------------------------------------------------

RESULTADO FINAL

No quiero una página básica.

Quiero una aplicación SaaS premium lista para producción.

El resultado debe parecer una startup tecnológica real.

Genera todos los archivos necesarios del frontend.

