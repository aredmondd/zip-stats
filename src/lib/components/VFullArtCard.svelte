<script>
  import { spring } from "svelte/motion";
  import { createEventDispatcher } from "svelte";
  import { clamp, round, adjust } from "../helpers/Math.js";

  export let image = "/aiden.jpg";
  export let alt = "Aiden card";
  export let back = "https://tcg.pokemon.com/assets/img/global/tcg-card-back-2x.jpg";
  export let cardId = 1;
  export let width = 2200;
  export let height = 3000;

  const dispatch = createEventDispatcher();

  const randomSeed = {
    x: Math.random(),
    y: Math.random()
  };

  const cosmosPosition = {
    x: Math.floor(randomSeed.x * 734),
    y: Math.floor(randomSeed.y * 1280)
  };

  let thisCard;
  let rafId = null;
  let pendingSpringUpdate = null;

  let interacting = false;
  let loading = true;
  let isVisible = document.visibilityState === "visible";

  const springInteractSettings = { stiffness: 0.066, damping: 0.25 };
  let springRotate = spring({ x: 0, y: 0 }, springInteractSettings);
  let springGlare = spring({ x: 50, y: 50, o: 0 }, springInteractSettings);
  let springBackground = spring({ x: 50, y: 50 }, springInteractSettings);

  const interact = (e) => {
    if (!isVisible) {
      return (interacting = false);
    }

    interacting = true;

    const $el = e.target;
    const rect = $el.getBoundingClientRect();
    const absolute = {
      x: e.clientX - rect.left,
      y: e.clientY - rect.top
    };
    const percent = {
      x: clamp(round((100 / rect.width) * absolute.x)),
      y: clamp(round((100 / rect.height) * absolute.y))
    };
    const center = {
      x: percent.x - 50,
      y: percent.y - 50
    };

    pendingSpringUpdate = {
      background: {
        x: adjust(percent.x, 0, 100, 37, 63),
        y: adjust(percent.y, 0, 100, 33, 67)
      },
      rotate: {
        x: round(-(center.x / 3.5)),
        y: round(center.y / 3.5)
      },
      glare: {
        x: round(percent.x),
        y: round(percent.y),
        o: 1
      }
    };

    if (rafId === null) {
      rafId = requestAnimationFrame(() => {
        if (pendingSpringUpdate) {
          updateSprings(
            pendingSpringUpdate.background,
            pendingSpringUpdate.rotate,
            pendingSpringUpdate.glare
          );
          pendingSpringUpdate = null;
        }
        rafId = null;
      });
    }
  };

  const interactEnd = (_e, delay = 500) => {
    if (rafId !== null) {
      cancelAnimationFrame(rafId);
      rafId = null;
    }
    pendingSpringUpdate = null;

    setTimeout(function () {
      const snapStiff = 0.01;
      const snapDamp = 0.06;
      interacting = false;

      springRotate.stiffness = snapStiff;
      springRotate.damping = snapDamp;
      springRotate.set({ x: 0, y: 0 }, { soft: 1 });

      springGlare.stiffness = snapStiff;
      springGlare.damping = snapDamp;
      springGlare.set({ x: 50, y: 50, o: 0 }, { soft: 1 });

      springBackground.stiffness = snapStiff;
      springBackground.damping = snapDamp;
      springBackground.set({ x: 50, y: 50 }, { soft: 1 });
    }, delay);
  };

  const selectCard = () => {
    dispatch("select", { id: cardId });
  };

  const deactivate = () => {
    interactEnd();
  }

  const staticStyles = `
    --seedx: ${randomSeed.x};
    --seedy: ${randomSeed.y};
    --cosmosbg: ${cosmosPosition.x}px ${cosmosPosition.y}px;
  `;

  $: dynamicStyles = `
    --pointer-x: ${$springGlare.x}%;
    --pointer-y: ${$springGlare.y}%;
    --pointer-from-center: ${
      clamp(
        Math.sqrt(
          ($springGlare.y - 50) * ($springGlare.y - 50) +
            ($springGlare.x - 50) * ($springGlare.x - 50)
        ) / 50,
        0,
        1
      )
    };
    --pointer-from-top: ${$springGlare.y / 100};
    --pointer-from-left: ${$springGlare.x / 100};
    --card-opacity: ${$springGlare.o};
    --rotate-x: ${$springRotate.x}deg;
    --rotate-y: ${$springRotate.y}deg;
    --background-x: ${$springBackground.x}%;
    --background-y: ${$springBackground.y}%;
    --card-scale: 1;
    --translate-x: 0px;
    --translate-y: 0px;
  `;

  const updateSprings = (background, rotate, glare) => {
    springBackground.stiffness = springInteractSettings.stiffness;
    springBackground.damping = springInteractSettings.damping;
    springRotate.stiffness = springInteractSettings.stiffness;
    springRotate.damping = springInteractSettings.damping;
    springGlare.stiffness = springInteractSettings.stiffness;
    springGlare.damping = springInteractSettings.damping;

    springBackground.set(background);
    springRotate.set(rotate);
    springGlare.set(glare);
  };

  document.addEventListener("visibilitychange", () => {
    isVisible = document.visibilityState === "visible";
  });

  const imageLoader = () => {
    loading = false;
  };

</script>

<div
  class="card demo-card / interactive /"
  class:interacting
  class:loading
  data-number="001"
  data-set="demo"
  data-subtypes="v"
  data-supertype="pokémon"
  data-rarity="rare ultra"
  data-trainer-gallery={false}
  style={dynamicStyles}
  bind:this={thisCard}
>
  <div class="card__translater">
    <button
      class="card__rotator"
      on:click={selectCard}
      on:pointermove={interact}
      on:mouseout={interactEnd}
      on:blur={deactivate}
      aria-label={alt}
      tabindex="0"
      type="button"
    >
      <img
        class="card__back"
        src={back}
        alt="The back of a Pokemon Card, a Pokeball in the center with Pokemon logo above and below"
        loading="lazy"
        width={width}
        height={height}
      />
      <div class="card__front" style={staticStyles}>
        <img
          src={image}
          alt={alt}
          on:load={imageLoader}
          loading="lazy"
          decoding="async"
          width={width}
          height={height}
        />
        <div class="card__shine"></div>
        <div class="card__glare"></div>
      </div>
    </button>
  </div>
</div>

<style>
  :root {
    --pointer-x: 50%;
    --pointer-y: 50%;
    --card-scale: 1;
    --card-opacity: 0;
    --translate-x: 0px;
    --translate-y: 0px;
    --rotate-x: 0deg;
    --rotate-y: 0deg;
    --background-x: var(--pointer-x);
    --background-y: var(--pointer-y);
    --pointer-from-center: 0;
    --pointer-from-top: var(--pointer-from-center);
    --pointer-from-left: var(--pointer-from-center);
  }

  .demo-card {
    width: 100%;
    margin: 0 auto;
  }

  .demo-card :global(img) {
    image-rendering: auto;
  }
</style>
