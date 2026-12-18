<template>
  <div>
    <header class="page-head shell reveal">
      <span class="page-kicker">Portfolio</span>
      <h1 class="page-title">Mes <span class="gradient-text">réalisations</span></h1>
      <p class="page-lead">
        Sites web, outils de développement et créations techniques : voici un aperçu des projets
        que j'ai menés, seuls ou pour des clients.
      </p>
    </header>

    <div class="shell">
      <section
        v-for="(category, index) in categories"
        :key="category.title"
        class="work-section"
      >
        <div class="section-head reveal">
          <div>
            <span class="section-kicker">{{ category.kicker }}</span>
            <h2 class="mt-2 mb-0">{{ category.title }}</h2>
          </div>
          <span class="section-index">
            {{ String(index + 1).padStart(2, '0') }} / {{ String(categories.length).padStart(2, '0') }}
          </span>
        </div>

        <div class="work-grid">
          <article
            v-for="(project, i) in category.projects"
            :key="project.title"
            class="work-card reveal"
            :class="`delay-${(i % 3) + 1}`"
          >
            <div class="work-media">
              <span class="work-chip">{{ project.tag }}</span>
              <img :src="project.image" :alt="project.alt" loading="lazy" />
            </div>
            <div class="work-body">
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <a
                v-if="project.link"
                :href="project.link"
                class="work-link"
                target="_blank"
                rel="noopener noreferrer"
              >
                {{ project.cta || 'Voir le projet' }}
                <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
              </a>
              <span v-else class="work-note">
                <i class="fa-solid fa-circle-info" aria-hidden="true"></i> Projet personnel
              </span>
            </div>
          </article>
        </div>
      </section>

      <div class="cta-band reveal">
        <div>
          <h2>Vous avez un projet similaire ?</h2>
          <p>Je serais ravi de discuter de votre idée et de la concrétiser avec vous.</p>
        </div>
        <router-link to="/contact" class="btn-solid">
          Me contacter <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
const categories = [
  {
    title: 'Sites Web',
    kicker: 'Création & intégration',
    projects: [
      {
        title: 'Allonavette',
        description: 'Service de navette et de VTC.',
        image: '/allonavette.jpg',
        alt: "Capture d'écran du site Allonavette",
        tag: 'WordPress',
        link: 'https://www.allonavette.fr/',
        cta: 'Voir le site'
      },
      {
        title: 'Conceptys',
        description: 'Solutions médicales pour les séniors.',
        image: '/conceptys.jpg',
        alt: "Capture d'écran du site Conceptys",
        tag: 'WordPress',
        link: 'https://conceptys-france.com/',
        cta: 'Voir le site'
      },
      {
        title: 'Kazuo',
        description: 'Mobilier design contemporain.',
        image: '/kazuo.jpg',
        alt: "Capture d'écran du site Kazuo",
        tag: 'WordPress',
        link: 'https://kazuo.fr/',
        cta: 'Voir le site'
      },
      {
        title: 'Enter Law',
        description: 'Droit & juridique.',
        image: '/enter-law.png',
        alt: "Capture d'écran du site Enter Law",
        tag: 'WordPress',
        link: 'https://enter-law.com/',
        cta: 'Voir le site'
      },
      {
        title: 'AIRFITEC',
        description: 'Travaux & énergies renouvelables.',
        image: '/airfitec.png',
        alt: "Capture d'écran du site AIRFITEC",
        tag: 'WordPress',
        link: 'https://airfitec.fr/',
        cta: 'Voir le site'
      },
      {
        title: 'Mayette',
        description: 'Boutique en ligne.',
        image: '/mayette.jpg',
        alt: "Capture d'écran du site Mayette",
        tag: 'PrestaShop',
        link: 'https://mayette.fr',
        cta: 'Voir le site'
      }
    ]
  },
  {
    title: "Développement d'émulateur",
    kicker: 'Génie logiciel',
    projects: [
      {
        title: 'NullDC4Wii',
        description: 'Émulateur Sega Dreamcast porté sur Nintendo Wii.',
        image: '/nulldc4wii.png',
        alt: "Capture d'écran de l'émulateur NullDC4Wii",
        tag: 'C++ · Wii',
        link: 'https://github.com/BenoitAdam/nullDC4Wii',
        cta: 'Voir le code'
      }
    ]
  },
  {
    title: 'Plateformes de développement',
    kicker: 'Open source & partage',
    projects: [
      {
        title: 'GitHub',
        description: 'Mon profil et les différents projets que j\'y publie.',
        image: '/github.png',
        alt: "Capture d'écran du profil GitHub",
        tag: 'Git · Open source',
        link: 'https://github.com/BenoitAdam',
        cta: 'Voir le profil'
      },
      {
        title: 'CodePen',
        description: 'Mes expérimentations front-end.',
        image: '/codepen.png',
        alt: "Capture d'écran du profil CodePen",
        tag: 'HTML · CSS · JS',
        link: 'https://codepen.io/adam0509',
        cta: 'Voir le profil'
      }
    ]
  },
  {
    title: 'Conception de maps 3D',
    kicker: 'GoldSource · Source Engine · Unity',
    projects: [
      {
        title: 'Course Ballistic NG',
        description: "Course tracée dans le jeu puis ajout d'assets sur Unity.",
        image: '/wipeout.jpg',
        alt: 'Capture d’une course dans Ballistic NG',
        tag: 'Unity'
      },
      {
        title: 'Skyfall Island',
        description: 'Inspiré du film James Bond « Skyfall » et de l’île abandonnée Ha-Shima.',
        image: '/skyfall.jpg',
        alt: "Capture de la map Skyfall Island",
        tag: 'Goldeneye Source'
      },
      {
        title: 'Chicago',
        description: 'Carte multijoueur pour le mod Goldeneye Source.',
        image: '/chicago.jpg',
        alt: 'Capture de la map Chicago',
        tag: 'Goldeneye Source'
      },
      {
        title: 'Mangashop',
        description: 'Carte multijoueur avec multiples systèmes d’entités.',
        image: '/mangashop.jpg',
        alt: 'Capture de la map Mangashop',
        tag: 'Counter-Strike:GO'
      },
      {
        title: 'Usine Tech',
        description: 'Gagnante du concours organisé par le Site Du Zéro (OpenClassrooms).',
        image: '/usinetech.jpg',
        alt: 'Capture de la map Usine Tech',
        tag: 'Half-Life · GoldSource'
      },
      {
        title: "Niveau dans l'espace",
        description: 'Moteur propriétaire « Spark » développé par Unknown Worlds (Subnautica).',
        image: '/nancy_veil.jpg',
        alt: "Capture d'un niveau spatial",
        tag: 'Moteur Spark'
      }
    ]
  }
]
</script>
