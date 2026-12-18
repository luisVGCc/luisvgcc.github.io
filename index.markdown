---
layout: portfolio
title: Tienda de componentes electrónicos
---

<section class="shop-hero">
  <div class="hero-content">
    <span class="hero-label">COMPONENTES ELECTRÓNICOS</span>

    <h1>
      Todo para tus
      <span>proyectos electrónicos.</span>
    </h1>

    <p>
      Explora nuestra selección de componentes, sensores,
      módulos de desarrollo y equipos para automatización.
    </p>

    <a href="#proyectos" class="button">
      Explorar catálogo
    </a>
  </div>

  <div class="hero-decoration">
    <div class="circuit-circle">⚡</div>
    <span>TECH COMPONENTS</span>
    <small>Electrónica · Automatización · IoT</small>
  </div>
</section>

<section id="sobre-mi" class="shop-intro">
  <span class="section-label">NUESTRA TIENDA</span>
  <h2 class="section-title">Tecnología para construir tus ideas</h2>

  <p class="section-text">
    Encuentra componentes para prototipos, proyectos académicos,
    sistemas embebidos y aplicaciones de automatización industrial.
  </p>
</section>

<section id="proyectos" class="catalog-section">

  <div class="catalog-heading">
    <div>
      <span class="section-label">CATÁLOGO</span>
      <h2 class="section-title">Nuestros productos</h2>
    </div>

    <span class="product-count">06 PRODUCTOS</span>
  </div>
  <div class="catalog-search">
  <input
    type="search"
    id="product-search"
    placeholder="Buscar componentes electrónicos..."
    aria-label="Buscar productos"
    autocomplete="off"
  >
  </div>

  <div class="quote-cart">
  <span>Mi solicitud de cotización</span>
  <span class="cart-counter">
    <span id="cart-count">0</span> productos
  </span>
</div>

  <div class="filter-buttons" aria-label="Filtrar productos">
  <button class="filter-button active" data-filter="all" type="button">Todos</button>
  <button class="filter-button" data-filter="desarrollo" type="button">Desarrollo</button>
  <button class="filter-button" data-filter="iot" type="button">IoT</button>
  <button class="filter-button" data-filter="sensores" type="button">Sensores</button>
  <button class="filter-button" data-filter="automatizacion" type="button">Automatización</button>
  <button class="filter-button" data-filter="visualizacion" type="button">Visualización</button>
  </div>



  <div class="product-grid">

    <article class="product-card" data-category="desarrollo">
      <<div class="product-visual">
  <img src="{{ '/assets/images/products/esp32-devkit.webp' | relative_url }}"
       alt="Placa de desarrollo ESP32 DevKit"
       loading="lazy">
  <span class="product-category">IOT</span>
</div>

      <div class="product-info">
        <span class="product-code">MOD-001</span>
        <h3>Arduino UNO R3</h3>
        <p>
          Placa de desarrollo para prototipos electrónicos,
          control y automatización.
        </p>

        <div class="product-footer">
        <strong>Consultar precio</strong>
        <div class="product-actions">
        <button
        class="product-button add-to-quote"
        type="button"
        data-name="Arduino UNO R3"
        data-code="MOD-001"
        >
      + Agregar
    </button>

    <a href="#contacto" class="product-button">Consultar ↗</a>
  </div>
</div>
    </article>

    <article class="product-card" data-category="iot">
      <div class="product-visual visual-purple">
        <span class="product-icon">◈</span>
        <span class="product-category">IOT</span>
      </div>

      <div class="product-info">
        <span class="product-code">MOD-002</span>
        <h3>ESP32 DevKit</h3>
        <p>
          Módulo de desarrollo con conectividad Wi-Fi y Bluetooth
          para aplicaciones IoT.
        </p>

        <div class="product-footer">
          <strong>Consultar precio</strong>
          <a href="#contacto" class="product-button">Consultar ↗</a>
        </div>
      </div>
    </article>

    <article class="product-card" data-category="sensores">
      <div class="product-visual visual-orange">
        <span class="product-icon">◉</span>
        <span class="product-category">SENSORES</span>
      </div>

      <div class="product-info">
        <span class="product-code">SEN-001</span>
        <h3>Sensor ultrasónico HC-SR04</h3>
        <p>
          Sensor de distancia para medición y detección
          de objetos.
        </p>

        <div class="product-footer">
          <strong>Consultar precio</strong>
          <a href="#contacto" class="product-button">Consultar ↗</a>
        </div>
      </div>
    </article>

    <article class="product-card" data-category="sensores">
      <div class="product-visual visual-green">
        <span class="product-icon">⌁</span>
        <span class="product-category">SENSORES</span>
      </div>

      <div class="product-info">
       <div class="product-visual">
  <img src="{{ '/assets/images/products/hc-sr04.webp' | relative_url }}"
       alt="Sensor ultrasónico HC-SR04"
       loading="lazy">
  <span class="product-category">SENSORES</span>
