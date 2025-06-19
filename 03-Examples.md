<style>
  .carousel { position: relative; width: 100%; max-width: 600px; margin: 1em auto; }
  .carousel input { display: none; }
  .carousel .slides img { width: 100%; display: none; border-radius: 4px; }
  /* Show the slide whose radio is checked */
  #slide1:checked ~ .slides .s1,
  #slide2:checked ~ .slides .s2,
  #slide3:checked ~ .slides .s3,
  #slide3:checked ~ .slides .s4 {
    display: block;
  }
  .carousel .nav { text-align: center; margin-top: .5em; }
  .carousel .nav label {
    display: inline-block;
    width: 12px; height: 12px;
    margin: 0 .25em;
    background: #888;
    border-radius: 50%;
    cursor: pointer;
  }
  /* highlight the active dot */
  #slide1:checked ~ .nav label[for=slide1],
  #slide2:checked ~ .nav label[for=slide2],
  #slide3:checked ~ .nav label[for=slide3],
  #slide4:checked ~ .nav label[for=slide4] {
    background: #333;
  }
</style>

<div class="carousel">
  <!-- Radios -->
  <input type="radio" name="slides" id="slide1" checked>
  <input type="radio" name="slides" id="slide2">
  <input type="radio" name="slides" id="slide3">
  <input type="radio" name="slides" id="slide4">

  <!-- The slides -->
  <div class="slides">
    <img class="s1" src="assets/seraphine/01-prompt.png" alt="Prompt panel">
    <img class="s2" src="assets/seraphine/02-portrait.png" alt="Portrait panel">
    <img class="s3" src="assets/seraphine/03-notes.png" alt="Notes panel">
    <img class="s3" src="assets/seraphine/04-actor.png" alt="Actor panel">
  </div>

  <!-- Nav dots -->
  <div class="nav">
    <label for="slide1"></label>
    <label for="slide2"></label>
    <label for="slide3"></label>
    <label for="slide4"></label>
  </div>
</div>
