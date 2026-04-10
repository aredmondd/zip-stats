<script>
  import { onMount } from "svelte";
  import HomePage from "./lib/components/HomePage.svelte";
  import CardPage from "./lib/components/CardPage.svelte";
  import cards from "./lib/data/cards.json";

  let route = { view: "home", slug: null };

  const readRoute = () => {
    const { pathname } = window.location;
    const match = pathname.match(/^\/card\/([^/]+)$/);

    if (match) {
      route = { view: "detail", slug: decodeURIComponent(match[1]) };
      return;
    }

    route = { view: "home", slug: null };
  };

  const navigate = (path) => {
    if (window.location.pathname === path) {
      return;
    }

    window.history.pushState({}, "", path);
    readRoute();
  };

  $: currentCard = cards.find((card) => card.slug === route.slug) ?? null;

  onMount(() => {
    readRoute();
    window.addEventListener("popstate", readRoute);

    return () => {
      window.removeEventListener("popstate", readRoute);
    };
  });
</script>

<svelte:head>
  <title>Zip Recap #4</title>
</svelte:head>

<main>
  {#if route.view === "detail" && currentCard}
    <CardPage card={currentCard} onNavigate={navigate} />
  {:else if route.view === "detail"}
    <section class="missing-page">
      <p class="missing-label">That card page doesn’t exist.</p>
      <button class="back-link" type="button" on:click={() => navigate("/")}>Back to cards</button>
    </section>
  {:else}
    <HomePage {cards} onNavigate={navigate} />
  {/if}
</main>

<style>
  :global(html, body) {
    margin: 0;
    min-height: 100%;
  }

  :global(body) {
    font-family: "Inter", "Avenir Next", Avenir, "Segoe UI", sans-serif;
    color: #f5f7ff;
    background:
      radial-gradient(circle at top left, rgba(255, 112, 92, 0.16), transparent 26%),
      radial-gradient(circle at top right, rgba(104, 145, 255, 0.14), transparent 22%),
      #191923;
  }

  :global(*) {
    box-sizing: border-box;
  }

  main {
    width: min(1480px, calc(100vw - 48px));
    margin: 0 auto;
    padding: 50px 72px 72px;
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

  .missing-page {
    display: grid;
    gap: 1rem;
    justify-items: start;
    align-content: start;
  }

  .missing-label {
    margin: 0;
    font-size: clamp(1.4rem, 2vw, 2.1rem);
    font-weight: 700;
    letter-spacing: -0.03em;
  }

  @media (max-width: 1100px) {
    main {
      padding-inline: 32px;
    }
  }

  @media (max-width: 720px) {
    main {
      width: min(100vw - 24px, 620px);
      padding: 32px 0 48px;
    }
  }
</style>
