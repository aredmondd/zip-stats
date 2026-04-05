<script>
  import VFullArtCard from "./lib/components/VFullArtCard.svelte";

  const cards = Array.from({ length: 6 }, (_, index) => ({
    id: index + 1,
    title: `Aiden V Full Art ${index + 1}`
  }));
</script>

<svelte:head>
  <title>Aiden V Full Art Demo</title>
</svelte:head>

<main>
  <section class="hero">
    <p class="eyebrow">Standalone Svelte demo</p>
    <h1>V full art hover cards</h1>
    <p class="lede">
      This app mirrors the original selector-driven setup: the card stays flat at rest, and the
      original <code>v-full-art.css</code> treatment appears when the card is hovered.
    </p>
  </section>

  <section class="card-row" aria-label="Six Aiden cards">
    {#each cards as card}
      <VFullArtCard alt={card.title} />
    {/each}
  </section>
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
    width: min(1500px, calc(100vw - 48px));
    margin: 0 auto;
    padding: 56px 0 72px;
  }

  .hero {
    max-width: 720px;
    margin-bottom: 32px;
  }

  .eyebrow {
    margin: 0 0 10px;
    color: #8eb1ff;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }

  h1 {
    margin: 0;
    font-size: clamp(2.25rem, 5vw, 4.5rem);
    line-height: 0.95;
    letter-spacing: -0.05em;
  }

  .lede {
    max-width: 58ch;
    margin: 14px 0 0;
    color: rgba(245, 247, 255, 0.76);
    font-size: 1rem;
    line-height: 1.6;
  }

  code {
    font-family: "SFMono-Regular", Consolas, monospace;
  }

  .card-row {
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    gap: 20px;
    align-items: start;
  }

  @media (max-width: 1400px) {
    .card-row {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }

  @media (max-width: 780px) {
    main {
      width: min(100vw - 24px, 560px);
      padding-top: 32px;
    }

    .card-row {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }
  }

  @media (max-width: 520px) {
    .card-row {
      grid-template-columns: 1fr;
    }
  }
</style>
