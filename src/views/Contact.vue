<template>
  <div>
    <header class="page-head shell reveal">
      <span class="page-kicker">Contact</span>
      <h1 class="page-title">Parlons de <span class="gradient-text">votre projet</span></h1>
      <p class="page-lead">
        Une question, une demande de devis ou simplement envie d'échanger ? Je suis à votre
        disposition — écrivez-moi, je vous réponds rapidement.
      </p>
    </header>

    <div class="shell contact-grid">
      <section class="contact-card reveal delay-1">
        <h2>Me contacter</h2>
        <p>Choisissez le moyen qui vous convient le mieux, je serai ravi de vous répondre.</p>

        <ul class="contact-list">
          <li class="contact-row">
            <i class="fa-solid fa-envelope" aria-hidden="true"></i>
            <div>
              <small>Email</small>
              <EmailGenerator />
            </div>
          </li>
          <li class="contact-row">
            <i class="fa-solid fa-phone" aria-hidden="true"></i>
            <div>
              <small>Téléphone</small>
              <a href="tel:+33628330244">+33 6 28 33 02 44</a>
            </div>
          </li>
          <li class="contact-row">
            <i class="fa-brands fa-linkedin-in" aria-hidden="true"></i>
            <div>
              <small>Réseau professionnel</small>
              <a href="https://www.linkedin.com" target="_blank" rel="noopener">LinkedIn</a>
            </div>
          </li>
          <li class="contact-row">
            <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
            <div>
              <small>Localisation</small>
              <span>Ivry-sur-Seine (94), France</span>
            </div>
          </li>
        </ul>

        <div class="d-flex flex-wrap gap-2">
          <a href="mailto:adam050986@yahoo.fr" class="btn-solid">
            <i class="fa-solid fa-paper-plane" aria-hidden="true"></i> Écrire un email
          </a>
          <router-link to="/portfolio" class="btn-outline">Voir mes projets</router-link>
        </div>
      </section>

      <aside class="contact-aside reveal delay-2">
        <div class="availability-badge">
          <i class="fa-solid fa-circle" aria-hidden="true"></i> Disponible pour de nouveaux projets
        </div>
        <h2>Comment puis-je vous aider ?</h2>
        <p>J'accompagne les particuliers et les entreprises sur différents besoins :</p>
        <ul>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> Création ou refonte de site web</li>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> Migration et e-commerce PrestaShop 9</li>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> Administration & hébergement</li>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> Sécurité, SSL et performances</li>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> IA & automatisations (Claude Code, LM Studio, Make/n8n)</li>
          <li><i class="fa-solid fa-check" aria-hidden="true"></i> Formations web personnalisées</li>
        </ul>
        <router-link to="/services" class="btn-outline btn-sm mt-4">Découvrir les services</router-link>
      </aside>
    </div>
  </div>
</template>

<script>
import EmailGenerator from '../components/EmailGenerator.vue'

export default {
  name: 'Contact',
  components: {
    EmailGenerator
  }
}
</script>
