<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Altiora Car's - Venta y Renta de Autos</title>
  <style>
    /* Paleta y base */
    :root{
      --gold:#d4af37;
      --gold-1:#c9a449; --gold-2:#f5d36b; --gold-3:#b8892e; --gold-4:#8a6a2a;
      --bg:#000; --bg-1:#1a1a1a; --bg-2:#2c2c2c; --text:#f0f0f0;
    }
    html,body{scroll-behavior:smooth;}
    body { font-family:'Segoe UI', Tahoma, sans-serif; background:var(--bg); color:var(--text); margin:0; }

    h1,h2,h3 { color:var(--gold); margin-bottom:12px; }
    p { line-height:1.6; margin-bottom:12px; }

    /* Header con logo */
    header {
      background: radial-gradient(800px 380px at 70% 0%, #111 0%, var(--bg-1) 60%, #0b0b0e 100%);
      padding: 18px 20px; display:flex; align-items:center; justify-content:space-between;
      position: sticky; top:0; z-index: 50; border-bottom: 1px solid #222;
    }
    .brand-wrap { display:flex; align-items:center; gap:12px; }
    .brand-title { font-size: clamp(20px, 3.4vw, 28px); color:#fff; margin:0; text-shadow:0 8px 24px rgba(0,0,0,.6); }
    .logo-svg { width:42px; height:42px; display:block; }

    /* NAV */
    nav { text-align:center; }
    nav ul { list-style:none; margin:0; padding:0; display:flex; justify-content:center; gap:18px; flex-wrap:wrap; }
    nav a { color:var(--gold); text-decoration:none; font-weight:600; padding:8px 10px; border-radius:8px; }
    nav a:hover, nav a.active { color:#fff; background:#232323; }

    /* HERO */
    .hero-video { background:var(--bg-1); padding:40px 20px; text-align:center; }
    .brand { font-size:clamp(36px,6vw,72px); color:#fff; text-shadow:0 8px 24px rgba(0,0,0,.6); margin-bottom:10px; }
    .hero-subtitle { font-size:clamp(16px,2.2vw,22px); color:#eaeaea; margin-bottom:20px; }
    .btn-hero { background:var(--gold); color:#000; font-weight:600; padding:12px 22px; border-radius:6px; text-decoration:none; display:inline-block; }
    .btn-hero:hover { background:#c7a133; }
    .hero-video video { width:80%; border-radius:8px; margin:20px auto; display:block; box-shadow:0 0 24px rgba(212,175,55,.22); }

    /* Secciones */
    section { background:var(--bg-1); margin:20px; padding:20px; border-radius:8px; box-shadow:0 0 10px rgba(212,175,55,.3); }
    .section-intro { display:grid; gap:14px; }
    .badge { display:inline-block; background:#222; color:#ddd; border:1px solid #333; padding:6px 10px; border-radius:20px; font-size:12px; }

    /* Tabla productos */
    .tabla-productos { width:100%; border-collapse:collapse; }
    .tabla-productos th,.tabla-productos td { border:1px solid #555; padding:10px; }
    .tabla-productos th { background:#222; color:#e8e8e8; }
    .tabla-productos tr:hover td { background:#111; }

    /* Cards de renta */
    .grid { display:grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap:16px; }
    .card { background:#121212; border:1px solid #333; border-radius:10px; padding:14px; }
    .card h3 { margin:0 0 8px; }
    .card p { margin:0 0 8px; }
    .card .price { color:#93e69c; font-weight:700; }

    /* Galería */
    .galeria { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:16px; }
    .galeria img { width:100%; border-radius:8px; box-shadow:0 0 10px rgba(212,175,55,.4); transition:.3s; object-fit:cover; aspect-ratio: 4/3; }
    .galeria img:hover { transform:scale(1.05); }

    /* Videos explicativos */
    .video-block { display:grid; gap:10px; }
    .video-block .meta { color:#ccc; font-size:14px; }
    .video-block video, .video-block iframe { width:100%; height:360px; border:none; border-radius:8px; box-shadow:0 0 18px rgba(212,175,55,.22); }

    /* Formulario */
    form label { display:block; margin-top:10px; font-weight:600; }
    form input, form select, form textarea { width:100%; padding:10px; margin-top:6px; background:#000; color:#fff; border:1px solid #555; border-radius:6px; }
    form textarea { min-height:120px; resize:vertical; }
    button { background:var(--gold); color:#000; padding:12px 20px; border:none; border-radius:6px; cursor:pointer; font-weight:700; margin-top:12px; }
    button:hover { background:#c7a133; }
    #mensaje-confirmacion { margin-top:10px; color:#2ecc71; font-weight:700; display:none; }

    /* Mapa / iframe */
    iframe { width:100%; height:320px; border:none; border-radius:8px; margin-top:12px; }

    /* Footer */
    footer { background:var(--bg-2); text-align:center; padding:24px; margin-top:20px; border-top:1px solid #222; }
    footer p { color:#ccc; margin:8px 0; font-size:14px; }
    .footer-small { font-size:12px; color:#a8a8a8; }

    /* Responsive */
    @media (max-width:640px){
      .hero-video video { width:92%; }
    }
  </style>
</head>
<body>

  <!-- Header con Logo -->
  <header>
    <div class="brand-wrap">
      <!-- Logo institucional Altiora Car’s en SVG -->
      <svg class="logo-svg" viewBox="0 0 500 500" aria-label="Logotipo Altiora Car’s">
        <defs>
          <linearGradient id="gold" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="var(--gold-1)"/>
            <stop offset="40%" stop-color="var(--gold-2)"/>
            <stop offset="75%" stop-color="var(--gold-3)"/>
            <stop offset="100%" stop-color="var(--gold-4)"/>
          </linearGradient>
        </defs>
        <!-- Escudo -->
        <g transform="translate(250,250)">
          <path fill="url(#gold)" d="M -95,-120 Q -95,-30 -50,15 Q 0,60 0,110 Q 0,60 50,15 Q 95,-30 95,-120 L 62,-120 Q 62,-45 0,-5 Q -62,-45 -62,-120 Z"/>
          <!-- Corona -->
          <g transform="translate(0,-150)" fill="url(#gold)">
            <path d="M -60,0 L -30,-30 L 0,0 L 30,-30 L 60,0 L 48,22 L -48,22 Z"/>
            <rect x="-52" y="18" width="104" height="12" rx="3"/>
          </g>
          <!-- Monograma A -->
          <g transform="translate(0,-20)" fill="url(#gold)">
            <path d="M -10,50 L 0,-30 L 10,50 Z"/>
            <path d="M -44,50 L -28,50 L -4,0 L -16,0 Z"/>
            <path d="M 44,50 L 28,50 L 4,0 L 16,0 Z"/>
            <rect x="-28" y="12" width="56" height="8" rx="3"/>
          </g>
        </g>
      </svg>
      <h1 class="brand-title">Altiora Car’s</h1>
    </div>
    <nav aria-label="Navegación principal">
      <ul>
        <li><a href="#inicio" class="active">Inicio</a></li>
        <li><a href="#nosotros">Nosotros</a></li>
       
        <li><a href="#servicios">Servicios</a></li>
        <li><a href="#venta">Venta</a></li>
        <li><a href="#renta">Renta</a></li>
        <li><a href="#galeria">Galería</a></li>
        <li><a href="#explicacion">Video Explicativo</a></li>
        <li><a href="#contacto">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero-video" id="inicio">
    <h1 class="brand">Altiora Car's</h1>
    <p class="hero-subtitle">Venta y renta de vehículos a nivel nacional en Colombia. Elegancia, transparencia y entrega en tu ciudad.</p>

    <!-- VIDEO DE BIENVENIDA -->
    <video controls autoplay muted loop playsinline>
      <!-- Reemplaza con tu intro institucional -->
      <source src="C:\Users\c5535\Downloads\YTDown.com_YouTube_BMW-M3-Competition-4K-Cinematic-Short-Vi_Media_YAFUyPp_238_001_1080p.mp4" type="video/mp4"/>
      
      Tu navegador no soporta el video.
    </video>

    <a href="#venta" class="btn-hero">Ver Autos</a>
  </section>

  <!-- NOSOTROS -->
  <section id="nosotros">
    <div class="section-intro">
      <h2>¿Quiénes Somos?</h2>
      <p>Altiora Car’s es una empresa colombiana dedicada a la venta y renta de vehículos urbanos, SUVs y de lujo, con cobertura nacional. Ofrecemos asesoría especializada, procesos transparentes y experiencias memorables en cada ciudad donde operamos.</p>
      <span class="badge">Cobertura nacional • Entrega en 24–72h</span>
    </div>
  </section>

  <!-- HISTORIA -->
  <section id="historia">
    <h2>Nuestra Historia</h2>
    <p>Nacimos en 2020 impulsados por emprendedores apasionados por el mundo automotriz. Crecimos gracias a la confianza de nuestros clientes y alianzas con concesionarios en las principales ciudades de Colombia.</p>
  

  <!-- SERVICIOS -->
  <section id="servicios">
    <h2>Servicios</h2>
    <ul>
      <li>Venta de vehículos nuevos y usados.</li>
      <li>Renta flexible por día, semana o mes en ciudades principales.</li>
      <li>Financiación personalizada con aliados bancarios.</li>
      <li>Flotas corporativas y convenios empresariales.</li>
      <li>Entrega a domicilio y asistencia 24/7.</li>
    </ul>
  </section>

  <!-- VENTA -->
  <section id="venta">
    <h2>Autos en Venta</h2>
    <table class="tabla-productos">
      <thead><tr><th>Modelo</th><th>Descripción</th><th>Precio</th><th>Disponibilidad</th></tr></thead>
      <tbody>
        <tr><td>Toyota Prado TX</td><td>SUV robusto 2.7L 4x4</td><td>$180.000.000</td><td>Disponible</td></tr>
        <tr><td>BMW X4 xDrive</td><td>Deportivo elegante 2.0L Turbo</td><td>$230.000.000</td><td>Disponible</td></tr>
        <tr><td>Mercedes-Benz Clase C</td><td>Lujo y confort</td><td>$210.000.000</td><td>Disponible</td></tr>
      </tbody>
    </table>
  </section>

  <!-- RENTA -->
  <section id="renta">
    <h2>Autos en Renta</h2>
    <div class="grid">
      <div class="card">
        <h3>SUV Premium</h3>
        <p>Renta diaria en Bogotá, Medellín, Cali y Barranquilla.</p>
        <p class="price">$350.000 / día</p>
      </div>
      <div class="card">
        <h3>Sedán Ejecutivo</h3>
        <p>Ideal para viajes corporativos con chofer opcional.</p>
        <p class="price">$280.000 / día</p>
      </div>
      <div class="card">
        <h3>Deportivo</h3>
        <p>Experiencias de fin de semana en rutas nacionales.</p>
        <p class="price">$600.000 / día</p>
      </div>
    </div>
  </section>

  <!-- GALERÍA -->
  <section id="galeria">
    <h2>Galería de Vehículos</h2>
    <div class="galeria">
      <img src="https://imgs.search.brave.com/tAm4nE3jC_B9n08yZiNhj9cXdMKPBb2x4DuoJ4dCdVQ/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pbWFn/ZXMuY2FyZXhwZXJ0/LmNvbS5hdS9yZXNp/emUvODAwLy0vY21z/L3YxL21lZGlhLzIw/MjQtdG95b3RhLWxh/bmQtY3J1aXNlci1w/cmFkby1wcmltYXJ5/LWltYWdlLmpwZw" alt="Toyota Prado TX">
      <img src="https://imgs.search.brave.com/0i2KDTuTJjeREn_48B1whWwmgz58bONZVqx2ao0i-KU/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9zdGF0/aWMwLmNhcmJ1enpp/bWFnZXMuY29tL3dv/cmRwcmVzcy93cC1j/b250ZW50L3VwbG9h/ZHMvMjAyNC8wNy9w/OTA0MjQ3MjVfaGln/aHJlcy5qcGc_cT00/OSZmaXQ9Y3JvcCZ3/PTM2MCZoPTI0MCZk/cHI9Mg" alt="BMW X4 xDrive">
      <img src="https://imgs.search.brave.com/R5GzU7TUJfdgijmYU3t-jjgMx9Eoli2GLV8na1xWvjw/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9oaXBz/LmhlYXJzdGFwcHMu/Y29tL2htZy1wcm9k/L2ltYWdlcy8yMDIy/LW1lcmNlZGVzLWJl/bnotYy1jbGFzcy0x/MDYtMTYxMzc2NzIw/NS5qcGc_Y3JvcD0x/LjAweHc6MC44NDh4/aDswLDAuMDYzNnho/JnJlc2l6ZT0xMjAw/Oio" alt="Mercedes-Benz Clase C">
       <img src="https://imgs.search.brave.com/tUC57eI8XJQRl3JnfAwSGsd12DZJ-t-ZkxaCUOKYwQM/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9tZWRp/YS5pc3RvY2twaG90/by5jb20vaWQvMjE4/MDQ2ODM5OS9waG90/by9mcm9udC12aWV3/LW9mLXJlZC1mb3Jk/LW11c3RhbmctNTAw/LWd0LXBhcmtlZC1p/bi10aGUtc3RyZWV0/LmpwZz9zPTYxMng2/MTImdz0wJms9MjAm/Yz1rbDNOc2RKa3NV/X1o1a1R1ZU5NeGFv/ZTE1WkV3ekMyYlRf/YWl4ZXU0VWRFPQ" alt="Mercedes-Benz Clase C">
        <img src="https://imgs.search.brave.com/SH4EQg91LSXz5-agiXsdsTXMS6AZEW8F4cvnn3vLAeo/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pbWdk/LmFlcGxjZG4uY29t/LzY2NHgzNzQvbi9j/dy9lYy8xMzc3Njcv/Zm9ydHVuZXItbGVn/ZW5kZXItZXh0ZXJp/b3ItbGVmdC1mcm9u/dC10aHJlZS1xdWFy/dGVyLmpwZWc_aXNp/Zz0wJnE9ODA" alt="Mercedes-Benz Clase C">
         <img src="https://imgs.search.brave.com/07nYkbg_jvGSkdr7G1u557Ed5arh69901tGghBY1FGw/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pbWcu/ZnJlZXBpay5jb20v/cHJlbWl1bS1waG90/by9tb2Rlcm4tYmVh/dXRpZnVsLWF1ZGkt/c3E4LWF1ZGktY29s/b3JzLWFyZS13aGl0/ZS1yZWQtY3JlYXRl/ZC1ieS1haV8xMDAx/ODQwLTEyNzc0Lmpw/Zz9zZW10PWFpc19p/bmNvbWluZyZ3PTc0/MCZxPTgw" alt="Mercedes-Benz Clase C">
         <img src="https://imgs.search.brave.com/RsIbhqE5_Wzb2yvfLB7r4DAuHk6oReXBUlHopu4Wc2g/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9tZWRp/YS5mYXN0ZXN0bGFw/cy5jb20vY2hldnJv/bGV0LWNhbWFyby1n/Ni16bDEtMWxlLmpw/Zz81NTB4MjUwbQ" alt="Mercedes-Benz Clase C">
         <img src="https://imgs.search.brave.com/1IzqaGG6wqRkomyqpVO4bYPPQMwg00Ti-t_sE5QPu40/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9oaXBz/LmhlYXJzdGFwcHMu/Y29tL2htZy1wcm9k/L2ltYWdlcy8yMDI1/LWNhZGlsbGFjLWVz/Y2FsYWRlLTEwNC02/Njk2YjJhMjlhNTQ1/LmpwZz9jcm9wPTF4/dzoxeGg7Y2VudGVy/LHRvcA" alt="Mercedes-Benz Clase C">
      <!-- Añade más imágenes según tu stock -->
    </div>
  </section>

  <!-- VIDEO EXPLICATIVO (1–3 min) -->
  <section id="explicacion">
    <h2>Video explicativo de la página</h2>
    <div class="video-block">
      <p class="meta">Duración recomendada: 1–3 minutos. Presenta navegación, servicios, cobertura nacional y proceso de compra/renta.</p>
      <!-- Opción 1: Archivo local -->
      <video controls poster="poster-explicativo.jpg">
        <source src="C:\Users\c5535\Downloads\William - Negocios.mp4" type="video/mp4"/>
        Tu navegador no soporta el video.
      </video>
      <!-- Opción 2: Embebido, si lo subes a YouTube/Vimeo -->
      <!--
      <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Video explicativo Altiora Car’s" allowfullscreen></iframe>
      -->
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto">
    <h2>Contacto</h2>
    <p>Atendemos a nivel nacional. Tel: +57 321 7554458 • Email: contacto@altioracars.com</p>

    <form id="formulario-contacto" novalidate>
      <label for="nombre">Nombre completo</label>
      <input type="text" id="nombre" name="nombre" required placeholder="Tu nombre"/>

      <label for="correo">Correo electrónico</label>
      <input type="email" id="correo" name="correo" required placeholder="tucorreo@dominio.com"/>

      <label for="telefono">Teléfono</label>
      <input type="tel" id="telefono" name="telefono" placeholder="+57 3XX XXX XXXX"/>

      <label for="servicio">Servicio de interés</label>
      <select id="servicio" name="servicio" required>
        <option value="">Selecciona una opción</option>
        <option value="venta">Venta</option>
        <option value="renta">Renta</option>
        <option value="flotas">Flotas corporativas</option>
        <option value="financiacion">Financiación</option>
      </select>

      <label for="ciudad">Ciudad</label>
      <input type="text" id="ciudad" name="ciudad" placeholder="Ciudad (ej. Barranquilla, Bogotá, Medellín)"/>

      <label for="mensaje">Mensaje</label>
      <textarea id="mensaje" name="mensaje" placeholder="Cuéntanos qué necesitas"></textarea>

      <button type="submit">Enviar solicitud</button>
      <div id="mensaje-confirmacion">¡Gracias! Te contactaremos en menos de 24 horas.</div>
    </form>

    <!-- Mapa / Cobertura (opcional: reemplaza src por tu mapa) -->
    <iframe title="Cobertura nacional Altiora Car's" src="about:blank"></iframe>
  </section>

  <footer>
    <p>Altiora Car’s © 2025 • Venta y renta de vehículos en Colombia</p>
    <p class="footer-small">Operamos en principales ciudades: Bogotá, Medellín, Cali, Barranquilla, Bucaramanga, Cartagena y más.</p>
  </footer>

  <script>
    // Destacar enlace activo en el nav mientras se hace scroll
    const links = document.querySelectorAll('nav a');
    const sections = [...links].map(a => document.querySelector(a.getAttribute('href'))).filter(Boolean);

    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        const id = '#' + entry.target.id;
        const link = document.querySelector('nav a[href="' + id + '"]');
        if(link){
          if(entry.isIntersecting){
            links.forEach(l => l.classList.remove('active'));
            link.classList.add('active');
          }
        }
      });
    }, { root: null, threshold: 0.35 });

    sections.forEach(sec => observer.observe(sec));

    // Envío de formulario sin backend: validación mínima y confirmación visual
    const form = document.getElementById('formulario-contacto');
    const confirmMsg = document.getElementById('mensaje-confirmacion');

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const nombre = form.nombre.value.trim();
      const correo = form.correo.value.trim();
      const servicio = form.servicio.value.trim();

      if(!nombre || !correo || !servicio){
        confirmMsg.style.display = 'block';
        confirmMsg.style.color = '#e67e22';
        confirmMsg.textContent = 'Por favor completa los campos obligatorios.';
        return;
      }
      // Simulación de envío
      setTimeout(() => {
        confirmMsg.style.display = 'block';
        confirmMsg.style.color = '#2ecc71';
        confirmMsg.textContent = '¡Gracias! Te contactaremos en menos de 24 horas.';
        form.reset();
      }, 600);
    });

    // Accesibilidad: enfoque con teclado en navegación
    links.forEach(link => {
      link.addEventListener('focus', () => link.classList.add('active'));
      link.addEventListener('blur', () => link.classList.remove('active'));
    });
  </script>
</body>
</html>

 https://diegocruz-bite.github.io/Altiora-Car-s./
