<template>
  <div class="students-wrapper">
    <!-- Animated Background -->
    <div class="bg-animation">
      <span class="floating-icon book">📘</span>
      <span class="floating-icon book2">📗</span>
      <span class="floating-icon cap">🎓</span>
      <span class="floating-icon pen">✏️</span>
      <span class="floating-icon note">📓</span>
    </div>

    <!-- Page Header -->
    <div class="page-header">
      <div class="header-badge">
        <span class="badge-icon">📚</span>
        <span class="badge-text">Student Information Module</span>
      </div>

      <h1 class="page-title">Students Directory</h1>

      <p class="page-subtitle">
        This page demonstrates <b>Vue Components</b>, <b>Props</b>, <b>State</b>, and
        <b>API Data Handling</b>. Local students are displayed using reusable components,
        while API students are retrieved dynamically via Fetch API.
      </p>
    </div>

    <!-- Local Students -->
    <h2 class="section-title">Local Students (Props + Components)</h2>
    <p class="section-desc">
      These students are locally stored inside the Vue state (<code>data()</code>) and
      displayed using the reusable <b>StudentComponent</b>.
    </p>

    <div class="student-grid">
      <StudentComponent
        v-for="student in localStudents"
        :key="student.id"
        :name="student.name"
        :course="student.course"
        :year="student.year"
        :photo="student.photo"
        :email="student.email"
        :status="student.status"
      />
    </div>

    <!-- API Students -->
    <div class="api-section">
      <h2 class="section-title">Students from Public API (Fetch + Async)</h2>

      <p class="section-desc">
        Click the button below to fetch student records from a public API.
        This demonstrates <b>Vue lifecycle hooks</b>, <b>async/await fetch</b>,
        and proper <b>loading & error handling</b>.
      </p>

      <!-- Buttons -->
      <div class="api-actions">
        <button class="btn-primary" @click="fetchUsers" :disabled="loading">
          🌐 Fetch API Students
        </button>

        <button class="btn-secondary" @click="resetUsers" :disabled="loading">
          🔄 Reset List
        </button>
      </div>

      <!-- Status Box -->
      <div class="status-box">
        <p>
          <b>Status:</b>
          <span v-if="loading" class="status loading">Loading...</span>
          <span v-else-if="error" class="status error">Error</span>
          <span v-else-if="users.length > 0" class="status success">Loaded</span>
          <span v-else class="status idle">Waiting for action</span>
        </p>
      </div>

      <!-- Loading / Error -->
      <p v-if="loading" class="loading">⏳ Retrieving student data, please wait...</p>
      <p v-if="error" class="error">⚠️ {{ error }}</p>

      <!-- API List -->
      <ul v-if="!loading && !error && users.length > 0" class="api-list">
        <li v-for="user in users" :key="user.id" class="api-item">
          <div class="api-name">
            👤 <strong>{{ user.name }}</strong>
          </div>
          <div class="api-email">📧 {{ user.email }}</div>
        </li>
      </ul>

      <!-- Empty State -->
      <p v-if="!loading && !error && users.length === 0" class="empty-state">
        No API students loaded yet. Click <b>"Fetch API Students"</b> to display records.
      </p>
    </div>
  </div>
</template>

<script>
import StudentComponent from '../components/StudentComponent.vue'

export default {
  components: { StudentComponent },
  data() {
    return {
      localStudents: [
        {
          id: 1,
          name: 'Juan Dela Cruz',
          course: 'BSIT',
          year: 3,
          email: 'juan.delacruz@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/men/32.jpg'
        },
        {
          id: 2,
          name: 'Maria Santos',
          course: 'BSCS',
          year: 2,
          email: 'maria.santos@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/women/44.jpg'
        },
        {
          id: 3,
          name: 'Jose Ramirez',
          course: 'BSIS',
          year: 4,
          email: 'jose.ramirez@email.com',
          status: 'Graduating',
          photo: 'https://randomuser.me/api/portraits/men/75.jpg'
        },
        {
          id: 4,
          name: 'Angela Reyes',
          course: 'BSIT',
          year: 1,
          email: 'angela.reyes@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/women/65.jpg'
        },
        {
          id: 5,
          name: 'Mark Villanueva',
          course: 'BSCS',
          year: 3,
          email: 'mark.villanueva@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/men/41.jpg'
        },
        {
          id: 6,
          name: 'Sofia Mendoza',
          course: 'BSIS',
          year: 2,
          email: 'sofia.mendoza@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/women/33.jpg'
        },
        {
          id: 7,
          name: 'Carlo Bautista',
          course: 'BSIT',
          year: 4,
          email: 'carlo.bautista@email.com',
          status: 'Graduating',
          photo: 'https://randomuser.me/api/portraits/men/57.jpg'
        },
        {
          id: 8,
          name: 'Patricia Flores',
          course: 'BSCS',
          year: 1,
          email: 'patricia.flores@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/women/22.jpg'
        },
        {
          id: 9,
          name: 'Daniel Cruz',
          course: 'BSIS',
          year: 3,
          email: 'daniel.cruz@email.com',
          status: 'Active',
          photo: 'https://randomuser.me/api/portraits/men/18.jpg'
        }
      ],
      users: [],
      loading: false,
      error: null
    }
  },
  methods: {
    async fetchUsers() {
      this.loading = true
      this.error = null

      try {
        const res = await fetch('https://jsonplaceholder.typicode.com/users')

        if (!res.ok) {
          throw new Error('API request failed. Please try again.')
        }

        this.users = await res.json()
      } catch (err) {
        this.error = 'Failed to load student data from the API.'
      } finally {
        this.loading = false
      }
    },

    resetUsers() {
      this.users = []
      this.error = null
    }
  }
}
</script>

