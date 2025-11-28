<script setup></script>

<template>
  <!DOCTYPE html>
  <html lang="fr">
    <head>
      <meta charset="UTF-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />
      <title>Pierre Colin - Portfolio</title>
      <link rel="stylesheet" href="style.css" />
    </head>
    <body>
      <!-- HEADER -->

      <!-- HERO -->
      <section id="hero">
        <h2>Bonjour, je suis Pierre Colin</h2>
        <p>
          Passionné par l'infrastructure informatique, la sécurité réseau et l'administration
          système. Mon objectif : devenir expert en solutions d'infrastructure et contribuer à la
          transformation digitale.
        </p>
        <a href="#contact" class="btn">Me Contacter</a>
      </section>

      <!-- SOFT SKILLS -->
      <section id="softskill">
        <h2>SoftSkills</h2>
        <div class="skills-container">
          <div class="skill-card">
            <h3>Travail en équipe</h3>
            <ul>
              <li>Partager mes connaissances</li>
              <li>Bonne communication</li>
            </ul>
          </div>
          <div class="skill-card">
            <h3>Qualités personnelles</h3>
            <ul>
              <li>Curiosité : Veille constante sur les nouvelles menaces</li>
              <li>Rigueur : Attention aux détails et méthodologie stricte</li>
              <li>Résilience au stress : Garder son calme lors d'incidents critiques</li>
              <li>Éthique : Intégrité et respect de la confidentialité</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- À PROPOS -->
      <section id="apropos">
        <h2>À propos de moi</h2>
        <p>
          Salut, moi c'est Pierre COLIN ! Actuellement en BTS SIO option SISR, je suis passionné par
          l'infrastructure informatique, la sécurité réseau et l'administration système. Mon
          objectif est de devenir un expert en solutions d'infrastructure et de contribuer à la
          transformation digitale des entreprises.
        </p>
        <p>Mes atouts : Motivé, Curieux, Dynamique, Esprit d'équipe, Autonome</p>
      </section>

      <!-- PROJETS -->
      <section id="realisation">
        <h2>Projets</h2>
        <div class="projects-container">
          <div class="project">
            <h3>Portfolio</h3>
            <p>Création de mon Portfolio personnel en HTML et CSS.</p>
            <a href="#contact" class="btn">Me Contacter</a>
          </div>
          <div class="project">
            <h3>Projet Réseau</h3>
            <p>Configuration d’un réseau d’entreprise sécurisé (DHCP, DNS, VLAN, Firewall).</p>
            <a href="#contact" class="btn">En savoir plus</a>
          </div>
        </div>
      </section>

      <!-- TECHNOLOGIES -->
      <section id="technologie">
        <h2>Technologies</h2>
        <div class="skills-container">
          <div class="skill-card">
            <h3>Hardware</h3>
            <ul>
              <li>Montage de serveurs</li>
              <li>Installation de composants</li>
            </ul>
          </div>
          <div class="skill-card">
            <h3>Software</h3>
            <ul>
              <li>HTML, CSS, Python, JavaScript, SQL</li>
              <li>Bash, Shell, PowerShell</li>
            </ul>
          </div>
          <div class="skill-card">
            <h3>Réseaux</h3>
            <ul>
              <li>Cisco : Packet Tracer</li>
              <li>Configuration TCP/IP, DNS, DHCP, Firewall, VLAN</li>
              <li>Linux et Windows Server</li>
              <li>Sécurité réseau, GLPI, PFSENSE</li>
              <li>Virtualisation : VMware, Hyper-V, VirtualBox</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact">
        <h2>Contact</h2>
        <div class="contact-item">
          <div class="contact-icon"></div>
          <a href="https://www.linkedin.com/in/pierre-colin-503163314/" target="_blank" class="btn"
            >LinkedIn</a
          >
        </div>
        <div class="contact-item">
          <div class="contact-icon"></div>
          <a href="https://github.com/Baltimore67" target="_blank" class="btn">GitHub</a>
        </div>
      </section>

      <!-- FOOTER -->
    </body>
  </html>
</template>

<style>
/* Importation des polices de Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@600&family=Poppins:wght@400;600&display=swap');

/* Définition des variables globales pour les couleurs, rayon des coins, etc. */
:root {
  --bg: #0d1117; /* Fond sombre de la page */
  --card: rgba(27, 31, 59, 0.6); /* Fond semi-transparent des cartes */
  --accent1: #00ffff; /* Couleur cyan pour les accents */
  --accent2: #8b5cf6; /* Couleur violette pour les accents */
  --text: #e6eef6; /* Couleur du texte principal (gris clair) */
  --muted: #a3b3c2; /* Couleur des éléments secondaires (gris clair) */
  --radius: 16px; /* Rayon des coins arrondis */
}

