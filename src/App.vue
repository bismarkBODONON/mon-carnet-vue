<script setup>
import { ref } from 'vue'

const nom = ref('')
const telephone = ref('')

const contacts = ref([])

function ajouterContact() {

  if (
    nom.value.trim() !== '' &&
    telephone.value.trim() !== ''
  ) {

    contacts.value.push({
      nom: nom.value,
      telephone: telephone.value
    })

    nom.value = ''
    telephone.value = ''
  }
}

function supprimerContact(index) {
  contacts.value.splice(index, 1)
}

function modifierContact(index) {

  const nouveauNom = prompt(
    'Modifier le nom',
    contacts.value[index].nom
  )

  const nouveauTelephone = prompt(
    'Modifier le téléphone',
    contacts.value[index].telephone
  )

  if (
    nouveauNom &&
    nouveauTelephone
  ) {

    contacts.value[index].nom = nouveauNom
    contacts.value[index].telephone = nouveauTelephone

  }

}
</script>

<template>

<div class="container">

  <h1> Carnet d'adresses</h1>

  <div class="formulaire">

    <input
      type="text"
      v-model="nom"
      placeholder="Nom"
    >

    <input
      type="text"
      v-model="telephone"
      placeholder="Téléphone"
    >

    <button @click="ajouterContact">
      Ajouter
    </button>

  </div>

  <table>

    <tr>
      <th>Nom</th>
      <th>Téléphone</th>
      <th>Actions</th>
    </tr>

    <tr
      v-for="(contact, index) in contacts"
      :key="index"
    >

      <td>{{ contact.nom }}</td>

      <td>{{ contact.telephone }}</td>

      <td>

        <button
          class="modifier"
          @click="modifierContact(index)"
        >
          Modifier
        </button>

        <button
          class="supprimer"
          @click="supprimerContact(index)"
        >
          Supprimer
        </button>

      </td>

    </tr>

  </table>

</div>

</template>

<style>

.container{
  width:800px;
  margin:50px auto;
  font-family:Arial, sans-serif;
}

h1{
  text-align:center;
  color:#42b883;
  margin-bottom:20px;
}

.formulaire{
  display:flex;
  gap:10px;
  margin-bottom:20px;
}

input{
  flex:1;
  padding:10px;
  border:1px solid #ccc;
  border-radius:5px;
}

button{
  padding:10px 15px;
  border:none;
  border-radius:5px;
  cursor:pointer;
}

table{
  width:100%;
  border-collapse:collapse;
  background:white;
}

th{
  background:#42b883;
  color:white;
  padding:12px;
}

td{
  border:1px solid #ddd;
  padding:12px;
  text-align:center;
}

tr:hover{
  background:#f5f5f5;
}

.modifier{
  background:orange;
  color:white;
  margin-right:5px;
}

.supprimer{
  background:red;
  color:white;
}

</style>