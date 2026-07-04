<script setup>
import { ref } from "vue"
import axios from "axios"

const email = ref("")
const password = ref("")
const message = ref("")

const login = async () => {
  try {
    const res = await axios.post("http://127.0.0.1:8000/api/login", {
      email: email.value,
      password: password.value
    })

    localStorage.setItem("token", res.data.token)

    message.value = "Login successful ✔️"
    console.log(res.data)

  } catch (error) {
    message.value = "Login failed ❌"
    console.log(error.response.data)
  }
}
</script>

<template>
  <div class="login-box">
    <h2>Login</h2>

    <input v-model="email" type="email" placeholder="Email" />
    <input v-model="password" type="password" placeholder="Password" />

    <button @click="login">Login</button>

    <p>{{ message }}</p>
  </div>
</template>

<style scoped>
.login-box {
  width: 300px;
  margin: 100px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 10px;
  text-align: center;
}

input {
  width: 100%;
  margin: 8px 0;
  padding: 10px;
}

button {
  width: 100%;
  padding: 10px;
  background: blue;
  color: white;
  border: none;
  cursor: pointer;
}
</style>