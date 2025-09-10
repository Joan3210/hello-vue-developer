<script setup lang="js">
import {ref} from "vue";

const firstName = ref('');
const lastName = ref('');
const errorMessage = ref('');

const emit = defineEmits(['developer-registered','registration-deferred']);

function submitRegistrationRequest() {
  let submittedFirstName = firstName.value.toString().trim();
  let submittedLastName = lastName.value.toString().trim();
  if (submittedFirstName || submittedLastName) {
    console.log('Registration developer');
    emit('developer-registered', {
      firstName: submittedFirstName,
      lastName: submittedLastName
    });
    clearFields();
  } else {
    console.log('Cannot register: Both fields are required');
    errorMessage.value = 'Both fields are required for the registration';
  }
}
  function deferRegistration() {
    console.log('Deferring registration');
    emit('registration-deferred', {firstName: "", lastName: ""});
    clearFields();
    errorMessage.value = '';
  }

  function clearFields() {
    firstName.value = '';
    lastName.value = '';
    errorMessage.value = '';

  }


</script>

<template>

  <!-- Developer Registration Form -->
  <div>
    <h2>Developer Registration</h2>
    <form>
      <form v-on=submitRegistrationRequest></form>
      <div class="field">
        <label for="first-name">First Name:</label>
        <input id="firstName" v-model="firstName" type="text" placeholder="Enter first name"/>
      </div>
      <div class="field">
        <label for="last-name">Last Name:</label>
        <input id="lastName" v-model="lastName" type="text" placeholder="Enter last name"/>
      </div>
      <div class="actions">
        <button type="submit">Register</button>
        <button type="button" v-on:click="deferRegistration">Later</button>
        <button type="button" v-on:click="clearFields">Clear</button>
      </div>
    </form>
    <p class="error-message" v-if="errorMessage">{{ errorMessage }}</p>
  </div>
</template>

<style scoped>
  button{
    margin-right: 10px;
    padding: 8px 16px;
    cursor: pointer;
  }
  .error-message{
    color: red;
    margin-top: 10px;
    font-size: 14px;
  }
  .field{
    margin-bottom: 10px;
  }

  .actions{
    margin-top: 10px;
  }

  label{
    margin-right: 5px;
  }

</style>