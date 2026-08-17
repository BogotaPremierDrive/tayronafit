🔴 TAIRONAFIT — Landing Page & Web App
"ENTRENA TU CUERPO • TRANSFORMA TU VIDA"
Head Coach: Juan Felipe

Sitio web y plataforma interactiva de captación para TAIRONAFIT, diseñada para servicios de entrenamiento personal de alto rendimiento 1 a 1 en Gran Granada (Bogotá, Colombia) y asesoría técnica remota internacional con video-análisis biomecánico.

📌 Tabla de Contenidos
Descripción General
Identidad Visual & Diseño
Características & Módulos Interactivos
Estructura del Proyecto
Instalación & Uso Local
Guía de Configuración
Tecnologías Utilizadas
🏋️‍♂️ Descripción General
TAIRONAFIT combina biomecánica aplicada, sobrecarga progresiva y nutrición flexible basada en evidencia. La plataforma web está optimizada para la conversión de prospectos calificados, eliminando las fricciones típicas de agendamiento mediante automatización directa hacia WhatsApp.

Ubicación Presencial: Sector Gran Granada (Localidad de Engativá, Bogotá, D.C.). Fácil acceso por Calle 80, Álamos y Portal 80.
Cobertura Online: Colombia, Estados Unidos, España y Latinoamérica.
🎨 Identidad Visual & Diseño
La interfaz refleja un estilo Athletic Dark Luxury / High Impact, alineado con el contenido y filosofía de Coach Juan Felipe:

Paleta de Color Primaria:
Rojo Carmesí Atlético: #E50914 / #FF2A35 / #B20710
Negro Obsidiana Base: #07080A / #0F1014 / #16171E
Blanco & Texto Principal: #FFFFFF / #F1F3F7
Gris Técnico: #9DA3B4 / #656B7D
Tipografías:
Barlow Condensed & Oswald — Titulares contundentes y de alto contraste.
Plus Jakarta Sans — Lectura limpia y accesible para párrafos y tablas.
Caveat — Firma del entrenador.
Gráficos de Marca:
Emblema oficial SVG con silueta atlética, estrella roja y alas distintivas ★.
Acentos diagonales de rendimiento (//////).
Insignias de numeración (1/4, 2/4, 3/4, 4/4).
⚡ Características & Módulos Interactivos
1. 🔄 Selector de Modalidades (Tabs)
Filtra en vivo las opciones de entrenamiento:

Presencial Elite (Bogotá): Sesiones 1 a 1 sin distracciones, corrección biomecánica en vivo, espacio privado y control antropométrico.
Asesoría Técnica Remota (Global): Planificación semanal en app, video-análisis cuadro por cuadro y seguimiento continuo.
Plan Híbrido Elite: Sesiones presenciales de test/ajuste biomecánico + programación online continua.
2. 🧠 Módulos de Filosofía & Realidad (Carrusel Educativo)
1/4 — No llegaste hasta aquí en 3 meses: Análisis de factores acumulados en años de malos hábitos.
2/4 — ¿Por qué le exiges cambiar en 30 o 90 días?: Desmitificando expectativas irreales vs. adaptación biológica.
3/4 — Tu cuerpo sí está cambiando, aunque no lo veas: Señales invisibles (fuerza, energía, densidad muscular, recuperación).
4/4 — La verdad te libera. La acción te transforma: Llamado a la acción directa.
3. 🎯 Diagnóstico de Objetivos (Wizard en 3 Pasos)
Calculadora interactiva donde el atleta define:

Objetivo (Hipertrofia, Pérdida de Grasa, Fuerza, Recomposición).
Modalidad (Presencial en Gran Granada vs. Remoto Online).
Nivel de Experiencia (Principiante, Intermedio, Avanzado).
Resultado Automático: Genera la recomendación de frecuencia semanal, ventana de adaptación y un botón que pre-llena un mensaje estructurado en WhatsApp para enviar al coach con un solo clic.

4. 💱 Conversor de Divisas en Tiempo Real (COP / USD)
Alterna todas las tarifas de la web entre Pesos Colombianos (COP) y Dólares Estadounidenses (USD) de forma instantánea sin recargar la página.

5. ❓ Acordeón Interactivo de FAQ & Formulario
Resuelve objeciones comunes (ubicación exacta, formato de video-análisis, alimentación, métodos de pago: Nequi, Bancolombia, Daviplata, Tarjetas, PayPal, Zelle).

6. 📱 Barra Adhesiva Móvil
Barra fija en la parte inferior para pantallas móviles con acceso rápido para asegurar cupo.

📁 Estructura del Proyecto
text

tayrona-fit/
│
├── index.html                      # Estructura semántica, SEO, Schema.org y OpenGraph
├── README.md                       # Documentación completa del proyecto
│
├── css/
│   └── style.css                   # Sistema de diseño, variables CSS y responsive media queries
│
├── js/
│   └── app.js                      # Lógica del diagnóstico, conversor COP/USD, tabs y WhatsApp
│
└── assets/
    └── images/
        ├── taironafit-logo.svg     # Logo vectorial oficial de TAIRONAFIT
        ├── coach-juan-felipe.jpg   # Fotografía de estudio del Coach Juan Felipe
        ├── hero-gym.jpg            # Fotografía principal del gimnasio de alto rendimiento
        ├── coach-presencial.jpg    # Fotografía de sesión presencial 1 a 1
        └── remote-coach.jpg        # Fotografía de análisis técnico y digital
🚀 Instalación & Uso Local
El proyecto está desarrollado con tecnologías web estándar (HTML5, Vanilla CSS3 y Vanilla JavaScript), por lo que no requiere instalación de dependencias pesadas ni compilación.

Abrir directamente:
Navega a la carpeta del proyecto:
text

C:\Users\PC\.gemini\antigravity\scratch\tayrona-fit
Haz doble clic en index.html para abrirlo en cualquier navegador web moderno (Google Chrome, Microsoft Edge, Firefox, Safari).
Servir con servidor local (opcional):
Si deseas ejecutarlo con un servidor de desarrollo ligero:

bash

# Con Python 3
python -m http.server 8080
# O con npx / serve
npx serve .
Luego accede a http://localhost:8080 en tu navegador.

⚙️ Guía de Configuración
Para personalizar los datos de contacto y precios, modifica los siguientes archivos:

1. Número de WhatsApp & Precios (js/app.js)
En las primeras líneas de js/app.js encontrarás el objeto CONFIG:

javascript

const CONFIG = {
  WHATSAPP_PHONE: '573123456789', // Cambia este número por el WhatsApp real (con código de país)
  CURRENCY_RATES: {
    COP: {
      symbol: '$',
      suffix: ' COP',
      presencial_mes: '480.000',
      remoto_mes: '220.000',
      hibrido_mes: '350.000'
    },
    USD: {
      symbol: '$',
      suffix: ' USD',
      presencial_mes: '120',
      remoto_mes: '55',
      hibrido_mes: '90'
    }
  }
};
2. Correo y Redes Sociales (index.html)
En el footer de index.html, puedes actualizar el correo electrónico (contacto@taironafit.com) y los enlaces a redes sociales.

🛠️ Tecnologías Utilizadas
HTML5: Marcado semántico, accesibilidad y etiquetas estructuradas para motores de búsqueda (Schema.org JSON-LD).
CSS3: Custom Properties (variables), Flexbox, CSS Grid, Glassmorphism y animaciones fluidas con aceleración por hardware.
JavaScript (ES6+): Manipulación dinámica del DOM, gestión de estados de interfaz y generador de URLs con codificación URI para WhatsApp API.
SVG: Gráficos vectoriales escalables de alta nitidez para el isotipo de la marca.
© 2026 TAIRONAFIT. Todos los derechos reservados.
Metodología de Alto Rendimiento — Coach Juan Felipe.
