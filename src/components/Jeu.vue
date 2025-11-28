<script lang="ts">
import { defineComponent, ref } from 'vue'

export default defineComponent({
  name: 'PetitExercise',
  setup() {
    // Objectif 1 : Créer une variable message
    const messageObj1 = ref('Bonjour Vue.js !')

    // Objectif 2 : Changer le message au clic
    const messageObj2 = ref('Message initial')
    const changeMessage = () => {
      messageObj2.value = 'Message changé !'
    }

    // Objectif 3 : Afficher dans console.log
    const messageObj3 = ref('Message pour console')
    const showInConsole = () => {
      console.log('Valeur de message:', messageObj3.value)
    }

    // Objectif 4 : Bouton +1
    const compteur = ref(0)

    // Objectif 5 : v-model pour mise à jour automatique
    const inputVmodel = ref('')

    // Objectif 6 : Sauvegarder dans une liste
    const listeItems = ref<string[]>([])
    const inputListe = ref('')
    const ajouterAListe = () => {
      if (inputListe.value.trim() !== '') {
        listeItems.value.push(inputListe.value)
        inputListe.value = ''
      }
    }

    // Objectif 7 : Cacher/afficher un texte
    const affichageVisible = ref(true)
    const toggleAffichage = () => {
      affichageVisible.value = !affichageVisible.value
    }

    // Objectif 8 : Texte rouge ↔ bleu
    const couleurActuelle = ref('rouge')
    const changerCouleur = () => {
      couleurActuelle.value = couleurActuelle.value === 'rouge' ? 'bleu' : 'rouge'
    }

    // Objectif 9 : Stocker plusieurs données ensemble
    const personne = ref({
      nom: 'Ludovic',
      age: 20,
      ville: 'Paris',
    })

    // Objectif 10 : Interactions + tableaux + console + mise à jour
    // const produits = ref([
    //   { id: 1, nom: 'Ordinateur', prix: 800 },
    //   { id: 2, nom: 'Souris', prix: 25 },
    //   { id: 3, nom: 'Clavier', prix: 50 }
    // ])

    // const searchQuery = ref('')

    // const ajouterProduit = () => {
    //   const nouveauProduit = {
    //     id: produits.value.length + 1,
    //     nom: `Produit ${produits.value.length + 1}`,
    //     prix: Math.floor(Math.random() * 1000)
    //   }
    //   produits.value.push(nouveauProduit)
    //   console.log('Nouveau produit ajouté:', nouveauProduit)
    // }

    return {
      messageObj1,
      messageObj2,
      changeMessage,
      messageObj3,
      showInConsole,
      compteur,
      inputVmodel,
      inputListe,
      listeItems,
      ajouterAListe,
      affichageVisible,
      toggleAffichage,
      couleurActuelle,
      changerCouleur,
      personne,
      // produits,
      // searchQuery,
      // ajouterProduit
    }
  },
})
</script>

