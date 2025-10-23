<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow-sm fixed-top py-3 modern-navbar">
      <div class="container">
        <!-- Brand -->
        <h1 class="navbar-brand d-flex align-items-center gap-2 mb-0">
          <i class="bi bi-car-front-fill text-success fs-3"></i>
          <span class="fw-bold fs-4">Car<span class="text-success">Shop</span></span>
        </h1>


        <button
          class="navbar-toggler border-0"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
          aria-controls="navbarNav"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>


        <div class="collapse navbar-collapse justify-content-center" id="navbarNav">
          <ul class="navbar-nav gap-4 fs-5 align-items-center">
            <li class="nav-item">
              <router-link to="/" class="nav-link fw-semibold text-uppercase">Home</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/garage" class="nav-link fw-semibold text-uppercase">Garage</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/register" class="nav-link fw-semibold text-uppercase">Register</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/fetch" class="nav-link fw-semibold text-uppercase">Find your Car</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/about" class="nav-link fw-semibold text-uppercase">About</router-link>
            </li>
            <li class="nav-item">
              <router-link to="/list" class="nav-link fw-semibold text-uppercase">List your cars here hehe</router-link>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- Page Content -->
    <router-view />
  </div>
</template>

<style scoped>

.modern-navbar {
  backdrop-filter: blur(12px);
  background-color: rgba(18, 18, 18, 0.85) !important;
  transition: background-color 0.3s ease;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}


.navbar-brand span {
  letter-spacing: 0.5px;
}


.nav-link {
  color: #ddd !important;
  position: relative;
  transition: all 0.25s ease;
  padding-bottom: 4px;
}

.nav-link:hover {
  color: #00e676 !important;
  transform: translateY(-2px);
}

.nav-link.router-link-exact-active::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: 0;
  height: 2px;
  width: 100%;
  background-color: #00e676;
  border-radius: 2px;
  transition: all 0.3s ease;
}


.navbar-brand:hover {
  color: #00e676 !important;
  text-shadow: 0 0 8px rgba(0, 230, 118, 0.6);
}


@media (max-width: 991px) {
  .navbar-nav {
    gap: 1rem !important;
  }
  .navbar-collapse {
    background-color: rgba(18, 18, 18, 0.95);
    border-radius: 12px;
    padding: 1rem;
    margin-top: 0.5rem;
  }
}
</style>
