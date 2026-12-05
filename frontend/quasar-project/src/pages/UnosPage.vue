<template>
  <div class="q-pa-md">
    <h4>Vježba Mario</h4>

    <q-input
      v-model="ime"
      label="Ime"
      outlined
    />

    <q-input
      v-model="prezime"
      label="Prezime"
      outlined
    />

    <q-btn
      color="primary"
      label="Spremi"
      @click="spremi"
    />

    <q-card v-if="prikazanoIme" class="q-mt-md">
      <q-card-section>
        <div class="text-h6">Uneseni podaci</div>
        <div>Ime: {{ prikazanoIme }}</div>
        <div>Prezime: {{ prikazanoPrezime }}</div>
      </q-card-section>
    </q-card>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')

const prikazanoIme = ref('')
const prikazanoPrezime = ref('')

function spremi() {
  prikazanoIme.value = ime.value
  prikazanoPrezime.value = prezime.value

  console.log('Ime:', ime.value)
  console.log('Prezime:', prezime.value)
}
</script>