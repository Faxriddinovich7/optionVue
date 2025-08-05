<template>
  <div>
    <form @submit.prevent="submitForm">
      <input v-model="form.name" type="text" placeholder="Ism" />
      <input v-model="form.email" type="email" placeholder="Email" />
      <button type="submit">Yuborish</button>
    </form>

    <ol>
      <li v-for="(fruit, index) in fruits" :key="index">
        {{ fruit }}
        <button @click="deleteFruit(index)">O‘chirish</button>
      </li>
    </ol>

    <div>
      <input v-model="firstName" placeholder="First name" />
      <input v-model="lastName" placeholder="Last name" />
      <p>Full name: {{ fullName }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: { name: '', email: '' },
      fruits: ['Olma', 'Banan', 'Uzum'],
      firstName: '',
      lastName: ''
    };
  },
  methods: {
    submitForm() {
      console.log(this.form);
      this.form.name = '';
      this.form.email = '';
    },
    deleteFruit(index) {
      this.fruits.splice(index, 1);
    }
  },
  computed: {
    fullName() {
      return this.firstName + ' ' + this.lastName;
    }
  }
};
</script>
