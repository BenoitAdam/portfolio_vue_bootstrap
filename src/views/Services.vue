<template>
  <div>
    <header class="page-head shell reveal">
      <span class="page-kicker">Services</span>
      <h1 class="page-title">Services & <span class="gradient-text">prestations</span></h1>
      <p class="page-lead">
        Du développement PHP/SQL, WordPress et PrestaShop 9 aux automatisations IA (Claude Code, LM
        Studio, Make/n8n), en passant par l'hébergement et la formation de vos équipes : découvrez
        les prestations que je propose.
      </p>
    </header>

    <div class="shell">
      <div class="services-grid">
        <section class="service-card reveal delay-1">
          <div class="service-head">
            <span class="service-icon"><i class="fa-solid fa-server" aria-hidden="true"></i></span>
            <div>
              <h3>Administration de sites web</h3>
              <p>Hébergement, sécurité et maintenance au quotidien.</p>
            </div>
          </div>
          <ul class="check-list">
            <li><strong>Serveurs VPS OVH</strong> : administration de sites hébergés sur des serveurs VPS OVH.</li>
            <li><strong>Apache et Nginx</strong> : configuration des serveurs web Apache et Nginx.</li>
            <li><strong>cPanel</strong> : gestion simple et intuitive de vos sites web.</li>
            <li><strong>Certificats SSL</strong> : des connexions sécurisées pour vos visiteurs.</li>
            <li><strong>Bases de données</strong> : administration efficace via PHPMyAdmin.</li>
          </ul>
        </section>

        <section class="service-card reveal delay-2">
          <div class="service-head">
            <span class="service-icon"><i class="fa-solid fa-code" aria-hidden="true"></i></span>
            <div>
              <h3>Développement</h3>
              <p>Des fonctionnalités fiables, sécurisées et utiles au quotidien.</p>
            </div>
          </div>
          <ul class="check-list">
            <li><strong>Développement sur mesure</strong> : Conception de sites web, d'applications web et de CRM codés sur mesure.</li>
            <li><strong>Paiement par carte bleue</strong> : intégration de solutions de paiement sécurisées, conformes aux normes de l'industrie.</li>
            <li><strong>Google reCAPTCHA</strong> : protection des formulaires contre les bots et le spam, sans dégrader l'expérience utilisateur.</li>
          </ul>
        </section>

        <section class="service-card reveal delay-3">
          <div class="service-head">
            <span class="service-icon"><i class="fa-solid fa-layer-group" aria-hidden="true"></i></span>
            <div>
              <h3>CMS</h3>
              <p>Des sites faciles à administrer, adaptés à votre activité.</p>
            </div>
          </div>
          <ul class="check-list">
            <li><strong>WordPress</strong> : création, personnalisation et gestion de sites vitrines ou éditoriaux.</li>
            <li><strong>PrestaShop</strong> : mise en place et personnalisation de boutiques en ligne, avec migration si besoin.</li>
            <li><strong>Drupal</strong> : développement et évolution de sites robustes et structurés.</li>
          </ul>
        </section>

        <section class="service-card reveal delay-4">
          <div class="service-head">
            <span class="service-icon"><i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i></span>
            <div>
              <h3>Référencement Google (SEO)</h3>
              <p>Améliorer la visibilité de votre site et suivre ses performances.</p>
            </div>
          </div>
          <ul class="check-list">
            <li><strong>Google Search Console</strong> : suivi de l'indexation, analyse des performances et correction des erreurs d'exploration.</li>
            <li><strong>Intégration CMS</strong> : bonnes pratiques SEO intégrées directement dans WordPress, PrestaShop ou Drupal.</li>
            <li><strong>Amélioration avec l'IA</strong> : aide à l'analyse, optimisation des contenus et gain de temps sur les tâches SEO.</li>
          </ul>
        </section>

        <section class="service-card reveal delay-5">
          <div class="service-head">
            <span class="service-icon"><i class="fa-brands fa-git-alt" aria-hidden="true"></i></span>
            <div>
              <h3>Front-end</h3>
              <p>Des interfaces modernes, claires et responsives.</p>
            </div>
          </div>
          <ul class="check-list">
            <li><strong>VueJS / Bootstrap</strong> : interfaces modernes et responsives.</li>
            <li><strong>jQuery / Ajax</strong> : interactions et échanges asynchrones.</li>
            <li><strong>Git</strong> : suivi des versions et travail collaboratif.</li>
          </ul>
        </section>
      </div>

      <div class="services-banner reveal">
        <img src="/code.jpg" alt="" aria-hidden="true" loading="lazy" />
        <div>
          <span class="section-kicker">Du code au déploiement</span>
          <p class="mt-3 mb-0">
            <strong>Je prends en charge votre projet web de bout en bout</strong> : conception,
            développement, mise en ligne, sécurité et transmission des compétences.
          </p>
        </div>
      </div>

      <section class="service-card service-card--full reveal">
        <div class="service-head">
          <span class="service-icon"><i class="fa-solid fa-wand-magic-sparkles" aria-hidden="true"></i></span>
          <div>
            <h3>IA & automatisations</h3>
            <p>Des outils intelligents pour gagner du temps sans sacrifier la qualité.</p>
          </div>
        </div>

        <div class="training-grid">
          <div class="training-group">
            <h4><i class="fa-solid fa-code" aria-hidden="true"></i> Claude Code</h4>
            <ul class="check-list">
              <li><strong>Assistant de développement</strong> : génération, revue et refactorisation de code.</li>
              <li><strong>Itérations rapides</strong> : faire évoluer un projet plus sereinement.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-solid fa-microchip" aria-hidden="true"></i> LM Studio</h4>
            <ul class="check-list">
              <li><strong>Modèles locaux</strong> : expérimenter l'IA en toute confidentialité.</li>
              <li><strong>Cas d'usage</strong> : tester des solutions adaptées à votre activité.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-solid fa-diagram-project" aria-hidden="true"></i> Make / n8n</h4>
            <ul class="check-list">
              <li><strong>Automatisation</strong> : connecter vos outils et supprimer les tâches répétitives.</li>
              <li><strong>Workflows sur mesure</strong> : des processus simples à maintenir.</li>
            </ul>
          </div>
        </div>
      </section>

      <section class="service-card service-card--full reveal">
        <div class="service-head">
          <span class="service-icon"><i class="fa-solid fa-graduation-cap" aria-hidden="true"></i></span>
          <div>
            <h3>Enseignement & formation</h3>
            <p>Des cours concrets et progressifs, adaptés à votre niveau et à vos objectifs.</p>
          </div>
        </div>

        <div class="training-grid">
          <div class="training-group">
            <h4><i class="fa-solid fa-code" aria-hidden="true"></i> Développement web</h4>
            <ul class="check-list">
              <li><strong>HTML / CSS / JavaScript</strong> : les bases du front-end, avec des projets pratiques.</li>
              <li><strong>Bootstrap / VueJS</strong> : construire des interfaces modernes et responsives.</li>
              <li><strong>jQuery / Ajax</strong> : ajouter des interactions riches côté navigateur.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-solid fa-magnifying-glass-chart" aria-hidden="true"></i> Formation Web</h4>
            <ul class="check-list">
              <li><strong>SEO</strong> : optimiser votre site et améliorer votre visibilité en ligne.</li>
              <li><strong>UI / UX</strong> : concevoir des interfaces intuitives et agréables.</li>
              <li><strong>Git</strong> : versionner et collaborer sur vos projets.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-solid fa-database" aria-hidden="true"></i> Formation PHP & SQL</h4>
            <ul class="check-list">
              <li><strong>PHP</strong> : créer des applications web dynamiques.</li>
              <li><strong>SQL</strong> : maîtriser les requêtes pour manipuler vos données.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-brands fa-wordpress" aria-hidden="true"></i> Formation WordPress</h4>
            <ul class="check-list">
              <li><strong>Création de thèmes</strong> : des thèmes sur mesure pour vos besoins.</li>
              <li><strong>Gestion de contenu</strong> : administrer votre site en toute autonomie.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-brands fa-drupal" aria-hidden="true"></i> Formation Drupal</h4>
            <ul class="check-list">
              <li><strong>Développement Drupal</strong> : créer des sites robustes et évolutifs.</li>
              <li><strong>Modules et thèmes</strong> : installer et configurer vos personnalisations.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-solid fa-shop" aria-hidden="true"></i> Formation PrestaShop 9</h4>
            <ul class="check-list">
              <li><strong>Boutique en ligne</strong> : créer et personnaliser votre e-commerce.</li>
              <li><strong>Migration</strong> : faire évoluer un site PrestaShop existant.</li>
            </ul>
          </div>
          <div class="training-group">
            <h4><i class="fa-brands fa-python" aria-hidden="true"></i> Formation Python & Django</h4>
            <ul class="check-list">
              <li><strong>Programmation Python</strong> : les bases et leurs applications concrètes.</li>
              <li><strong>Django</strong> : développer des applications web structurées.</li>
              <li><strong>Projets pratiques</strong> : mettre vos compétences en œuvre immédiatement.</li>
            </ul>
          </div>
        </div>
      </section>

      <div class="cta-band reveal">
        <div>
          <h2>Besoin d'une prestation ou d'une formation ?</h2>
          <p>Échangeons sur votre projet et définissons ensemble l'accompagnement adapté.</p>
        </div>
        <router-link to="/contact" class="btn-solid">
          Demander un devis <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
        </router-link>
      </div>
    </div>
  </div>
</template>