<template>
  <div class="exercices">
    <h2>Exercices Vue.js</h2>

    <!-- Objectif 1 : Afficher une variable -->
    <div class="exercice">
      <h3>Objectif 1 : Afficher une variable</h3>
      <p>
        Message : <strong>{{ messageObj1 }}</strong>
      </p>
    </div>

    <!-- Objectif 2 : Changer le message au clic -->
    <div class="exercice">
      <h3>Objectif 2 : Changer le message</h3>
      <button @click="changeMessage">Changer le message</button>
      <p>Message actuel : {{ messageObj2 }}</p>
    </div>

    <!-- Objectif 3 : Console.log -->
    <div class="exercice">
      <h3>Objectif 3 : Afficher dans la console</h3>
      <button @click="showInConsole">Message</button>
      <p>Message : {{ messageObj3 }}</p>
    </div>

    <!-- Objectif 4 : Bouton +1 -->
    <div class="exercice">
      <h3>Objectif 4 : Bouton +1</h3>
      <p>{{ compteur }}</p>
      <button @click="compteur++">Appuie !</button>
    </div>

    <!-- Objectif 5 : v-model -->
    <div class="exercice">
      <h3>Objectif 5 : v-model (mise à jour automatique)</h3>
      <input v-model="inputVmodel" placeholder="Tapez quelque chose..." />
      <p>
        Vous avez tapé : <strong>{{ inputVmodel }}</strong>
      </p>
    </div>

    <!-- Objectif 6 : Liste -->
    <div class="exercice">
      <h3>Objectif 6 : Sauvegarder dans une listes</h3>
      <input v-model="inputListe" placeholder="Tapez et ajoutez..." />
      <button @click="ajouterAListe">Ajouter à la liste</button>
      <ul>
        <li v-for="(item, index) in listeItems" :key="index">{{ item }}</li>
      </ul>
    </div>

    <!-- Objectif 7 : Cacher/afficher -->
    <div class="exercice">
      <h3>Objectif 7 : Cacher ou Afficher un texte</h3>
      <button @click="toggleAffichage">{{ affichageVisible ? 'Cacher' : 'Afficher' }}</button>
      <p v-if="affichageVisible" class="texte-cache">Cache moi !</p>
    </div>

    <!-- Objectif 8 : Couleur rouge/bleu -->
    <div class="exercice">
      <h3>Objectif 8 : Texte rouge ↔ bleu</h3>
      <button @click="changerCouleur">Changer la couleur</button>
      <p :class="couleurActuelle">Ce texte changer de couleur !</p>
    </div>

    <!-- Objectif 9 : Plusieurs données -->
    <div class="exercice">
      <h3>Objectif 9 : Stock plusieurs données</h3>
      <p>Nom : {{ personne.nom }}</p>
      <p>Âge : {{ personne.age }}</p>
      <p>Ville : {{ personne.ville }}</p>
    </div>

    <!-- Objectif 10 : Tableau + interactions -->
    <!--
    <div class="exercice">
      <h3>Objectif 10 : Tableau + interactions + console</h3>
      <input v-model="searchQuery" placeholder="Rechercher un produit..." />
      <button @click="ajouterProduit">Ajouter un produit</button>
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>Nom</th>
            <th>Prix</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="produit in produits" :key="produit.id">
            <td>{{ produit.id }}</td>
            <td>{{ produit.nom }}</td>
            <td>{{ produit.prix }}€</td>
          </tr>
        </tbody>
      </table>
    </div>
    -->
  </div>
</template>

<style scoped>
.exercices {
  max-width: 900px;
  margin: 0 auto;
  padding: 3rem 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

.exercices h2 {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  color: #ffffff;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
  font-weight: 700;
}

.exercice {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border: none;
  border-radius: 15px;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.exercice:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
}

.exercice h3 {
  font-size: 1.4rem;
  margin-bottom: 1.5rem;
  color: #667eea;
  font-weight: 600;
  border-bottom: 2px solid #667eea;
  padding-bottom: 0.5rem;
}

.exercice p {
  color: #333;
  line-height: 1.6;
  margin: 0.5rem 0;
}

button {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #ffffff;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  margin-right: 0.5rem;
  margin-bottom: 0.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

button:active {
  transform: translateY(0);
}

input {
  background: #f8f9fa;
  color: #333;
  border: 2px solid #e0e0e0;
  padding: 0.75rem 1rem;
  border-radius: 10px;
  margin-right: 0.5rem;
  margin-bottom: 0.5rem;
  width: 250px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

input:focus {
  outline: none;
  border-color: #667eea;
  background: #ffffff;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 1rem;
}

li {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  padding: 1rem 1.5rem;
  margin-bottom: 0.75rem;
  border-radius: 10px;
  border-left: 4px solid #667eea;
  transition: all 0.3s ease;
  color: #333;
}

li:hover {
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.texte-cache {
  margin-top: 1rem;
  padding: 1.5rem;
  background: linear-gradient(135deg, #ffeaa7 0%, #fdcb6e 100%);
  border-radius: 10px;
  color: #2d3436;
  font-weight: 500;
  box-shadow: 0 4px 12px rgba(253, 203, 110, 0.3);
}

.rouge {
  color: #ff6b6b;
  font-weight: bold;
  margin-top: 1rem;
  font-size: 1.2rem;
  text-shadow: 1px 1px 2px rgba(255, 107, 107, 0.2);
}

.bleu {
  color: #4dabf7;
  font-weight: bold;
  margin-top: 1rem;
  font-size: 1.2rem;
  text-shadow: 1px 1px 2px rgba(77, 171, 247, 0.2);
}

table {
  width: 100%;
  margin-top: 1.5rem;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

th,
td {
  border: none;
  padding: 1rem 1.5rem;
  text-align: left;
}

th {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #ffffff;
  font-weight: 600;
  text-transform: uppercase;
  font-size: 0.85rem;
  letter-spacing: 0.5px;
}

td {
  color: #333;
}

tr:nth-child(even) {
  background: #f8f9fa;
}

tr:nth-child(odd) {
  background: #ffffff;
}

tbody tr:hover {
  background: #e9ecef;
  transition: background 0.3s ease;
}

strong {
  color: #667eea;
  font-weight: 600;
}
</style>
