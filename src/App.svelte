<script>
  import { marked } from 'marked';
  import { writable } from 'svelte/store';

 let markdown = '';
  const fontSizes = {
    sm: '1rem',
    base: '1.2rem',
    lg: '1.3rem',
  };
  let fontSize = 'base';

  $: htmlPreview = marked(markdown);

  function copyAndClearMarkdown() {
  navigator.clipboard.writeText(markdown);
  markdown = '';
}

  function setFontSize(size) {
    fontSize = size;
  }
</script>

<style>
  .container {
    display: flex;
    flex-direction: row;
    gap: 1.5rem;
    min-height: 0;
    flex: 1;
  }

  textarea,
  .preview {
    flex: 1;
    resize: vertical;
    border: 1px solid #d1d5db; /* gray-300 */
    border-radius: 0.375rem;
    box-shadow: 0 1px 2px rgb(0 0 0 / 0.05);
    background: white;
    color: #1f2937; /* gray-900 */
    padding: 1rem;
    min-height: 13rem; /* reduced by about one-third from 20rem */
    font-family: 'Segoe UI', sans-serif, sans-serif;
    overflow: auto;
  }

  h1, label, button, a {
    font-family: 'Segoe UI', sans-serif, sans-serif;
  }

  button {
    cursor: pointer;
    border-radius: 0.375rem;
    border: 1px solid #2563eb; /* blue-600 */
    background-color: white;
    color: #2563eb;
    padding: 0.25rem 0.75rem;
    font-weight: 600;
    transition: background-color 0.2s;
  }

  button:hover {
    background-color: #eff6ff; /* blue-50 */
  }

  .font-size-buttons {
    display: flex;
    gap: 0.75rem;
    margin-bottom: 1rem;
    align-items: center;
  }

  .font-size-buttons button {
    border-color: #2563eb;
  }

  .font-size-buttons button.active {
    background-color: #2563eb;
    color: white;
  }

  .font-size-sm {
    font-size: 1rem;
  }

  .font-size-base {
    font-size: 1.2rem;
  }

  .font-size-lg {
    font-size: 1.4rem;
  }

  .copy-button {
    margin-top: 0.5rem;
    margin-bottom: 1rem;
    background-color: #2563eb;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 0.375rem;
    box-shadow: 0 1px 2px rgb(0 0 0 / 0.1);
  }

  .copy-button:hover {
    background-color: #1d4ed8; /* blue-700 */
  }

  .live-preview-label {
    margin-top: 1.5rem;
    font-weight: 600;
    font-size: 1.125rem;
    color: #374151; /* gray-700 */
  }

  .preview-content {
    max-width: none;
  }

  a {
    color: #2563eb;
    font-size: 0.875rem;
    text-decoration: none;
  }

  a:hover {
    text-decoration: underline;
  }
</style>

<div style="min-height: 100vh; background-color: #f3f4f6; color: #111827; padding: 1.5rem; font-family: 'Segoe UI', sans-serif;">
  <h1 style="font-size: 2.5rem; font-weight: 700; color: #2563eb; margin-bottom: 1.5rem;">📝 PromptDoc</h1>

  <div class="font-size-buttons" aria-label="Font size controls">
    <button
      class="font-size-sm {fontSize === 'sm' ? 'active' : ''}"
      on:click={() => setFontSize('sm')}
      style="font-size: 1rem;"
      aria-pressed={fontSize === 'sm'}
      type="button"
    >
      Small
    </button>
    <button
      class="font-size-base {fontSize === 'base' ? 'active' : ''}"
      on:click={() => setFontSize('base')}
      style="font-size: 1.2rem;"
      aria-pressed={fontSize === 'base'}
      type="button"
    >
      Medium
    </button>
    <button
      class="font-size-lg {fontSize === 'lg' ? 'active' : ''}"
      on:click={() => setFontSize('lg')}
      style="font-size: 1.4rem;"
      aria-pressed={fontSize === 'lg'}
      type="button"
    >
      Large
    </button>
  </div>

  <div class="container">
    <div style="display: flex; flex-direction: column; flex: 1; min-height: 0;">
      <label for="markdown-input" style="font-weight: 600; font-size: 1.125rem; color: #374151;">🧠 Write Your Prompt</label>
      <textarea
        id="markdown-input"
        bind:value={markdown}
        style="font-size: {fontSizes[fontSize]};"
        placeholder="Start writing your prompt here using Markdown..."
      ></textarea>
      <button class="copy-button" on:click={copyAndClearMarkdown} type="button">
  📋 Copy & Clear
</button>
    </div>

    <div style="display: flex; flex-direction: column; flex: 1; min-height: 0;">
      <label class="live-preview-label" for="markdown-preview">📄 Live Preview</label>
      <div
        id="markdown-preview"
        class="preview"
        style="font-size: {fontSizes[fontSize]};"
      >
        <div class="preview-content">
          {@html htmlPreview}
        </div>
      </div>
    </div>
  </div>
</div>