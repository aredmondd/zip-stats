<script>
  import VFullArtCard from "./VFullArtCard.svelte";

  export let cards = [];
  export let onNavigate;
</script>

<div class="heading-thing">
    <h1>Welcome to <span class="orange-text">Zip Recap #4!</span></h1>
    <h3>click on your player card to learn more ...or keep scrolling to see stats about the entire group!</h3>
    <h3>left number = # of days played, right number = rank by average time</h3>
</div>
<section class="home-page" aria-label="Player cards">
  <div class="card-row">
    {#each cards as card}
      <div class="card-stack">
        <VFullArtCard
          image={card.image}
          alt={card.title}
          href={`/card/${card.slug}`}
          on:navigate={() => onNavigate?.(`/card/${card.slug}`)}
        />
      </div>
    {/each}
  </div>
</section>

<style>
  .home-page {
    display: grid;
    gap: 2.5rem;
  }

  .orange-text {
    color: #ff5b14;
  }

  .heading-thing {
    margin-bottom: 50px;
    text-align: center;
  }

  .heading-thing > h3 {
    opacity: 0.6;
    font-weight: 400;
    font-size: 15px;
    margin-bottom: -10px;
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
