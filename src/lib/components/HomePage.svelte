<script>
  import VFullArtCard from "./VFullArtCard.svelte";

  export let cards = [];
  export let onNavigate;

  function parseClockTime(value) {
    const [minutes, seconds] = value.split(":").map(Number);
    return (minutes * 60) + seconds;
  }

  function formatClockTime(totalSeconds) {
    const minutes = Math.floor(totalSeconds / 60);
    const seconds = totalSeconds % 60;
    return `${minutes}:${String(seconds).padStart(2, "0")}`;
  }

  function formatDuration(totalSeconds) {
    const hours = Math.floor(totalSeconds / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;

    if (hours > 0) {
      return `${hours}h ${minutes}m ${seconds}s`;
    }

    return `${minutes}m ${seconds}s`;
  }

  $: fastestEntry = cards.reduce((best, card) => {
    const time = parseClockTime(card.stats.fastest);
    return !best || time < best.time ? { title: card.title, label: card.stats.fastest, time } : best;
  }, null);

  $: slowestEntry = cards.reduce((best, card) => {
    const time = parseClockTime(card.stats.slowest);
    return !best || time > best.time ? { title: card.title, label: card.stats.slowest, time } : best;
  }, null);

  $: totalBacktracks = cards.reduce((sum, card) => sum + card.stats.totalBacktracks, 0);
  $: totalTime = cards.reduce((sum, card) => sum + card.stats.totalTime, 0);

  $: backtrackDensityLeader = cards.reduce((leader, card) => {
    const ratio = card.stats.totalBacktracks / card.stats.totalTime;
    return !leader || ratio > leader.ratio ? { title: card.title, ratio } : leader;
  }, null);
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

<section class="group-stats" aria-label="Group recap stats">
  <div class="stats-grid">
    <article class="stat-card">
      <p class="stat-label">Collective fastest times</p>
      <h3>January 26th, 2026: <span class="orange-text">27 seconds</span></h3>
      <p class="stat-copy">...with an average time of 4.5 seconds!</p>
    </article>

    <article class="stat-card">
      <p class="stat-label">Collective slowest times</p>
      <h3>January 31st, 2026: <span class="orange-text">{formatDuration(414)}</span></h3>
      <p class="stat-copy">...and only 5 days later we averaged 1:09 per player</p>
    </article>

    <article class="stat-card">
      <p class="stat-label">Most backtracks per second</p>
      <h3>Aiden: <span class="orange-text">1.125</span> every second</h3>
      <p class="stat-copy">On February 5th, 2026 Aiden completed zip in 8 seconds with 9 backtracks.</p>
      <p class="stat-copy">There is nobody close to Aiden in this award.</p>
    </article>

    <article class="stat-card">
      <p class="stat-label">Most backtracks in a day</p>
      <h3>Luke: <span class="orange-text">41</span> backtracks in a day</h3>
      <p class="stat-copy">Blanco narrowly escapes this award with 40 in a day.</p>
    </article>

    <article class="stat-card">
      <p class="stat-label">Total backtracks for all players</p>
      <h3>{totalBacktracks}</h3>
    </article>

    <article class="stat-card">
      <p class="stat-label">Total time playing Zip</p>
      <h3>{formatDuration(totalTime)}</h3>
    </article>
  </div>
</section>

<style>
  .home-page {
    display: grid;
    gap: 2.5rem;
    margin-bottom: 4rem;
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

  .group-stats {
    display: grid;
    gap: 1.5rem;
  }

  .group-stats-header {
    display: grid;
    gap: 0.5rem;
  }

  .section-kicker {
    margin: 0;
    color: #ff9a7a;
    font-size: 0.82rem;
    font-weight: 700;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }

  h2 {
    margin: 0;
    color: #fff7ef;
    font-size: clamp(1.8rem, 3vw, 2.8rem);
  }

  .stats-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.25rem;
  }

  .stat-card {
    display: grid;
    gap: 0.75rem;
    padding: 1.35rem;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 1.5rem;
    background:
      radial-gradient(circle at top right, rgba(255, 91, 20, 0.12), transparent 32%),
      rgba(255, 255, 255, 0.04);
    box-shadow: 0 16px 50px rgba(0, 0, 0, 0.18);
  }

  .stat-label {
    margin: 0;
    color: rgba(255, 247, 239, 0.62);
    font-size: 0.9rem;
    font-weight: 600;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .stat-card h3 {
    margin: 0;
    color: #fff7ef;
    font-size: clamp(1.45rem, 2.5vw, 2rem);
    line-height: 1.1;
  }

  .stat-copy {
    margin: 0;
    color: rgba(255, 247, 239, 0.75);
  }

  @media (max-width: 1100px) {
    .card-row {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .stats-grid {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 720px) {
    .card-row {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .home-page {
      margin-bottom: 3rem;
    }
  }
</style>
