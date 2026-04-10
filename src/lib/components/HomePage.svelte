<script>
  import VFullArtCard from "./VFullArtCard.svelte";

  export let cards = [];
  export let onNavigate;
</script>

<section class="home-page" aria-label="Player cards">
  <div class="home-copy">
    <p class="eyebrow">Zip Recap #4</p>
    <h1>Pick a card page</h1>
    <p class="lede">
      Every player now gets their own route with the same layout, powered by shared JSON data.
    </p>
  </div>

  <div class="card-row">
    {#each cards as card}
      <div class="card-stack">
        <VFullArtCard
          image={card.image}
          alt={card.title}
          href={`/card/${card.slug}`}
          on:navigate={() => onNavigate?.(`/card/${card.slug}`)}
        />
        <a class="card-name" href={`/card/${card.slug}`} on:click|preventDefault={() => onNavigate?.(`/card/${card.slug}`)}>
          {card.title}
        </a>
      </div>
    {/each}
  </div>
</section>

<style>
  .home-page {
    display: grid;
    gap: 2.5rem;
  }

  .home-copy {
    display: grid;
    gap: 0.75rem;
    max-width: 42rem;
  }

  .eyebrow {
    margin: 0;
    color: #ff9a7a;
    font-size: 0.95rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    text-transform: uppercase;
  }

  h1 {
    margin: 0;
    color: #fff7ef;
    font-size: clamp(2.2rem, 4vw, 4.4rem);
    line-height: 0.95;
  }

  .lede {
    margin: 0;
    color: rgba(255, 247, 239, 0.78);
    font-size: 1.05rem;
    line-height: 1.6;
  }

  .card-row {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 3rem;
    align-items: start;
  }

  .card-stack {
    display: grid;
    gap: 1rem;
    justify-items: center;
  }

  .card-name {
    color: #fff7ef;
    font-size: 1.15rem;
    font-weight: 700;
    letter-spacing: 0.02em;
    text-decoration: none;
  }

  .card-name:hover {
    color: #ffb294;
  }

  @media (max-width: 1100px) {
    .card-row {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 720px) {
    .card-row {
      grid-template-columns: 1fr;
      gap: 2rem;
    }
  }
</style>
