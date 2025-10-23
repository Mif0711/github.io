```vue
<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <nav class="navbar navbar-expand-lg onepiece-navbar">
    <div class="container-fluid">
      <!-- Logo -->
      <a class="navbar-brand d-flex align-items-center" href="#">
        <img src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgqf_ulO9eWWv9LQgXD8jnzJkPE07X9p56cp91o8GuU9M6vXLoAdNFb0q1_HrcxVX7HEPJkWEQSz3j3K1Q5CBlMv6XUFyTedC7LZL9kTSKcidTylCWsKEvAitgANKvCEbuqhea3_TGSf2vZxFHMJhpJi1XWcjdxzkVSDXBXhDyQI0f7Y1dKd3pmEFAAAiQ/s2953/Logo%20Topi%20Jerami%20(Logo%20One%20Piece).png" 
             alt="One Piece Logo" width="45" 
             class="me-2 animate-logo"/>
        <span class="fw-bold pirate-font">ONE PIECE</span>
      </a>

      <!-- Mobile Toggler -->
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" 
              data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" 
              aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <!-- Links -->
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav mx-auto mb-2 mb-lg-0">
          <li class="nav-item">
            <RouterLink class="nav-link" to="/" exact-active-class="active"><i class="bi bi-house-door-fill"></i> Home</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/about" exact-active-class="active"><i class="bi bi-person-fill"></i> About</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/resume" exact-active-class="active"><i class="bi bi-scroll-fill"></i> Resume</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/services" exact-active-class="active"><i class="bi bi-gear-fill"></i> Services</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/contact" exact-active-class="active"><i class="bi bi-envelope-fill"></i> Contact</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/adventures" exact-active-class="active"><i class="bi bi-map-fill"></i> Adventures</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/crew" exact-active-class="active"><i class="bi bi-people-fill"></i> Crew</RouterLink>
          </li>
          <li class="nav-item">
            <RouterLink class="nav-link" to="/treasures" exact-active-class="active"><i class="bi bi-gem"></i> Treasures</RouterLink>
          </li>
        </ul>

        <!-- Search -->
        <form class="d-flex" role="search">
          <input class="form-control me-2" type="search" placeholder="🔍 Cari One Piece..." aria-label="Search"/>
          <button class="btn btn-outline-warning" type="submit">Go!</button>
        </form>
      </div>
    </div>
  </nav>

  <RouterView />
</template>

<style scoped>
/* Font Pirate */
@import url('https://fonts.googleapis.com/css2?family=Pirata+One&display=swap');

/* Navbar Background */
.onepiece-navbar {
  background: linear-gradient(90deg, rgba(0,91,234,0.95), rgba(0,198,251,0.95)), 
              url('https://wallpaperaccess.com/full/389504.jpg') center/cover no-repeat;
  padding: 0.8rem 1rem;
  position: sticky;
  top: 0;
  z-index: 999;
  box-shadow: 0 4px 15px rgba(0,0,0,0.6);
  backdrop-filter: blur(6px);
}

/* Brand */
.pirate-font {
  font-family: 'Pirata One', cursive;
  color: #fff;
  font-size: 1.8rem;
  letter-spacing: 2px;
  text-shadow: 0 0 10px rgba(255,215,0,0.8);
}

/* Logo Animation */
.animate-logo {
  transition: transform 0.3s ease-in-out;
}
.animate-logo:hover {
  transform: rotate(15deg) scale(1.15);
  filter: drop-shadow(0 0 10px #ffd700);
}

/* Links */
.onepiece-navbar .nav-link {
  color: #fff !important;
  margin: 0 12px;
  font-weight: 600;
  font-size: 1.05rem;
  position: relative;
  transition: all 0.3s ease;
}
.onepiece-navbar .nav-link:hover {
  color: #ffd700 !important;
  transform: translateY(-3px);
  text-shadow: 0 0 10px rgba(255,215,0,1);
}

/* Active Link */
.onepiece-navbar .active {
  color: #ff4500 !important;
  border-bottom: 3px solid #ff4500;
  text-shadow: 0 0 15px rgba(255,69,0,0.8);
}

/* Search */
.onepiece-navbar .form-control {
  border-radius: 20px;
  border: 2px solid #ffd700;
  padding: 0.4rem 1rem;
}
.onepiece-navbar .form-control:focus {
  box-shadow: 0 0 10px #ffd700;
}
.onepiece-navbar .btn-outline-warning {
  border-radius: 20px;
  border: 2px solid #ffd700;
  color: #ffd700;
  font-weight: bold;
}
.onepiece-navbar .btn-outline-warning:hover {
  background-color: #ffd700;
  color: #000;
  box-shadow: 0 0 15px #ffd700;
}
</style>
```
