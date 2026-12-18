<template>
  <section class="hero">
    <div class="shell hero-grid">
      <div class="hero-copy reveal">
        <span class="eyebrow"><span class="eyebrow-dot"></span> Développeur web & formateur</span>
        <h1>Benoît <span class="gradient-text">SAKOTE</span></h1>
        <p class="hero-lead">
          Je conçois, développe et administre des sites web sur mesure — PHP/SQL, WordPress,
          PrestaShop 9, VueJS et automatisations IA — de l'idée initiale jusqu'à la mise en ligne
          et au-delà.
        </p>
        <p class="hero-sub">
          Basé à Ivry-sur-Seine, j'accompagne entreprises et particuliers dans leurs projets
          digitaux et je transmets mon expertise à travers des formations web.
        </p>
        <div class="hero-actions">
          <router-link to="/portfolio" class="btn-solid">
            Voir mes projets <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
          </router-link>
          <router-link to="/contact" class="btn-outline">Me contacter</router-link>
        </div>
        <div class="hero-stats">
          <div><strong>25+</strong><span>Technologies maîtrisées</span></div>
          <div><strong>100%</strong><span>Accompagnement sur mesure</span></div>
        </div>
      </div>

      <div class="hero-visual reveal delay-2">
        <div class="portrait-frame">
          <img src="/benoit.jpg" alt="Portrait de Benoît SAKOTE" width="683" height="683" />
        </div>
        <div class="availability-badge">
          <i class="fa-solid fa-circle" aria-hidden="true"></i> Disponible pour de nouveaux projets
        </div>
      </div>
    </div>
  </section>

  <section class="content-section shell">
    <div class="section-head reveal">
      <div>
        <span class="section-kicker">Expertises</span>
        <h2 class="mt-2 mb-0">Ce que je fais</h2>
      </div>
      <span class="section-index">01 / 03</span>
    </div>

    <div class="feature-grid">
      <router-link to="/services" class="feature-card reveal delay-1">
        <span class="feature-icon"><i class="fa-solid fa-code" aria-hidden="true"></i></span>
        <h3>Développement web</h3>
        <p>Sites performants et responsive en PHP/SQL, WordPress, PrestaShop 9 et VueJS, adaptés à vos objectifs.</p>
        <span class="feature-more">Découvrir <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></span>
      </router-link>

      <router-link to="/services" class="feature-card reveal delay-2">
        <span class="feature-icon"><i class="fa-solid fa-server" aria-hidden="true"></i></span>
        <h3>Administration & hébergement</h3>
        <p>Serveurs VPS, configuration Apache et Nginx, SSL, bases de données et maintenance.</p>
        <span class="feature-more">Découvrir <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></span>
      </router-link>

      <router-link to="/services" class="feature-card reveal delay-3">
        <span class="feature-icon"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></span>
        <h3>Formation & enseignement</h3>
        <p>Apprenez le web à votre rythme : HTML, CSS, JavaScript, PHP, SQL, Python/Django, WordPress et Git.</p>
        <span class="feature-more">Découvrir <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></span>
      </router-link>

      <router-link to="/services" class="feature-card reveal delay-4">
        <span class="feature-icon"><i class="fa-solid fa-wand-magic-sparkles" aria-hidden="true"></i></span>
        <h3>IA & automatisations</h3>
        <p>Claude Code, LM Studio, Make et n8n pour automatiser vos tâches et accélérer vos projets.</p>
        <span class="feature-more">Découvrir <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></span>
      </router-link>
    </div>
  </section>

  <section class="content-section shell">
    <div class="section-head reveal">
      <div>
        <span class="section-kicker">Réalisations</span>
        <h2 class="mt-2 mb-0">Projets à la une</h2>
      </div>
      <span class="section-index">02 / 03</span>
    </div>

    <div class="work-grid">
      <router-link to="/portfolio" class="work-card reveal delay-1">
        <div class="work-media">
          <span class="work-chip">WordPress</span>
          <img src="/conceptys.jpg" alt="Capture d'écran du site Conceptys" loading="lazy" />
        </div>
        <div class="work-body">
          <h3>Conceptys</h3>
          <p>Solutions médicales pour les séniors — une interface claire et accessible.</p>
          <span class="work-link">Voir le portfolio <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></span>
        </div>
      </router-link>

      <router-link to="/portfolio" class="work-card reveal delay-2">
        <div class="work-media">
          <span class="work-chip">PrestaShop</span>
          <img src="/mayette.jpg" alt="Capture d'écran du site Mayette" loading="lazy" />
        </div>
        <div class="work-body">
          <h3>Mayette</h3>
          <p>Boutique en ligne — une solution e-commerce sur mesure.</p>
          <span class="work-link">Voir le portfolio <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></span>
        </div>
      </router-link>

      <router-link to="/portfolio" class="work-card reveal delay-3">
        <div class="work-media">
          <span class="work-chip">C++ · émulation</span>
          <img src="/nulldc4wii.png" alt="Capture d'écran de l'émulateur NullDC4Wii" loading="lazy" />
        </div>
        <div class="work-body">
          <h3>NullDC4Wii</h3>
          <p>Un émulateur Sega Dreamcast porté sur Nintendo Wii, disponible sur GitHub.</p>
          <span class="work-link">Voir le portfolio <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></span>
        </div>
      </router-link>
    </div>

    <div class="text-center mt-4 reveal">
      <router-link to="/portfolio" class="btn-outline">
        Explorer tout le portfolio <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
      </router-link>
    </div>
  </section>

  <div class="shell">
    <div class="cta-band reveal">
      <div>
        <h2>Un projet en tête ?</h2>
        <p>Parlons de vos besoins et trouvons ensemble la solution adaptée.</p>
      </div>
      <router-link to="/contact" class="btn-solid">
        Démarrer la conversation <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
      </router-link>
    </div>
  </div>
</template>
