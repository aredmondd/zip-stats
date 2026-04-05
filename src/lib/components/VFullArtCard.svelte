<script>
  import { HoverTilt } from "hover-tilt";

  export let image = "/aiden.jpg";
  export let alt = "Aiden card";

  const baseVars = [
    "--pointer-x: 50%",
    "--pointer-y: 50%",
    "--card-scale: 1",
    "--card-opacity: 0",
    "--translate-x: 0px",
    "--translate-y: 0px",
    "--rotate-x: 0deg",
    "--rotate-y: 0deg",
    "--background-x: 50%",
    "--background-y: 50%",
    "--pointer-from-center: 0",
    "--pointer-from-top: 0",
    "--pointer-from-left: 0"
  ].join("; ");
</script>

<div
  class="card demo-card"
  data-number="001"
  data-set="demo"
  data-subtypes="v"
  data-supertype="pokémon"
  data-rarity="rare ultra"
  style={baseVars}
>
  <HoverTilt
    class="tilt-shell"
    tiltFactor={1.5}
    scaleFactor={1.02}
    exitDelay={120}
    glareIntensity={0}
    shadow={false}
  >
    <div class="card__translater">
      <div class="card__rotator">
        <div class="card__front">
          <img src={image} alt={alt} loading="lazy" />
          <div class="card__shine"></div>
          <div class="card__glare"></div>
        </div>
      </div>
    </div>
  </HoverTilt>
</div>

<style>
  .demo-card {
    width: min(100%, 240px);
    margin: 0 auto;
    isolation: isolate;
  }

  .card__front {
    position: relative;
    background: #0d1320;
    box-shadow:
      0 22px 45px -28px rgba(0, 0, 0, 0.85),
      0 8px 18px -12px rgba(0, 0, 0, 0.7);
  }

  .card__front img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
  }

  :global(.tilt-shell) {
    display: block;
    border-radius: inherit;
  }

  :global(.tilt-shell .hover-tilt) {
    border-radius: inherit;
  }

  :global(.tilt-shell .hover-tilt::before) {
    content: none;
  }
</style>
