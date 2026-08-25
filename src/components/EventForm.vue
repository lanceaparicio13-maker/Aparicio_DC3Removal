<script setup>
import { ref } from 'vue'

const emit = defineEmits(['event-submitted'])

const participantName = ref('')
const studentId = ref('')
const event = ref('')
const attendanceType = ref('')
const email = ref('')
const submitForm = () => {
const registrationData = {
participantName: participantName.value,
studentId: studentId.value,
event: event.value,
attendanceType: attendanceType.value,
email: email.value
}
emit('event-submitted', registrationData)
}
</script>

<template>
<form @submit.prevent="submitForm">
    <h2>Event Registration Form</h2>
    <label>Participant Name:</label>
    <input type="text" v-model="participantName" required>
<br>
    <label>Student ID:</label>
    <input type="text" v-model="studentId" required>
<br>
    <label>Event:</label>
    <select v-model="event" required>
    <option value="">Select an Event</option>
    <option value="IT Week">IT Week</option>
    <option value="Technology Summit">Technology Summit</option>
    <option value="Student Leadership Seminar">Student Leadership Seminar</option>
    </select>
<br>
    <label>Attendance Type:</label>
    <input type="radio" value="On-site" v-model="attendanceType" required>
    <label>On-site</label>
    <input type="radio" value="Online" v-model="attendanceType" required>
    <label>Online</label>
<br>
    <label>Email:</label>
    <input type="email" v-model="email" required>
<br>
    <button type="submit">Register for Event</button>
</form>
</template>