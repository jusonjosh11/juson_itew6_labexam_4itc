<template>
  <div class="student-card">
    <img :src="photo" alt="Student Photo" class="avatar" />

    <h3>{{ name }}</h3>
    <p class="course">{{ course }} – Year {{ year }}</p>

    <button @click="toggleProfile">
      {{ showProfile ? 'Hide Profile' : 'View Profile' }}
    </button>

    <div v-if="showProfile" class="profile">
      <p><strong>Email:</strong> {{ email }}</p>
      <p><strong>Status:</strong> {{ status }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    name: String,
    course: String,
    year: Number,
    photo: String,
    email: String,
    status: String
  },
  data() {
    return {
      showProfile: false
    }
  },
  methods: {
    toggleProfile() {
      this.showProfile = !this.showProfile
    }
  }
}
</script>

<style scoped>
.student-card {
  background: #f4fffa;
  border-radius: 12px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
  transition: transform 0.2s ease;
}

.student-card:hover {
  transform: translateY(-5px);
}

.avatar {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  border: 4px solid #19b87a;
  object-fit: cover;
  margin-bottom: 10px;
}

.course {
  color: #0f7a55;
  font-size: 14px;
}

button {
  margin-top: 10px;
  background: #19b87a;
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 20px;
  cursor: pointer;
}

button:hover {
  background: #0f7a55;
}

.profile {
  margin-top: 12px;
  background: #e9fff4;
  padding: 10px;
  border-radius: 8px;
  font-size: 14px;
}
</style>
