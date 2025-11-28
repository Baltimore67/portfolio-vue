<template>
  <footer>
    <p>&copy; 2025 Pierre Colin. Tous droits réservés.</p>
  </footer>
</template>

<style scoped>
/* ----- FOOTER ----- */
footer {
  text-align: center; /* Centrer le texte */
  padding: 25px; /* Espacement autour du texte */
  color: var(--muted); /* Texte gris clair */
  font-size: 0.95rem; /* Taille du texte */
  border-top: 1px solid rgba(255, 255, 255, 0.1); /* Ligne de séparation en haut */
  background: rgba(27, 31, 59, 0.9); /* Fond semi-transparent assorti au header */
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.2); /* Ombre subtile au-dessus du footer */
}

/* Optionnel : liens dans le footer */
footer a {
  color: var(--accent1);
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s;
}

footer a:hover {
  text-decoration: underline;
  color: var(--accent2);
}
</style>
