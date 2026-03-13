<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'


const router = useRouter()


const username = ref('')
const password = ref('')
const message = ref('')
const isSuccess = ref(false)
const isLoading = ref(false)


async function handleLogin() {
  message.value = ''
  isSuccess.value = false


  if (username.value.trim() === '' || password.value.trim() === '') {
    message.value = 'Please enter both username and password.'
    return
  }


  isLoading.value = true


  try {
    const response = await fetch('http://localhost:8088/servlet-auth-api/api/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        username: username.value,
        password: password.value
      })
    })


    const data = await response.json()


    if (data.success) {
      isSuccess.value = true
      message.value = 'Login successful. Welcome, ' + data.fullName


      localStorage.setItem('isLoggedIn', 'true')
      localStorage.setItem('fullName', data.fullName)


      setTimeout(() => {
        router.push('/dashboard')
      }, 800)
    } else {
      localStorage.removeItem('isLoggedIn')
      localStorage.removeItem('fullName')
      message.value = data.message
    }
  } catch (error) {
    console.error(error)
    message.value = 'Unable to connect to authentication server.'
  } finally {
    isLoading.value = false
  }
}
</script>


<template>
  <div class="login-card">
    <h1>Login</h1>
    <p class="subtitle">Vue frontend calling servlet backend</p>


    <form @submit.prevent="handleLogin">
      <div class="form-group">
        <label for="username">Username</label>
        <input
          id="username"
          type="text"
          v-model="username"
          placeholder="Enter your username"
        />
      </div>


      <div class="form-group">
        <label for="password">Password</label>
        <input
          id="password"
          type="password"
          v-model="password"
          placeholder="Enter your password"
        />
      </div>


      <button type="submit" :disabled="isLoading">
        {{ isLoading ? 'Logging in...' : 'Login' }}
      </button>
    </form>


    <p v-if="message" :class="isSuccess ? 'success-message' : 'error-message'">
      {{ message }}
    </p>


    <div class="hint-box">
      <p><strong>Demo users:</strong></p>
      <p>admin / admin123</p>
      <p>john / john123</p>
    </div>
  </div>
</template>


<style scoped>
.login-card {
  width: 100%;
  max-width: 420px;
  background-color: #ffffff;
  padding: 30px;
  border-radius: 14px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}


h1 {
  margin: 0 0 8px 0;
  text-align: center;
  color: #222;
}


.subtitle {
  margin: 0 0 24px 0;
  text-align: center;
  color: #666;
  font-size: 14px;
}


.form-group {
  margin-bottom: 18px;
}


label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #333;
}


input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccd3db;
  border-radius: 8px;
  font-size: 15px;
}


input:focus {
  outline: none;
  border-color: #42b883;
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.15);
}


button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 8px;
  background-color: #42b883;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}


button:hover {
  background-color: #369b6f;
}


button:disabled {
  background-color: #9acfb8;
  cursor: not-allowed;
}


.success-message {
  margin-top: 18px;
  color: #1f8b4c;
  font-weight: bold;
  text-align: center;
}


.error-message {
  margin-top: 18px;
  color: #d93025;
  font-weight: bold;
  text-align: center;
}


.hint-box {
  margin-top: 20px;
  padding: 14px;
  background-color: #f8fafc;
  border: 1px solid #e3e8ef;
  border-radius: 8px;
  font-size: 14px;
  color: #444;
}
</style>
