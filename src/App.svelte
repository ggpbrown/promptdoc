<script>
  import { marked } from 'marked';

  let markdownInput = "";
  let showPreview = true;
  let fontSize = 'medium';

  function copyAndClear() {
    navigator.clipboard.writeText(markdownInput);
    markdownInput = "";
  }
</script>

<style>
  .sidebar-toggle {
    cursor: pointer;
    transition: transform 0.2s;
  }
  .sidebar-toggle:hover {
    transform: scale(1.1);
  }

  h1, h2 {
    font-family: 'Helvetica Neue', sans-serif;
  }

  .prose :global(p) {
    margin: 0.25em 0;
  }

  .prose-invert {
    color: #ffffff;
  }

  .app-container {
    display: flex;
    height: 100vh;
    width: 100vw;
    background-color: #1a1a1a;
    color: white;
    font-family: 'Helvetica Neue', sans-serif;
    padding: 24px;
  }

  .content-wrapper {
    display: flex;
    flex-direction: column;
    width: 100%;
    max-width: 960px;
    margin: 0 auto;
    background-color: #222;
    border: 1px solid #333;
    border-radius: 12px;
    box-shadow: 0 0 12px rgba(0, 0, 0, 0.4);
    overflow: hidden;
  }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 20px;
    border-bottom: 1px solid #333;
    background-color: #2a2a2a;
    font-size: 0.875rem;
  }

  .flex {
    display: flex;
    flex-direction: row;
    height: calc(100% - 64px);
    gap: 24px;
    align-items: flex-start;
  }

  aside {
    padding: 24px;
    border-right: 1px solid #333;
    background-color: #1f1f1f;
    box-sizing: border-box;
    flex: 1;
    max-width: 280px;
    border-radius: 0 12px 12px 0;
  }

  main {
    flex: 1;
    display: flex;
    flex-direction: column;
    padding: 24px;
    box-sizing: border-box;
    overflow-y: auto;
  }

  textarea {
    width: 100%;
    padding: 12px;
    background-color: #111;
    border: 1px solid #444;
    border-radius: 6px;
    color: white;
    resize: vertical;
    min-height: 100px;
    max-height: 400px;
    font-family: 'Helvetica Neue', sans-serif;
    box-sizing: border-box;
  }

  textarea.small {
    font-size: 12px;
  }
  textarea.medium {
    font-size: 16px;
  }
  textarea.large {
    font-size: 20px;
  }

  button {
    margin-top: 16px;
    background-color: #38bdf8;
    color: black;
    padding: 8px 16px;
    border-radius: 4px;
    border: none;
    font-weight: bold;
    cursor: pointer;
  }

  button:hover {
    background-color: #0ea5e9;
  }

  button[selected] {
    background-color: #333;
    color: #fff;
    font-weight: bold;
  }

  .preview {
    margin-top: 24px;
    font-size: 14px;
    line-height: 1.5;
    overflow-wrap: break-word;
  }

  .markdown-favs ul {
    padding-left: 20px;
    color: #ccc;
    font-size: 14px;
  }

  .markdown-favs code {
    background-color: #333;
    padding: 2px 6px;
    border-radius: 4px;
    color: #eee;
  }
</style>

<div class="app-container">
  <div class="content-wrapper">
    <header>
      <h1 class="text-3xl font-bold">PromptDoc</h1>
      <button
        class="sidebar-toggle text-sm text-neutral-400 hover:text-white"
        on:click={() => showPreview = !showPreview}
        title="Toggle Preview"
      >
        {showPreview ? 'Hide Preview' : 'Show Preview'}
      </button>
    </header>

    <div class="flex">
      <aside>
        <div class="text-lg font-semibold mb-4">Markdown Favs</div>
        <ul>
          <li><code>**bold**</code></li>
          <li><code>*italic*</code></li>
          <li><code>***bold italic***</code></li>
          <li>Complete list click <code>**here**</code></li>
        </ul>

        <div class="text-lg font-semibold mt-8 mb-2">Templates</div>
        <ul class="text-sm text-neutral-400 italic">
          <li>Coming soon...</li>
        </ul>
      </aside>

      <main>
        <section>
          <h2 class="text-lg font-semibold mb-2">Compose Prompt</h2>
          <div class="flex items-center gap-2 mb-2">
            <span class="text-sm">Font size:</span>
            <button on:click={() => fontSize = 'small'} selected={fontSize === 'small'}>a</button>
            <button on:click={() => fontSize = 'medium'} selected={fontSize === 'medium'}>A</button>
            <button on:click={() => fontSize = 'large'} selected={fontSize === 'large'}>A+</button>
          </div>
          <textarea
            bind:value={markdownInput}
            placeholder="Write your prompt using markdown..."
            class={fontSize}
          ></textarea>
          <button on:click={copyAndClear}>Copy Markdown & Clear</button>
        </section>

        {#if showPreview}
          <section class="preview">
            {@html marked(markdownInput)}
          </section>
        {/if}
      </main>
    </div>
  </div>
</div>
