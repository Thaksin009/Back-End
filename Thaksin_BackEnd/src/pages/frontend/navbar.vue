<template>
  <div :class="['navbar-container', theme]">
    <div class="navbar">
      <div class="logo">
        <router-link to="/">
          <img :src="logo" alt="Logo" />
        </router-link>
      </div>
      <div class="wrapper">
        <router-link to="/">Home</router-link>
        <router-link to="/products">Products</router-link>

        <template v-if="username">
          <div class="user-info">
            <img :src="avatarUrl" alt="Avatar" class="avatar" />
            <span>{{ username }}</span>
          </div>
          <div class="logout">
            <button class="logout-btn" @click="logout">Logout</button>
          </div>
        </template>

        <div v-else>
          <router-link to="/login">Login</router-link>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import logo from "@/assets/faye.png";
import emitter from "@/eventBus.js";

export default {
  name: "navbar",
  data() {
    return {
      user: JSON.parse(localStorage.getItem("user")),
      logo,
      theme: localStorage.getItem("theme") || "light"
    };
  },
  computed: {
    avatarUrl() {
      return this.user?.avatar
        ? `http://localhost:3000/uploads/${this.user.avatar}`
        : "https://dummyimage.com/40x40/cccccc/000000.png&text=Avatar";
    },
    username() {
      return this.user?.username || "";
    },
  },
  created() {
    window.addEventListener("storage", this.syncUser);
    emitter.on("userChanged", this.onUserChanged);
  },
  beforeUnmount() {
    window.removeEventListener("storage", this.syncUser);
    emitter.off("userChanged", this.onUserChanged);
  },
  methods: {
    syncUser() {
      this.user = JSON.parse(localStorage.getItem("user"));
    },
    onUserChanged(newUser) {
      this.user = newUser;
    },
    logout() {
      localStorage.removeItem("token");
      localStorage.removeItem("user");
      this.user = null;
      this.$router.push("/login");
      emitter.emit("userChanged", null);
    },
  },
};
</script>

<style scoped>
/* Import Font */
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap");

/* Navbar Container for Theme */
.navbar-container.light {
  background-color: #d0f0ff; /* พาสเทลฟ้าอ่อน */
}

.navbar-container.dark {
  background-color: #1e3a8a; /* ฟ้าเข้ม */
}

/* Navbar Styles */
.navbar {
  display: flex;
  align-items: center;
  padding: 12px 24px;
  font-family: 'Poppins', sans-serif;
  gap: 20px;
}

/* Logo */
.logo {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  cursor: pointer;
  width: 70px;
  height: 70px;
}

.logo img {
  max-height: 70px;
  width: auto;
  transition: transform 0.3s ease;
}

.logo:hover img {
  transform: scale(1.05);
}

/* Menu Wrapper */
.wrapper {
  flex-grow: 1;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 15px;
}

/* Links */
.navbar a {
  color: #064e76; /* ฟ้าเข้ม */
  text-decoration: none;
  font-weight: 500;
  font-size: 18px;
  padding: 6px 12px;
  border-radius: 6px;
  transition: background 0.3s ease, color 0.3s ease;
}

.navbar-container.dark .navbar a {
  color: #dbeafe; /* ฟ้าอ่อนสำหรับ Dark */
}

.navbar a:hover {
  background-color: #7dd3fc; /* พาสเทลฟ้า */
  color: #ffffff;
}

/* User Info */
.user-info {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #064e76;
}

.navbar-container.dark .user-info {
  color: #f0f9ff;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid #7dd3fc;
}

/* Logout Button */
.logout-btn {
  padding: 8px 16px;
  background-color: #38bdf8; /* พาสเทลฟ้า */
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.2s ease;
}

.logout-btn:hover {
  background-color: #0ea5e9; /* ฟ้าเข้มขึ้น */
  transform: translateY(-2px);
}

/* Adjustments for Dark Theme */
.navbar-container.dark .logout-btn {
  background-color: #0ea5e9;
}

.navbar-container.dark .logout-btn:hover {
  background-color: #3b82f6;
}

</style>
