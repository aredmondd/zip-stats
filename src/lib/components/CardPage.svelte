<script>
  import VFullArtCard from "./VFullArtCard.svelte";

  export let card;
  export let onNavigate;

  const filters = ["7 days", "14 days", "30 days", "60 days", "90 days", "Since Last Recap", "All"];

    function formatTime(seconds) {
        if (seconds < 3600) {
            const m = Math.floor(seconds / 60);
            const s = seconds % 60;
            return `${m}:${String(s).padStart(2, '0')}`;
        }
        const h = Math.floor(seconds / 3600);
        const m = Math.floor((seconds % 3600) / 60);
        return `${h}h ${m}m`;
    }
</script>

<section class="card-page" style={`--accent:${card.accent};`}>
  <button class="back-link" type="button" on:click={() => onNavigate?.("/")}>
    Back to cards
  </button>

  <div class="page-shell">
    <div class="card-visual">
      <VFullArtCard image={card.image} alt={card.title} />
    </div>

    <div class="card-content">
      <div>
          <div class="card-header">
                <h1>{card.title}</h1>
                <button class="filter-pill">Download my playing card!</button>
          </div>

          <div class="stats-block">
            <h4>Games played: <span class="orange-text">{card.stats.gamesPlayed}</span></h4>
            <h4>Perfect games: <span class="orange-text">{card.stats.perfectGames}</span></h4>
            <h4>Average time: <span class="orange-text">{card.stats.average}</span></h4>
            <h4>Fastest: <span class="orange-text">{card.stats.fastest}</span></h4>
            <h4>Slowest: <span class="orange-text">{card.stats.slowest}</span></h4>
            <h4>Mode: <span class="orange-text">{card.stats.mode}</span></h4>
            <h4>Consistency Rating: <span class="orange-text">{card.stats.consistencyRating}</span></h4>
            <h4>Days played: <span class="orange-text">{card.stats.daysPlayed}</span></h4>
            <span class="newtext">New Data Points!</span>
            <h4>Total time played: <span class="orange-text" >{formatTime(card.stats.totalTime)}</span></h4>
            <h4>Average backtracks: <span class="orange-text" >{card.stats.avgBacktracks}</span></h4>
            <h4>Total backtracks: <span class="orange-text" >{card.stats.totalBacktracks}</span></h4>
            <h4>Median time of day played: <span class="orange-text" >{card.stats.medianTimeOfDay}</span></h4>
          </div>
      </div>

      <div class="notes-panel">
        <p>{card.summary}</p>

        <div class="awards">
          {#each card.awards as award}
            <span>{award}</span>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>

<style>

    .newtext {
        font-style: italic;
        padding-top: 10px ;
        color: #CFFDBC;
    }

  .card-page {
    display: grid;
    gap: 1.5rem;
  }

  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
  }

  .back-link {
    width: fit-content;
    border: 2px solid rgba(255, 255, 255, 0.18);
    background: rgba(255, 255, 255, 0.06);
    color: #fff7ef;
    padding: 0.8rem 1.15rem;
    border-radius: 999px;
    font: inherit;
    font-weight: 700;
    cursor: pointer;
    transition: background-color 180ms ease, border-color 180ms ease, transform 180ms ease;
  }

  .back-link:hover {
    background: rgba(255, 255, 255, 0.12);
    border-color: rgba(255, 255, 255, 0.32);
    transform: translateY(-1px);
  }

  .page-shell {
    display: grid;
    grid-template-columns: minmax(300px, 480px) minmax(0, 1fr);
    gap: 2rem;
    align-items: start;
    padding: 1.25rem;
    border-radius: 2rem;
    background:
      radial-gradient(circle at top left, color-mix(in srgb, var(--accent) 28%, transparent), transparent 38%),
      linear-gradient(180deg, rgba(255, 255, 255, 0.05), rgba(255, 255, 255, 0.02));
    border: 1px solid rgba(255, 255, 255, 0.08);
    box-shadow: 0 24px 90px rgba(0, 0, 0, 0.28);
  }

  .card-visual {
    min-width: 0;
  }

  .card-content {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    height: 100%;
  }

  h1 {
    margin: 0;
    color: #fff7ef;
    font-size: clamp(2.1rem, 4vw, 4rem);
    line-height: 0.95;
  }

  .filter-row {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    gap: 0.75rem;
  }

  .filter-pill {
    border: 2px solid rgba(255, 255, 255, 0.2);
    background: transparent;
    color: #fff7ef;
    padding: 0.7rem 1rem;
    border-radius: 999px;
    font: inherit;
    font-size: 1rem;
    cursor: pointer;
    transition: background-color 220ms ease, border-color 220ms ease, color 220ms ease, transform 220ms ease;
  }

  .filter-pill:hover{
    background: color-mix(in srgb, var(--accent) 75%, white 5%);
    border-color: transparent;
    color: #1b1210;
    transform: translateY(-1px);
  }

  .stats-block {
    display: grid;
    gap: 0.6rem;
  }

  .stats-block h4 {
    margin: 0;
    font-size: 1.08rem;
    font-weight: 500;
    color: rgba(255, 247, 239, 0.6);
  }

  .stats-block strong {
    font-weight: 800;
  }

  .notes-panel {
    display: grid;
    gap: 1rem;
    padding: 1.1rem 1.2rem;
    border-radius: 1.5rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.08);
  }

  .notes-panel p {
    margin: 0;
    color: rgba(255, 247, 239, 0.82);
    font-size: 1rem;
    line-height: 1.7;
  }

  .awards {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
  }

  .awards span {
    display: inline-flex;
    align-items: center;
    min-height: 2.5rem;
    padding: 0.55rem 0.9rem;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.09);
    color: #fff7ef;
    font-size: 0.95rem;
    font-weight: 700;
  }

    .orange-text {
        color: #ff5b14;
        opacity: 0.8;
        font-weight: bold;

    }

  @media (max-width: 980px) {
    .page-shell {
      grid-template-columns: 1fr;
    }

    .card-content {
      padding-right: 0;
    }
  }

  @media (max-width: 720px) {
    .page-shell {
      padding: 1rem;
      border-radius: 1.5rem;
    }

    .filter-pill {
      font-size: 0.95rem;
    }

    .stats-block h4 {
      font-size: 1rem;
    }
  }
</style>
