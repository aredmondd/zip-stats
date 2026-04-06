<script>
  import { onMount } from "svelte";
  import VFullArtCard from "./lib/components/VFullArtCard.svelte";

  const cards = [
    { id: 1, title: "Blanco", image: "/cards/blanco_final.png" },
    { id: 2, title: "Ellie", image: "/cards/ellie_final.png" },
    { id: 3, title: "James", image: "/cards/james_final.png" },
    { id: 4, title: "Luke", image: "/cards/luke_final.png" },
    { id: 5, title: "Moose", image: "/cards/moose_final.png" },
    { id: 6, title: "Red", image: "/cards/red_final.png" }
  ];

  let route = { view: "home", cardId: null };

  const readRoute = () => {
    const hash = window.location.hash.replace(/^#/, "");
    const match = hash.match(/^\/card\/(\d+)$/);

    if (match) {
      route = { view: "detail", cardId: Number(match[1]) };
      return;
    }

    route = { view: "home", cardId: null };
  };

  const goHome = () => {
    window.location.hash = "/";
  };

  $: currentCard = cards.find((card) => card.id === route.cardId) ?? null;

  onMount(() => {
    readRoute();
    window.addEventListener("hashchange", readRoute);

    return () => {
      window.removeEventListener("hashchange", readRoute);
    };
  });
</script>

<svelte:head>
  <title>Aiden V Full Art Demo</title>
</svelte:head>

<main>
  <h1>Zip Update</h1>
  <h4>Click your card to learn more</h4>
  {#if route.view === "detail" && currentCard}
    <section class="detail-page">
      <button class="back-link" on:click={goHome}>Back to cards</button>
      <p class="detail-label">{currentCard.title}</p>
      <div class="detail-card">
        <VFullArtCard image={currentCard.image} alt={currentCard.title} />
      </div>
    </section>
  {:else}
    <section class="card-row" aria-label="Six Aiden cards">
      {#each cards as card}
        <div class="card-stack">
          <VFullArtCard image={card.image} alt={card.title} href={`#/card/${card.id}`} />
        </div>
      {/each}
    </section>
  {/if}
</main>

<style>
  :global(html, body) {
    margin: 0;
    min-height: 100%;
  }

  :global(body) {
    font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
    color: #f5f7ff;
    background: #191923;
  }

  :global(*) {
    box-sizing: border-box;
  }

  main {
    width: min(1680px, calc(100vw - 48px));
    margin: 0 auto;
    padding: 50px 180px;
  }

  .card-row {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 48px 48px;
    align-items: start;
  }

  .card-stack {
    position: relative;
    z-index: 1;
    display: grid;
    gap: 16px;
    justify-items: center;
  }

  .back-link {
    border: 1px solid rgba(255, 255, 255, 0.22);
    background: rgba(255, 255, 255, 0.1);
    color: white;
    padding: 12px 18px;
    border-radius: 999px;
    font: inherit;
    cursor: pointer;
    backdrop-filter: blur(16px);
  }

  .back-link:hover {
    background: rgba(255, 255, 255, 0.16);
  }

  .detail-page {
    display: grid;
    justify-items: center;
    gap: 24px;
    min-height: calc(100vh - 128px);
    align-content: start;
  }

  .detail-label {
    margin: 0;
    font-size: clamp(1.4rem, 2vw, 2rem);
    font-weight: 700;
    letter-spacing: -0.03em;
  }

  .detail-card {
    width: min(540px, 100%);
  }

  @media (max-width: 1100px) {
    .card-row {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 720px) {
    main {
      width: min(100vw - 24px, 620px);
      padding-top: 32px;
    }

    .card-row {
      grid-template-columns: 1fr;
    }

    .detail-card {
      width: min(420px, 100%);
    }
  }
</style>
