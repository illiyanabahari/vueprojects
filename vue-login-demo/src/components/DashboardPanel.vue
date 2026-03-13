<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'


const router = useRouter()
const fullName = ref('')


onMounted(() => {
  fullName.value = localStorage.getItem('fullName') || 'Unknown User'
})


function logout() {
  localStorage.removeItem('isLoggedIn')
  localStorage.removeItem('fullName')
  router.push('/login')
}
</script>


<template>
  <div class="dashboard-card">
    <h1>Dashboard</h1>
    <p class="welcome-message">
      Welcome, {{ fullName }}
    </p>


    <div class="info-box">
      <p>Your Vue application successfully authenticated through the servlet backend.</p>
      <p>This flow is now working as follows:</p>
      <ul>
        <li>Vue collects username and password</li>
        <li>Vue sends JSON to servlet API</li>
        <li>Servlet checks MySQL</li>
        <li>Servlet returns JSON response</li>
        <li>Vue redirects user to dashboard</li>
      </ul>
    </div>


    <button @click="logout">Logout</button>
  </div>
</template>


<style scoped>
.dashboard-card {
  width: 100%;
  max-width: 520px;
  background-color: #ffffff;
  padding: 30px;
  border-radius: 14px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}


h1 {
  margin-top: 0;
  margin-bottom: 12px;
  color: #222;
  text-align: center;
}


.welcome-message {
  text-align: center;
  color: #555;
  margin-bottom: 24px;
}


.info-box {
  background-color: #f8fafc;
  border: 1px solid #e3e8ef;
  border-radius: 10px;
  padding: 18px;
  margin-bottom: 20px;
  color: #333;
}


.info-box ul {
  margin: 10px 0 0 20px;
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
</style>
