<template>
  <section class="hero">
    <Navbar />
    <div class="hero-content container text-center text-white">
      <h1 class="display-2"><b>We Rise By Lifting Others</b></h1>
      <p class="text">Donec dapibus mauris id odio ornare tempus. Duis sit amet accumsan justo, quis tempor <br>
      ligulauisque quis pharetra felis. Ut quis consequat orci, at consequat felis. Suspendisse auctor. </p>

      <div class="button">
        <button class="btn btn-primary me-2">Find Out More</button>
        <button class="btn btn-light">Donate Now</button>
      </div>
    </div>

  <Service />
  <Card-project />
  <Be-the-change />
  </section>
</template>

<style>
.hero {
    background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url("/asset-bg/image.svg"); 
    background-size: cover; 
    background-position: center;
    background-repeat: no-repeat;
    height: 700px;
    width: 100%;
}

.hero-content {
  padding-top: 110px;
}

.display-2 {
  font-family: bould;
}

.text {
  padding-top: 20px;
}

.button {
  padding-top:41px;
      padding-bottom: 133px;
}

.btn-primary {
  padding: 12px 18px;
}

 .btn-light {
  padding: 12px 18px;
  color: blue;
}
</style>