/* Style global du corps de la page */
body {
  margin: 0; /* Supprimer la marge par défaut du body */
  font-family: 'Poppins', sans-serif; /* Police principale */
  background: linear-gradient(135deg, #0d1117, #1b1f3b); /* Dégradé de fond du body */
  color: var(--text); /* Couleur du texte */
  padding: 0; /* Supprimer le padding par défaut */
}

/* Style du header : entête de la page */
header {
  display: flex; /* Flexbox pour disposer les éléments horizontalement */
  justify-content: space-between; /* Espacer les éléments (titre et menu) */
  align-items: center; /* Centrer verticalement les éléments */
  padding: 20px 50px; /* Espacement autour du contenu */
  background: rgba(27, 31, 59, 0.8); /* Fond semi-transparent pour le header */
  box-shadow: 0 0 20px rgba(139, 92, 246, 0.2); /* Ombre douce pour un effet de profondeur */
  position: sticky; /* Rendre le header collant en haut lors du défilement */
  top: 0; /* Fixer le header en haut de la page */
  z-index: 10; /* S'assurer que le header soit toujours au-dessus des autres éléments */
}

/* Style du titre dans le header */
header h1 {
  font-family: 'Orbitron', sans-serif; /* Police futuriste pour le titre */
  color: var(--accent1); /* Couleur cyan pour le titre */
  font-size: 2rem; /* Taille du titre */
}

/* Style de la liste de navigation dans le header */
#navbar ul {
  list-style: none; /* Supprimer les puces de la liste */
  display: flex; /* Disposer les éléments en ligne avec Flexbox */
  gap: 20px; /* Espacement entre les éléments */
  margin: 0; /* Supprimer la marge par défaut */
  padding: 0; /* Supprimer le padding par défaut */
}

/* Style de chaque élément de la liste dans la navigation */
#navbar li {
  display: inline-block; /* Disposer les éléments de la liste en ligne */
}

/* Style des liens dans la navigation */
#navbar a.nav-link {
  text-decoration: none; /* Supprimer le soulignement des liens */
  color: var(--muted); /* Couleur grise claire pour les liens */
  font-weight: 600; /* Mettre les liens en gras */
  padding: 10px 16px; /* Espacement autour des liens */
  border-radius: 10px; /* Coins arrondis pour les liens */
  transition: all 0.3s; /* Ajouter une transition douce pour les effets de survol */
}

/* Effet de survol sur les liens de la navigation */
#navbar a.nav-link:hover {
  background: linear-gradient(
    90deg,
    var(--accent2),
    var(--accent1)
  ); /* Dégradé de couleurs lors du survol */
  color: #0d1117; /* Changer la couleur du texte en noir au survol */
  box-shadow: 0 0 15px var(--accent1); /* Ajouter une ombre cyan au survol */
}

/* Style de la section "Hero" */
#hero {
  display: flex; /* Utilisation de Flexbox pour aligner les éléments */
  flex-direction: column; /* Disposer les éléments en colonne */
  align-items: center; /* Centrer horizontalement les éléments */
  justify-content: center; /* Centrer verticalement les éléments */
  padding: 120px 20px; /* Espacement autour du contenu */
  text-align: center; /* Centrer le texte */
}

/* Style du titre dans la section "Hero" */
#hero h2 {
  font-family: 'Orbitron', sans-serif; /* Police futuriste pour le titre */
  color: var(--accent1); /* Couleur cyan pour le titre */
  font-size: 2.5rem; /* Taille du titre */
  margin-bottom: 15px; /* Marge sous le titre */
}

/* Style du texte dans la section "Hero" */
#hero p {
  color: var(--muted); /* Texte gris clair */
  font-size: 1.1rem; /* Taille du texte */
  max-width: 650px; /* Limiter la largeur du texte pour une meilleure lisibilité */
}

/* Style général des boutons */
.btn {
  display: inline-block; /* Rendre le bouton un élément en ligne */
  margin-top: 15px; /* Espacement au-dessus du bouton */
  padding: 12px 25px; /* Espacement interne du bouton */
  background: linear-gradient(
    90deg,
    var(--accent2),
    var(--accent1)
  ); /* Dégradé de fond du bouton */
  color: #0d1117; /* Couleur du texte du bouton */
  font-weight: 600; /* Texte en gras pour le bouton */
  border-radius: var(--radius); /* Coins arrondis */
  cursor: pointer; /* Changer le curseur pour pointer lorsqu'on survole */
  transition: all 0.3s; /* Transition douce */
  box-shadow: 0 0 10px var(--accent1); /* Ombre cyan autour du bouton */
  text-decoration: none; /* Supprimer le soulignement des liens */
}

/* Effet de survol sur les boutons */
.btn:hover {
  box-shadow: 0 0 25px var(--accent1); /* Augmenter l'ombre du bouton au survol */
  transform: translateY(-3px); /* Légère élévation du bouton au survol */
}

/* Style des sections principales du site */
section {
  padding: 60px 40px; /* Espacement autour des sections */
}

