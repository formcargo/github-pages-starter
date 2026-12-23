---
layout: default
title: Without the script
---

# Without the script

The same form as plain HTML. Sending it opens a short "Sending…" page.

<!-- The style takes your theme's font and colors. Keep this file free of blank lines, so Markdown pages keep it whole. -->
<style>
  form[action*="formcargo"] {
    display: grid;
    gap: 1em;
    max-width: 34em;
    margin: 1.5em 0;
    padding: 0;
    background: none;
  }
  form[action*="formcargo"] label { display: grid; gap: 0.375em; margin: 0; }
  form[action*="formcargo"] fieldset { margin: 0; padding: 0; border: 0; }
  form[action*="formcargo"] fieldset label { display: flex; align-items: center; }
  form[action*="formcargo"] :is(input:not([type="radio"]), select, textarea) {
    box-sizing: border-box;
    width: 100%;
    margin: 0;
    padding: 0.625em 0.75em;
    border: 1px solid color-mix(in srgb, currentColor 35%, transparent);
    border-radius: 0.5em;
    background: transparent;
    color: inherit;
    font: inherit;
  }
  form[action*="formcargo"] option { background: Canvas; color: CanvasText; }
  form[action*="formcargo"] textarea { min-height: 8em; }
  form[action*="formcargo"] button {
    justify-self: start;
    padding: 0.625em 1.25em;
    border: 1px solid currentColor;
    border-radius: 0.5em;
    background: transparent;
    color: inherit;
    font: inherit;
    font-weight: 600;
    cursor: pointer;
  }
  form[action*="formcargo"] p { margin: 0; }
</style>
<form action="https://in.formcargo.com/370a71204e3847e63d8075fe56e42710" method="post">
  <label>Name <input name="name" autocomplete="name" required></label>
  <label>Email <input type="email" name="email" autocomplete="email" required></label>
  <label>Message <textarea name="message" required></textarea></label>
  <button type="submit">Send</button>
</form>