<style scoped>
.students-wrapper {
  padding: 20px;
  position: relative;
  overflow: hidden;
}

/* ===========================
   ANIMATED BACKGROUND
=========================== */
.bg-animation {
  position: absolute;
  inset: 0;
  z-index: 0;
  overflow: hidden;
  pointer-events: none;
}

.floating-icon {
  position: absolute;
  font-size: 50px;
  opacity: 0.12;
  animation: floatUp 10s infinite ease-in-out;
}

.book {
  left: 10%;
  top: 80%;
  animation-duration: 12s;
}

.book2 {
  left: 75%;
  top: 90%;
  animation-duration: 15s;
}

.cap {
  left: 45%;
  top: 85%;
  animation-duration: 14s;
}

.pen {
  left: 25%;
  top: 95%;
  animation-duration: 16s;
}

.note {
  left: 60%;
  top: 88%;
  animation-duration: 13s;
}

@keyframes floatUp {
  0% {
    transform: translateY(0px) rotate(0deg);
  }
  50% {
    transform: translateY(-250px) rotate(20deg);
  }
  100% {
    transform: translateY(0px) rotate(0deg);
  }
}

/* ===========================
   HEADER
=========================== */
.page-header {
  position: relative;
  z-index: 2;
  background: #ffffff;
  padding: 28px;
  border-radius: 16px;
  margin-bottom: 30px;
  border-left: 6px solid #2d6a4f;
  box-shadow: 0px 10px 25px rgba(0, 0, 0, 0.07);
  animation: fadeInDown 0.7s ease;
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.header-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(45, 106, 79, 0.12);
  padding: 7px 14px;
  border-radius: 30px;
  margin-bottom: 14px;
  font-weight: bold;
  color: #2d6a4f;
  font-size: 13px;
}

.badge-icon {
  font-size: 16px;
}

.page-title {
  color: #1b4332;
  font-size: 34px;
  margin: 0;
}

.page-subtitle {
  margin-top: 10px;
  font-size: 15px;
  color: #40916c;
  line-height: 1.7;
}

/* ===========================
   SECTION TITLES
=========================== */
.section-title {
  position: relative;
  z-index: 2;
  margin-top: 25px;
  margin-bottom: 10px;
  color: #2d6a4f;
  font-size: 20px;
  font-weight: bold;
}

.section-desc {
  position: relative;
  z-index: 2;
  font-size: 14px;
  color: #555;
  margin-bottom: 18px;
  line-height: 1.6;
}

/* ===========================
   STUDENT GRID
=========================== */
.student-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 18px;
  animation: fadeIn 0.8s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ===========================
   API SECTION
=========================== */
.api-section {
  position: relative;
  z-index: 2;
  margin-top: 50px;
  background: #ffffff;
  border-radius: 16px;
  padding: 25px;
  border-left: 6px solid #40916c;
  box-shadow: 0px 10px 25px rgba(0, 0, 0, 0.06);
  animation: fadeIn 1s ease;
}

.api-actions {
  display: flex;
  gap: 12px;
  margin: 15px 0 15px;
  flex-wrap: wrap;
}

button {
  border: none;
  cursor: pointer;
  padding: 10px 16px;
  border-radius: 10px;
  font-weight: bold;
  transition: 0.25s ease;
}

.btn-primary {
  background: #2d6a4f;
  color: white;
}

.btn-primary:hover {
  background: #1b4332;
  transform: translateY(-2px);
}

.btn-secondary {
  background: rgba(45, 106, 79, 0.15);
  color: #2d6a4f;
}

.btn-secondary:hover {
  background: rgba(45, 106, 79, 0.25);
  transform: translateY(-2px);
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* STATUS BOX */
.status-box {
  background: #f1f8f4;
  padding: 12px 14px;
  border-radius: 12px;
  margin-bottom: 15px;
  border: 1px solid rgba(45, 106, 79, 0.2);
}

.status {
  font-weight: bold;
  padding: 3px 10px;
  border-radius: 20px;
  margin-left: 8px;
  font-size: 13px;
}

.status.idle {
  background: rgba(45, 106, 79, 0.12);
  color: #2d6a4f;
}

.status.loading {
  background: rgba(64, 145, 108, 0.15);
  color: #40916c;
}

.status.success {
  background: rgba(25, 184, 122, 0.15);
  color: #19b87a;
}

.status.error {
  background: rgba(208, 0, 0, 0.12);
  color: #d00000;
}

/* LOADING + ERROR */
.loading {
  font-weight: bold;
  color: #40916c;
}

.error {
  font-weight: bold;
  color: #d00000;
}

/* API LIST */
.api-list {
  margin-top: 20px;
  padding: 0;
  list-style: none;
}

.api-item {
  background: #f1f8f4;
  padding: 14px 16px;
  border-radius: 12px;
  margin-bottom: 12px;
  border: 1px solid rgba(45, 106, 79, 0.15);
  transition: 0.25s ease;
}

.api-item:hover {
  transform: translateY(-3px);
  box-shadow: 0px 8px 20px rgba(0, 0, 0, 0.08);
}

.api-name {
  font-size: 15px;
  color: #1b4332;
}

.api-email {
  font-size: 13px;
  margin-top: 4px;
  color: #2d6a4f;
}

/* EMPTY STATE */
.empty-state {
  margin-top: 15px;
  font-size: 14px;
  color: #40916c;
  font-style: italic;
}
</style>
