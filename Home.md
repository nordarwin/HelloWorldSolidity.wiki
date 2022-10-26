
# Svelte Examples
1. [Primer Programa](#Topic-title-0)


**# Svelte Tutorial 01**
_## by Darwin Gomez_

```
<script>
  let name = "Darwin";
</script>

  <h5>Vite + Svelte</h5>
  <h5>Hello: {name}</h5>

<style>
</style>

```

2. [Segundo Programa](#Topic-subtitle-1)


**# Svelte Tutorial 02**
_## by Darwin Gomez_

```
<script></script>
<p>Styled!</p>

<style>
	p {
		color: purple;
		font-family: 'Comic Sans MS', cursive;
		font-size: 2em;
	}
</style>
```



3. [Tercer Programa](#Topic-subtitle-2)


**# Svelte Tutorial 03**
_## by Darwin Gomez_

```
<script>
  import svelteLogo from './assets/svelte.svg'
  import Counter from './lib/Counter.svelte'
</script>

<main>
  <div>
    <a href="https://vitejs.dev" target="_blank"> 
      <img src="/vite.svg" class="logo" alt="Vite Logo" />
    </a>
    <a href="https://svelte.dev" target="_blank"> 
      <img src={svelteLogo} class="logo svelte" alt="Svelte Logo" />
    </a>
  </div>
  <h1>Vite + Svelte</h1>

  <div class="card">
    <Counter />
  </div>

  <p>
    Check out <a href="https://github.com/sveltejs/kit#readme" target="_blank">SvelteKit</a>, the official Svelte app framework powered by Vite!
  </p>

  <p class="read-the-docs">
    Click on the Vite and Svelte logos to learn more
  </p>
</main>

<style>
  .logo {
    height: 6em;
    padding: 1.5em;
    will-change: filter;
  }
  .logo:hover {
    filter: drop-shadow(0 0 2em #646cffaa);
  }
  .logo.svelte:hover {
    filter: drop-shadow(0 0 2em #ff3e00aa);
  }
  .read-the-docs {
    color: #888;
  }
</style>

```

**# Counter Svelte**
_## by Darwin Gomez_

```
<script>
  let count = 0
  const increment = () => {
    count += 1
  }
</script>

<button on:click={increment}>
  count is {count}
</button>
```


4. [Cuarto Programa](#Topic-subtitle-3)


**# Svelte Tutorial 01**
_## by Darwin Gomez_

```
<script>
  let name = "Darwin";
</script>

  <h5>Vite + Svelte</h5>
  <h5>Hello: {name}</h5>

<style>
</style>

```

