# I. Initial Set-Up

1. If you haven't already, **create a GitHub account**. You'll need this to save and host your code.
1. Copy the [Google Sheet Template](https://docs.google.com/spreadsheets/d/1VHPmKI2mkyQCg2HPe4zXzK8YmhvGRcIrXf0qXoiwRUo/). ([Direct download link.](https://docs.google.com/spreadsheets/d/1VHPmKI2mkyQCg2HPe4zXzK8YmhvGRcIrXf0qXoiwRUo/copy))  
1. **Share** the entire sheet via link. Make sure it is **View Only** — do not allow anyone to edit.  
1. Fork a copy of **Charadex: RP**. This will allow you to pull in future updates from the original project. 
  1. Name it in a way that reflects your new RP Group. If you're using github pages, the URL will include your github username and the project name by default.

> [!NOTE]  
> Note that if you're using github pages to host your site, your repo must be public. If you want to keep your repository (and its contents) private, you'll need to create a new repo using Templates instead. This may make it difficult to pull in future updates, however it will hide your repo from others viewing the fork list from the Charadex: RP directory.

# II. Getting Ready to Host

These are the changes you should to make before you host anywhere.

## Update Site Metadata

You only need to really make these changes on the `index.html` file - but if you want your site links and indexing to look right, you should do it on every page.

1. Update `<title>Charadex</title>` with your website name.
1. Update `<meta name="url" content="https://www.charadex.com/" />` with your intended site URL.
1. Update `<meta name="description" content="A tool for organizing small ARPGs and species.">` with your site's description.

## Change the Site Config

Find the config.js file in `styles/js/config.js` and update the following:

**Site**
- `title`: Your site title
- `online`: Your site URL
- `local`: Your site description

**Sheet**
- `id`: Your sheet ID
- `pages`: The names of pages in your google sheet, lowercase with spaces.
- `options`: Fill this with the options from your sheet. They'll need to be added/updated whenever the options in sheets change.

## Images

Find the assets folder to update the following:

- `bg-image.png`: An optional background image on your site, currently responsible for the stripe pattern on the default site.
- `meta.png`: Image that shows up in embedded links to your site 
- `favicon.png`: The little icon next to your site name in browser tabs

## Other Files
Check these files and update any important links and information.
- `index.html`
- `includes/header.html`
- `includes/footer.html`
- `info/creation.html`
- `info/info_templates.html`
- `info/mechanics.html`
- `info/premise.html`
- `info/rules.html`
- `info/settings.html`

---

Next, you'll want to learn about [Version Control](https://github.com/JuniJwi/charadex-rp/wiki/Version-Control).