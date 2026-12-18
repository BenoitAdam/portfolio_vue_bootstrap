<template>
  <div>
    <header class="page-head shell reveal">
      <span class="page-kicker">Profil</span>
      <h1 class="page-title">Mon <span class="gradient-text">parcours</span></h1>
      <p class="page-lead">
        Développeur web et formateur, je réunis la technique et la pédagogie pour créer des sites
        qui durent — et pour transmettre les compétences qui permettent de les faire vivre.
      </p>
    </header>

    <div class="shell cv-layout">
      <aside class="cv-side reveal delay-1">
        <h2 class="h4 mb-3">À propos</h2>
        <p>
          J'interviens sur l'ensemble d'un projet digital : conception, développement,
          hébergement, sécurisation et formation des utilisateurs.
        </p>
        <p>
          Mon parcours m'a conduit du développement de jeux et d'émulateurs à la création de sites
          web pour des entreprises variées.
        </p>
        <p>
          Ma stack couvre aujourd'hui PHP 7/8, WordPress, PrestaShop 9, VueJS, Drupal, Python/Django,
          MySQL et Git. J'intègre également l'IA et les automatisations (Claude Code, LM Studio,
          Make/n8n) dans mes projets comme dans ma formation continue.
        </p>
        <ul class="footer-links mt-4 mb-4">
          <li><i class="fa-solid fa-code me-2" style="color: var(--accent-2)"></i> Développement web</li>
          <li><i class="fa-solid fa-server me-2" style="color: var(--accent-2)"></i> Administration & hébergement</li>
          <li><i class="fa-solid fa-wand-magic-sparkles me-2" style="color: var(--accent-2)"></i> IA & automatisations</li>
          <li><i class="fa-solid fa-graduation-cap me-2" style="color: var(--accent-2)"></i> Formation & enseignement</li>
        </ul>
        <a href="/cv-benoit-sakote.pdf" class="btn-solid" download>
          <i class="fa-solid fa-download" aria-hidden="true"></i> Télécharger le CV
        </a>
      </aside>

      <div class="cv-viewer reveal delay-2">
        <iframe src="/cv-benoit-sakote.pdf" title="CV de Benoît SAKOTE">
          Ce navigateur ne supporte pas l'affichage des PDF.
        </iframe>
      </div>
    </div>
  </div>
</template>
