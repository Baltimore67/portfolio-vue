<script setup>

export default {
  name : "Headers",
}
</script>

<template>
 <header>
        <h1>Pierre Colin</h1>
        <nav id="navbar">
          <input type="checkbox" id="toggle" />
          <label for="toggle">☰</label>
          <ul>
            <li><a href="#softskill" class="nav-link">SoftSkills</a></li>
            <li><a href="#apropos" class="nav-link">À propos</a></li>
            <li><a href="#realisation" class="nav-link">Projets</a></li>
            <li><a href="#technologie" class="nav-link">Technologies</a></li>
            <li><a href="#contact" class="nav-link">Contact</a></li>
          </ul>
        </nav>
      </header>
  </div>
</template>

<style scoped>
/* ----- HEADER ----- */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 50px;
  background: rgba(27, 31, 59, 0.8);
  box-shadow: 0 0 20px rgba(139, 92, 246, 0.2);
  position: sticky;
  top: 0;
  z-index: 10;
}

/* Titre dans le header */
header h1 {
  font-family: "Orbitron", sans-serif;
  color: var(--accent1);
  font-size: 2rem;
}

/* ----- NAVBAR ----- */
#navbar ul {
  list-style: none;
  display: flex;
  gap: 20px;
  margin: 0;
  padding: 0;
}

#navbar li {
  display: inline-block;
}

/* Liens du menu */
#navbar a.nav-link {
  text-decoration: none;
  color: var(--muted);
  font-weight: 600;
  padding: 10px 16px;
  border-radius: 10px;
  transition: all 0.3s;
}

/* Survol */
#navbar a.nav-link:hover {
  background: linear-gradient(90deg, var(--accent2), var(--accent1));
  color: #0d1117;
  box-shadow: 0 0 15px var(--accent1);
}

/* ----- MENU BURGER (mobile) ----- */
label {
  display: none;
  font-size: 2rem;
  color: var(--accent1);
  cursor: pointer;
  user-select: none;
}

/* Cacher la checkbox */
#toggle {
  display: none;
}

/* ----- RESPONSIVE ----- */
@media only screen and (max-width: 768px) {
  label {
    display: block;
  }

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

  /* Affiche le menu quand le burger est coché */
  #toggle:checked + label + ul {
    display: flex;
  }

  #navbar a.nav-link {
    display: block;
    width: 100%;
    padding: 15px 0;
    color: var(--text);
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    text-align: center;
  }

  #navbar a.nav-link:hover {
    background: linear-gradient(90deg, var(--accent2), var(--accent1));
    color: #0d1117;
  }
}

</style>