/* Style des titres des sections */
section h2 {
  font-family: 'Orbitron', sans-serif; /* Police futuriste pour les titres des sections */
  color: var(--accent1); /* Couleur cyan pour les titres */
  font-size: 1.6rem; /* Taille des titres */
  border-left: 5px solid var(--accent2); /* Ligne verticale à gauche du titre */
  padding-left: 12px; /* Espacement à gauche du titre */
  margin-bottom: 30px; /* Marge sous le titre */
}

/* Conteneur pour les cartes de compétences et de projets */
.skills-container,
.projects-container {
  display: flex; /* Utilisation de Flexbox pour organiser les éléments */
  gap: 25px; /* Espacement entre les éléments */
  justify-content: center; /* Centrer les éléments horizontalement */
  flex-wrap: wrap; /* Les éléments vont se réorganiser sur plusieurs lignes si nécessaire */
}

/* Style des cartes de compétences et des projets */
.skill-card,
.project {
  background: var(--card); /* Fond semi-transparent */
  flex: 1; /* Chaque carte prend autant de place que possible */
  min-width: 250px; /* Largeur minimale des cartes */
  padding: 25px; /* Espacement interne des cartes */
  border-radius: var(--radius); /* Coins arrondis */
  box-shadow: 0 8px 20px rgba(0, 255, 255, 0.15); /* Ombre légère cyan */
  backdrop-filter: blur(6px); /* Effet de flou d'arrière-plan */
  transition:
    transform 0.3s,
    box-shadow 0.3s; /* Transition douce pour les transformations et l'ombre */
}

/* Effet de survol sur les cartes de compétences et les projets */
.skill-card:hover,
.project:hover {
  transform: translateY(-7px); /* Légère élévation au survol */
  box-shadow: 0 0 25px var(--accent2); /* Ombre plus marquée */
}

/* Style des titres dans les cartes de compétences et de projets */
.skill-card h3,
.project h3 {
  color: var(--accent2); /* Couleur violette pour les titres */
  margin-top: 0; /* Supprimer la marge supérieure */
  margin-bottom: 15px; /* Marge sous le titre */
}

/* Style des éléments dans les cartes de compétences et des projets */
.skill-card li,
.project p {
  color: var(--muted); /* Texte gris clair */
  margin-bottom: 8px; /* Marge sous chaque élément */
}

/* Style de la section Contact */
#contact {
  display: flex; /* Utilisation de Flexbox */
  justify-content: center; /* Centrer les éléments horizontalement */
  gap: 25px; /* Espacement entre les éléments */
  padding: 50px 0; /* Espacement vertical */
  flex-wrap: wrap; /* Les éléments se réorganisent en ligne si nécessaire */
}

/* Style des éléments de contact (LinkedIn, GitHub, etc.) */
.contact-item {
  display: flex; /* Utilisation de Flexbox pour les éléments internes */
  align-items: center; /* Centrer verticalement les éléments */
  gap: 12px; /* Espacement entre les éléments */
  background: rgba(255, 255, 255, 0.05); /* Fond semi-transparent */
  padding: 15px 20px; /* Espacement interne */
  border-radius: var(--radius); /* Coins arrondis */
  transition: box-shadow 0.3s; /* Transition douce pour l'ombre */
}

/* Effet de survol sur les éléments de contact */
.contact-item:hover {
  box-shadow: 0 0 25px var(--accent1); /* Ombre au survol */
}

/* Style de l'icône de contact */
.contact-icon {
  color: var(--accent1); /* Couleur cyan pour l'icône */
  font-size: 1.4rem; /* Taille de l'icône */
}

/* Style du footer */
footer {
  text-align: center; /* Centrer le texte du footer */
  padding: 25px; /* Espacement autour du texte */
  color: var(--muted); /* Couleur du texte gris clair */
  font-size: 0.95rem; /* Taille du texte */
  border-top: 1px solid rgba(255, 255, 255, 0.1); /* Ligne de séparation en haut du footer */
}

/* ----- MENU BURGER ----- */
label {
  display: none;
  font-size: 2rem;
  color: var(--accent1);
  cursor: pointer;
  user-select: none;
}

/* Cache la case à cocher */
#toggle {
  display: none;
}

/* ----- MEDIA QUERY ----- */
@media only screen and (max-width: 768px) {
  /* Affiche le bouton burger */
  label {
    display: block;
  }

  /* Le menu complet devient un panneau vertical */
  #navbar ul {
    position: absolute;
    top: 70px;
    left: 0;
    width: 100%;
    background: rgba(27, 31, 59, 0.95);
    flex-direction: column;
    align-items: center;
    gap: 0;
    display: none;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
    z-index: 9;
  }

  /* Affiche le menu quand on coche le burger */
  #toggle:checked + label + ul {
    display: flex;
  }

  /* Ajustement du style des liens */
  #navbar a.nav-link {
    display: block;
    width: 100%;
    padding: 15px 0;
    color: var(--text);
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    text-align: center;
    transition: background 0.3s;
  }

  /* Effet au survol */
  #navbar a.nav-link:hover {
    background: linear-gradient(90deg, var(--accent2), var(--accent1));
    color: #0d1117;
  }
}
</style>