</div>

        <div class="product-footer">
          <strong>Consultar precio</strong>
          <a href="#contacto" class="product-button">Consultar ↗</a>
        </div>
      </div>
    </article>

    <article class="product-card" data-category="automatizacion">
      <div class="product-visual visual-red">
        <span class="product-icon">▤</span>
        <span class="product-category">AUTOMATIZACIÓN</span>
      </div>

      <div class="product-info">
        <span class="product-code">AUT-001</span>
        <h3>Módulo relé de 5 V</h3>
        <p>
          Módulo de conmutación para controlar cargas
          mediante sistemas electrónicos.
        </p>

        <div class="product-footer">
          <strong>Consultar precio</strong>
          <a href="#contacto" class="product-button">Consultar ↗</a>
        </div>
      </div>
    </article>

    <article class="product-card" data-category="visualizacion">
      <div class="product-visual visual-cyan">
        <span class="product-icon">▦</span>
        <span class="product-category">VISUALIZACIÓN</span>
      </div>

      <div class="product-info">
      <div class="product-visual">
  <img src="{{ '/assets/images/products/lcd-16x2.webp' | relative_url }}"
       alt="Pantalla LCD alfanumérica 16 por 2"
       loading="lazy">
  <span class="product-category">VISUALIZACIÓN</span>
</div>

        <div class="product-footer">
          <strong>Consultar precio</strong>
          <a href="#contacto" class="product-button">Consultar ↗</a>
        </div>
      </div>
    </article>

  </div>
  <script>

document.addEventListener("DOMContentLoaded", () => {
  const buttons = document.querySelectorAll(".filter-button");
  const products = document.querySelectorAll(".product-card");
  const searchInput = document.querySelector("#product-search");

  let selectedCategory = "all";

  function applyFilters() {
    const searchText = searchInput.value
      .trim()
      .toLowerCase();

    products.forEach((product) => {
      const category = product.dataset.category;

      const productText = product.textContent.toLowerCase();

      const matchesCategory =
        selectedCategory === "all" ||
        category === selectedCategory;

      const matchesSearch =
        productText.includes(searchText);

      product.hidden = !(matchesCategory && matchesSearch);
    });
  }

  buttons.forEach((button) => {
    button.addEventListener("click", () => {
      selectedCategory = button.dataset.filter;

      buttons.forEach((item) => {
        const active = item === button;
        item.classList.toggle("active", active);
        item.setAttribute("aria-pressed", String(active));
      });

      applyFilters();
    });
  });

  searchInput.addEventListener("input", applyFilters);
});

</script>
</section>

<section id="tecnologias" class="categories-section">
  <span class="section-label">EXPLORA</span>
  <h2 class="section-title">Categorías</h2>

  <div class="category-grid">
    <div class="category-item">
      <span>⌘</span>
      <h3>Desarrollo</h3>
      <p>Arduino y microcontroladores</p>
    </div>

    <div class="category-item">
      <span>◉</span>
      <h3>Sensores</h3>
      <p>Medición y adquisición de datos</p>
    </div>

    <div class="category-item">
      <span>⚙</span>
      <h3>Automatización</h3>
      <p>Control y electrónica industrial</p>
    </div>

    <div class="category-item">
      <span>⌁</span>
      <h3>Conectividad</h3>
      <p>Comunicación y módulos IoT</p>
    </div>
  </div>
</section>

<section id="contacto" class="contact-section">
  <span class="section-label">¿NECESITAS UN COMPONENTE?</span>
  <h2 class="section-title">Hablemos de tu proyecto.</h2>

  <p class="section-text">
    Contáctanos para consultar precios, disponibilidad
    y especificaciones técnicas de los productos.
  </p>

  <a class="button" href="https://github.com/luisVGCc">
    Contactar ↗
  </a>
</section>

