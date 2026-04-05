<script>
  import { onMount } from "svelte";
  import VFullArtCard from "./lib/components/VFullArtCard.svelte";

  const cards = Array.from({ length: 6 }, (_, index) => ({
    id: index + 1,
    title: `Card ${index + 1}`
  }));

  let selectedCardId = null;
  let route = { view: "home", cardId: null };

  const readRoute = () => {
    const hash = window.location.hash.replace(/^#/, "");
    const match = hash.match(/^\/card\/(\d+)$/);

    if (match) {
      route = { view: "detail", cardId: Number(match[1]) };
      selectedCardId = null;
      return;
    }

    route = { view: "home", cardId: null };
  };

  const openCard = (id) => {
    selectedCardId = id;
  };

  const closeCard = () => {
    selectedCardId = null;
  };

  const goToCard = (id) => {
    window.location.hash = `/card/${id}`;
  };

  const goHome = () => {
    window.location.hash = "/";
    selectedCardId = null;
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
  {#if route.view === "detail" && currentCard}
    <section class="detail-page">
      <button class="back-link" on:click={goHome}>Back to cards</button>
      <p class="detail-label">{currentCard.title}</p>
      <div class="detail-card">
        <VFullArtCard cardId={currentCard.id} alt={currentCard.title} on:select={() => {}} />
      </div>
    </section>
  {:else}
    {#if selectedCardId !== null}
      <button class="backdrop" aria-label="Close selected card" on:click={closeCard}></button>
    {/if}

    <section class="card-row" aria-label="Six Aiden cards">
      {#each cards as card}
        <div class:selected={selectedCardId === card.id} class="card-stack">
          <VFullArtCard
            cardId={card.id}
            alt={card.title}
            on:select={() => openCard(card.id)}
          />

          {#if selectedCardId === card.id}
            <button class="player-link" on:click={() => goToCard(card.id)}>
              View {card.title}
            </button>
          {/if}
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
    background:
      radial-gradient(circle at top, rgba(44, 111, 255, 0.18), transparent 35%),
      linear-gradient(180deg, #10131d 0%, #171d2a 45%, #0a0e16 100%);
  }

  :global(*) {
    box-sizing: border-box;
  }

  main {
    width: min(1680px, calc(100vw - 48px));
    margin: 0 auto;
    padding: 224px 180px;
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

  .card-stack.selected {
    z-index: 3;
  }

  .player-link,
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

  .player-link:hover,
  .back-link:hover {
    background: rgba(255, 255, 255, 0.16);
  }

  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 2;
    border: 0;
    background: rgba(0, 0, 0, 0.48);
    cursor: default;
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
