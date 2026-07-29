<template>
<nav class="navbar navbar-expand-sm">
  <div class="container">
    <a class="navbar-brand" href="#">Logo</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#collapsibleNavbar">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse justify-content-center" id="collapsibleNavbar">
      <ul class="navbar-nav">
        <li class="nav-item">
          <a class="nav-link" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Projects</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">About Us</a>
        </li>  
        <li class="nav-item">
          <a class="nav-link" href="#">Volunteer</a>
        </li>  
                <li class="nav-item">
          <a class="nav-link" href="#">News</a>
        </li>  
                <li class="nav-item">
          <a class="nav-link" href="#">Contact Us</a>
        </li>  
      </ul>
    </div>
     <div class="d-flex">
        <button type="button" class="btn btn-outline-dark">Dark</button>
      </div>
  </div>
</nav>
</template>

<style>
.navbar{
    padding:27px 134px;
    background: transparent;
}

.nav-link {
    color: #ffff;
}

.btn-outline-dark {
    border: 1px solid #ffff;
    color: #ffff;
}
</style>