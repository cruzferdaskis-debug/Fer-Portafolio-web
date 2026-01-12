# Fer-Portafolio-web
Web portafolio explicando mi persona y habilidades en conocimiento 
 Documentación 
Portafolio Next.js
​1. Resumen del Proyecto
​Este proyecto es una aplicación web construida con el framework Next.js. El objetivo principal es servir como una vitrina interactiva de habilidades técnicas, proyectos y canales de contacto, priorizando la experiencia de usuario (UX) mediante animaciones fluidas y una interfaz moderna.

​2. Stack Tecnológico 
​Framework: Next.js (App Router) para optimización de rutas y renderizado híbrido.
​Estilos: Tailwind CSS para un diseño responsivo y ágil.
​Componentes: shadcn/ui (basado en Radix UI) para componentes accesibles y altamente personalizables.
​Animaciones: Framer Motion para transiciones de estado y efectos de scroll.
​Iconografía: Lucide React y Simple Icons.

​3. Arquitectura y Desarrollo

​A. Estructura de la Interfaz (Layout)
​Se diseñó un layout principal donde la imagen de perfil actúa como eje visual.
​Barra de Contacto Lateral: Se implementó una sección fija o adyacente a la imagen personal que contiene enlaces directos (Teléfono, Email, GitHub, Instagram). Cada enlace está acompañado de su icono representativo, optimizando la accesibilidad.

​B. Sección de Habilidades (Skills Matrix)
​Esta es la parte más interactiva del portafolio. Se dividió en dos estados:
​Lenguajes Dominados (Active Skills):
​Lógica: Se creó un array de objetos con el nombre del lenguaje y su valor numérico.
​Efecto Hover: Al pasar el mouse, el icono aumenta su escala y opacidad. Se dispara un "Tooltip" o etiqueta flotante que muestra el progreso:
​HTML: 87%
​CSS: 76%
​JavaScript: 83%
​Next.js: 79%
​Node.js: 72%
​Ruta de Aprendizaje (Learning Path):
​Se renderizaron iconos de Python, SQL, AWS y Django con una opacidad reducida (ej. opacity-40). Esto comunica visualmente transparencia sobre el crecimiento profesional actual.
​C. Repositorio de Proyectos (Showcase)
​Cada proyecto se presenta como una tarjeta (Card) detallada:
​Explicación Metodológica: No solo se muestra el código, sino el "cómo" se hizo (el reto técnico resuelto).
​Dominio Técnico: Etiquetas (Badges) visibles que indican qué tecnologías se aplicaron en ese proyecto específico.
​D. Animaciones y UX
​Framer Motion: Se aplicaron initial={{ opacity: 0 }} y whileInView={{ opacity: 1 }} para que el contenido aparezca suavemente mientras el usuario navega.
​ShadcnUI: Se utilizaron componentes como Tooltip, Card y Badge para mantener una estética limpia y consistente.
​4. Implementación y Seguridad
​Variables de Entorno: Los enlaces de contacto sensibles se gestionan mediante un archivo .env para evitar spam.
​Despliegue: Publicado en Vercel con certificado SSL/HTTPS activo.