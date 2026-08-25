<script setup>
import { ref } from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const registration = ref(null)

const handleRegistration = (data) => {
  registration.value = data
}
</script>

<template>
  <div>
    <h1>College Event Registration System</h1>

    <EventForm @event-submitted="handleRegistration" />

    <EventDisplay :registration="registration" />
  </div>
</template>