<script setup>
const mapUrl = new URL('./assets/img/logos/background.webp', import.meta.url).href;
const logoComplete = new URL('./assets/img/logos/Logo_Principal_CL.svg', import.meta.url).href;
const logoNav = new URL('./assets/img/logos/Logo_Marca_CL.svg', import.meta.url).href;

const heroBgStyle = {
  backgroundImage: `url(${mapUrl})`
};

const currentYear = new Date().getFullYear();
</script>

<template>
  <!-- Wrapper principal con el fondo oficial solicitado por Cristian -->
  <div class="main-wrapper min-vh-100 d-flex flex-column bg-thai-canvas" id="inicio">
      
    <!-- Textura de fondo sutil (marca de agua al 3% de opacidad) -->
    <div class="map-background" :style="heroBgStyle"></div>

    <!-- Barra de Navegación con Columnas Verticales (Bandera Abstracta) -->
    <nav class="custom-navbar-vertical nav-ambient-glow">
      <!-- Col 1: Roja (1/6 del ancho) -->
      <div class="thai-col-red"></div>
      
      <!-- Col 2: Blanca (1/6 del ancho) -->
      <div class="thai-col-white"></div>
      
      <!-- Col 3: Azul Doble (2/6 del ancho - Centro) -->
      <div class="thai-col-blue">
        <a href="#inicio" class="custom-nav-brand">
          <!-- Logo forzado a blanco puro con filtro CSS -->
          <img :src="logoNav" alt="Gourmetika.cl" class="img-fluid nav-logo logo-inverted-white">
        </a>
      </div>
      
      <!-- Col 4: Blanca (1/6 del ancho) -->
      <div class="thai-col-white"></div>
      
      <!-- Col 5: Roja (1/6 del ancho) -->
      <div class="thai-col-red"></div>
    </nav>

    <!-- Contenido Principal con animación de entrada -->
    <main class="content-section flex-grow-1 d-flex align-items-center justify-content-center fade-in-element">
      <div class="container py-4">
        <div class="row justify-content-center">
          <div class="col-11 col-sm-10 col-md-8 col-lg-6">
            <div class="stack-container text-center">
              
              <!-- Logo Principal (Protagonista Absoluto) -->
              <div class="logo-wrapper mb-5 mt-2">
                  <img :src="logoComplete" alt="Logo Gourmetika" class="img-fluid main-logo-hero">
              </div>
              
              <!-- Bloque Tipográfico Premium -->
              <div class="coming-soon-block">
                <p class="subtitle-premium mb-2">Próximamente</p>
                
                <!-- Divisor con el Azul de la bandera como anclaje -->
                <div class="divider-line-composite mx-auto my-3"></div>
                
                <!-- Tipografía unificada de lujo -->
                <h1 class="title-premium mb-3">WEB EN CONSTRUCCIÓN</h1>
              </div>
              
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- Footer Balanceado con Acentos Muted Premium -->
    <footer class="footer-bg pt-5 pb-4 border-top border-light">
      <div class="container">
        <div class="row gy-4 align-items-center align-items-md-start">
          <div class="col-12 col-md-3 col-lg-2 text-center text-md-start">
            <img :src="logoComplete" alt="Logo Gourmetika Footer" class="footer-logo-img img-fluid">
          </div>

          <div class="col-12 col-md-6 col-lg-4 text-center text-md-start">
            <!-- Palabra Contacto ahora suavizada en gris premium -->
            <h5 class="contacto-title mb-3 fw-medium text-uppercase">Contacto</h5>
            <ul class="list-unstyled mb-0 footer-list">
              <li class="mb-2">
                <a href="tel:+56967864980" class="text-secondary text-decoration-none footer-link-hover">
                  <i class="fa-solid fa-phone me-2"></i>+569 6786 4980
                </a>
              </li>
              <li class="mb-2 text-secondary">
                <i class="fa-solid fa-envelope me-2"></i>contacto@gourmetika.cl
              </li>
              <li class="mb-2 text-secondary">
                <i class="fa-solid fa-location-dot me-2"></i> Chile
              </li>
            </ul>
          </div>

          <div class="col-lg-3 d-none d-lg-block"></div>

          <div class="col-12 col-md-3 col-lg-3 text-center text-md-end">
            <a href="#inicio" class="up-link text-muted text-decoration-none small text-uppercase tracking-wider">
              Volver arriba ↑
            </a>
          </div>

          <div class="col-12 text-center">
            <hr class="mt-4 opacity-5 border-dark">
            <p class="small text-muted mb-0 fw-light tracking-wide">
              © {{ currentYear }} Gourmetika.cl
            </p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Colores de Lienzo */
