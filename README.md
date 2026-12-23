# Contact form for GitHub Pages

A Jekyll site with a contact form that works on GitHub Pages. GitHub Pages only serves files, so the form sends to [FormCargo](https://formcargo.com), which blocks spam and saves each submission in an inbox. No server, Action or plugin.

**[See it live](https://formcargo.github.io/github-pages-starter/)**

## Make it yours

1. Press **Use this template**, then **Create a new repository**.
2. [Create a free form](https://formcargo.com/login) and copy its address from the Setup tab.
3. In your new repository, open `_config.yml` and paste the address as `formcargo_form`.
4. In **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

Your site is live a minute or two later. Send the form once: the message shows up in your FormCargo inbox.

## Add the form to a site you already have

Copy [`_includes/contact-form.html`](_includes/contact-form.html) into your site's `_includes` folder, add `formcargo_form` to your `_config.yml`, and put this on any page:

```liquid
{% include contact-form.html %}
```

It takes your theme's font and colors, light or dark. Checked with Minima, Minimal Mistakes, Just the Docs and GitHub's own Primer, Cayman, Slate and Minimal themes.

Not using Jekyll? Paste the same form into your HTML and put your address in its `action`.

## Good to know

- **The address isn't a secret.** It can only receive submissions, never read them, so a public repository is fine.
- **The script is optional.** It keeps visitors on your page. Without it, the spam check runs on a short "Sending…" page.
- **Only your site can send.** In the form's Security tab, turn on Allowed websites and add `https://your-name.github.io`.
- **More fields?** Add any input with a `name`. It shows up in your inbox under that name.

MIT licensed.
