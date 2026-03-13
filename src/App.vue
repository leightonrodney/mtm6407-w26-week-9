<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue';
import Banner from './components/Banner.vue';
import { confetti } from '@tsparticles/confetti';

const imgURL = 'https://images.unsplash.com/photo-1773091374080-37210994a0d5?q=80&w=1472&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D';
const imgURL2 ='https://images.unsplash.com/photo-1773118073884-632bf2c28076?q=80&w=1475&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D';

const sayHello = (e) => {
  alert('Hello, thanks for buying my perfume!');
}


const visitSeattle = (e) => {
  alert('Thanks for visiting Seattle!');
}

const partyTime = () => {
  confetti();
}

const showKeys = (e) => {
  console.log(e)
}

const saveDocument = (e) => {
  console.log(event.target.value);
  confetti();
}


const handleKeydown = (e) => {
  const isSave = (e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 's';

  if( isSave) {
    e.preventDefault();
    saveDocument();
  }
}


// set up form data as a ref
const formData = ref({
  //initial form values
  name: '',
  email: '',
  message: ''
});


// set up a form submit handler function
const handleFormSubmit = (e) => {
  e.preventDefault();

  // "sending message" 
  alert('Message sent!');

  console.log(`Name: ${formData.value.name}, Email: ${formData.value.email}, Message: ${formData.value.message}`);

  // clear the form
  formData.value = {
    name: '',
    email: '',
    message: ''
  };
}

const selectedChoice = ref('seattle');

const choices = [
  {
    label: 'Seattle',
    value: 'seattle'
  },
  {
    label: 'Perfume',
    value: 'perfume'
  }
];


const handleSelectChange = (e) => {
  console.log(e.target.value)
}


onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});


onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
});

const nameEmail = computed(() => {
  return formData.value.name + 'This is in the middle' + 3 + formData.value.email;
})


//watcher

watch(selectedChoice, (prevChoice, nextChoice) => {
  //console.log(`Your previous choice: ${prevChoice}, your next choice: ${nextChoice}`);
  if(prevChoice == 'seattle') {
    console.log('You selected this! ')
  }
})

</script>

<template>

  <!--<Banner :image="imgURL" title="Buy my perfume" :show-message="sayHello" />-->
  <!--<Banner :image="imgURL2" title="Visit Seattle" :show-message="visitSeattle" />-->

  <!--
  <div>
    <button @click="partyTime">Celebrate!!!</button>
  </div>
  -->


   <!-- <textarea rows="40" cols="40"></textarea> -->

   

   
   <!-- <h2 v-if="formData.name !== '' ">Name is: {{ formData.name }}</h2>
   <h3 v-if="formData.email !== '' ">Email is: {{ formData.email }}</h3>
   <p v-if="formData.message !== '' ">Message is:{{ formData.message }}</p> -->
  
  
  <!-- <h2>{{ nameEmail }}</h2>   
   <form @submit="handleFormSubmit">
    <input type="text" v-model="formData.name" placeholder="Enter your name..." required />
    <input type="email" v-model="formData.email" placeholder="Enter your email..." required />
    <textarea rows="10" cols="18" v-model="formData.message" placeholder="Enter your message..."></textarea>
    <button type="submit">Send message</button>
   </form> -->
  

    <Banner v-if="selectedChoice == 'perfume' " :image="imgURL" title="Buy my perfume" :show-message="sayHello" />
    <Banner v-if="selectedChoice == 'seattle' " :image="imgURL2" title="Visit Seattle" :show-message="visitSeattle" />

   <form>
    <select @change="handleSelectChange" v-model="selectedChoice">
      <option :key="choice.value" v-for="choice in choices" :value="choice.value">{{ choice.label }}</option>
    </select>
   </form>



</template>

<style scoped>

input, textarea {
  display: block;
}

</style>