.bg-thai-canvas {
  background: radial-gradient(circle at center, #ffffff 0%, #f1f1f1 85%);
  position: relative;
}

.map-background {
  position: fixed;
  inset: 0;
  background-size: cover;
  background-position: center;
  opacity: 0.03; 
  z-index: 1; 
  pointer-events: none;
}

/* --- Sistema de Columnas Verticales Estilo Grid --- */
.custom-navbar-vertical {
  display: flex;
  width: 100%;
  height: 75px; 
  position: relative;
  z-index: 20;
}

/* Sombra ambiental difuminada */
.nav-ambient-glow {
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.03), 0 1px 3px rgba(0, 0, 0, 0.01);
}

.thai-col-red { flex: 1; height: 100%; background-color: #E61937; }
.thai-col-white { flex: 1; height: 100%; background-color: #F1F1F1; }
.thai-col-blue {
  flex: 2; 
  height: 100%;
  background-color: #005CAA;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-inverted-white { filter: brightness(0) invert(1); }

/* Escala pequeña ultra boutique */
.nav-logo {
  height: 12px; 
  width: auto;
  display: block;
}

.custom-nav-brand { padding: 0; display: inline-block; }

/* Contenido Principal */
.content-section { position: relative; z-index: 10; }

/* Reflejo y sombra del elemento principal */
.main-logo-hero {
  width: 75%;
  max-width: 240px;
  height: auto;
  filter: drop-shadow(0 6px 12px rgba(0,0,0,0.03));
  -webkit-box-reflect: below 2px linear-gradient(transparent, rgba(255, 255, 255, 0.03));
}

/* Tipografía conceptual */
.subtitle-premium {
  font-size: 0.75rem;
  letter-spacing: 6px;
  color: #8c8c8c;
  text-transform: uppercase;
  font-weight: 500;
}

.title-premium {
  font-size: 1.65rem;
  letter-spacing: 6px; 
  color: #0a0a0a;
  text-transform: uppercase;
  font-weight: 300;
}

/* Micro-divisor asimétrico */
.divider-line-composite {
  width: 50px;
  height: 2px;
  background: linear-gradient(to right, #005CAA 65%, #E61937 35%);
  border-radius: 50px;
}

/* Footer y Detalles Muted Solicitados */
.footer-bg { background-color: #ffffff; position: relative; z-index: 20; }

/* Palabra Contacto: Cambiada a un gris suave de alta gama */
.contacto-title { 
  font-size: 0.85rem; 
  color: #8c8c8c; 
  letter-spacing: 2px; 
}

/* Logo Footer: Añadida opacidad del 35% para efecto marca de agua sutil */
.footer-logo-img { 
  max-width: 130px; 
  filter: grayscale(100%);
  opacity: 0.35; 
  transition: opacity 0.3s ease;
}

/* Detalle interactivo pro: el logo recupera presencia si le pasas el mouse */
.footer-logo-img:hover {
  opacity: 0.7;
}

/* Interacciones de la paleta en el Footer */
.footer-list i { color: #005CAA; }
.footer-link-hover { transition: color 0.2s ease; }
.footer-link-hover:hover { color: #005CAA !important; }
.up-link { transition: color 0.2s ease; }
.up-link:hover { color: #E61937 !important; }
.tracking-wider { letter-spacing: 1px; }

/* Animación de entrada suave */
.fade-in-element {
  animation: fadeIn ease 1.2s;
  animation-iteration-count: 1;
  animation-fill-mode: forwards;
}

@keyframes fadeIn {
  0% { opacity: 0; transform: translateY(10px); }
  100% { opacity: 1; transform: translateY(0); }
}

/* Media Queries Responsivas */
@media (max-width: 767px) {
  .footer-logo-img { max-width: 90px; margin-bottom: 1rem; }
  .up-link { margin-top: 1rem; display: inline-block; }
  .title-premium { font-size: 1.25rem; letter-spacing: 4px; }
  .main-logo-hero { max-width: 210px; }
  
  .custom-navbar-vertical { height: 55px; }
  .nav-logo { height: 8px; }
}
</style>