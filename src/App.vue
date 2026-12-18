<template>
  <nav class="site-nav navbar navbar-expand-lg navbar-dark">
    <div class="shell nav-inner">
      <router-link class="brand" to="/">
        <span class="brand-mark">BS</span>
        <span class="brand-text">Benoît <span>SAKOTE</span></span>
      </router-link>

      <button
        class="navbar-toggler nav-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNav"
        aria-controls="navbarNav"
        aria-expanded="false"
        aria-label="Ouvrir le menu"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav nav-links">
          <li class="nav-item"><router-link class="nav-link" to="/">Accueil</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="/services">Services</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="/portfolio">Portfolio</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="/profile">Profil</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="/contact">Contact</router-link></li>
        </ul>
        <router-link to="/contact" class="nav-cta">
          Parlons ensemble <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
        </router-link>
      </div>
    </div>
  </nav>

  <main class="site-main">
    <router-view></router-view>
  </main>

  <footer class="site-footer">
    <div class="shell">
      <div class="footer-grid">
        <div class="footer-about">
          <router-link class="brand" to="/">
            <span class="brand-mark">BS</span>
            <span class="brand-text">Benoît <span>SAKOTE</span></span>
          </router-link>
          <p class="mt-3 mb-0">
            Développeur web et formateur. Je conçois, développe et fais évoluer des sites web
            performants, tout en transmettant mes connaissances.
          </p>
        </div>

        <div class="footer-col">
          <h5>Navigation</h5>
          <ul class="footer-links">
            <li><router-link to="/services">Services</router-link></li>
            <li><router-link to="/portfolio">Portfolio</router-link></li>
            <li><router-link to="/profile">Mon profil</router-link></li>
            <li><router-link to="/contact">Contact</router-link></li>
          </ul>
        </div>

        <div class="footer-col">
          <h5>Restons en contact</h5>
          <ul class="footer-links">
            <li><a href="mailto:adam050986@yahoo.fr">adam050986@yahoo.fr</a></li>
            <li><a href="tel:+33628330244">+33 6 28 33 02 44</a></li>
            <li><a href="https://github.com/BenoitAdam" target="_blank" rel="noopener">GitHub</a></li>
            <li><a href="https://www.linkedin.com" target="_blank" rel="noopener">LinkedIn</a></li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <span>&copy; 2026 Benoît SAKOTE. Tous droits réservés.</span>
        <span>
          <router-link to="/mentions">Mentions légales</router-link>
          <span class="mx-2">·</span>
          <a href="#">Retour en haut <i class="fa-solid fa-arrow-up" aria-hidden="true"></i></a>
        </span>
      </div>
    </div>
  </footer>
</template>
