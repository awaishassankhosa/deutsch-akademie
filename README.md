# Deutsch Akademie — German A1–B2

A responsive, static German-learning app designed to run on **GitHub Pages**. No build step, package manager, backend, API key or account is required.

## Features

- Four CEFR levels: A1, A2, B1 and B2
- 24 original guided units with learning goals, grammar notes and bilingual examples
- Multiple-choice knowledge checks with immediate feedback
- Mark lessons complete and track progress by level
- Progress saved in the browser using `localStorage`
- Links to official DW and Goethe-Institut learning resources
- Responsive layout for desktop, tablet and mobile

## Run locally

Download or clone the repository, then open `index.html` in a browser. For a local web server, you can use the VS Code Live Server extension or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example, `deutsch-akademie`).
2. Upload **all files and folders** from this project to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish. Your site will be available at `https://YOUR-USERNAME.github.io/deutsch-akademie/`.

If you use a repository named `YOUR-USERNAME.github.io`, the site will be published at the root domain instead.

## Copyright and third-party resources

The explanations, example sentences, quizzes, layout and code in this project are original project content. The project links to third-party learning resources; it does **not** copy or host DW or Goethe-Institut lessons, videos, audio, exercises, logos or images.

- DW Learn German: https://learngerman.dw.com/
- Goethe-Institut free practice: https://www.goethe.de/en/spr/ueb.html
- Goethe-Institut Deutsch für dich: https://www.goethe.de/prj/dfd/en/home.cfm
- Nachrichtenleicht: https://www.nachrichtenleicht.de/

Free access does not necessarily mean permission to republish. Third-party names and materials remain the property of their respective owners. Check the terms and licence of each item before redistributing it. External links open the providers' own websites.

## Progress and privacy

Progress is stored only in the current browser's local storage. It is not synced between devices and may be lost if browser data is cleared. No personal information is requested or transmitted by this app.

## Licence

The original source code and original learning content in this repository are released under the MIT License. This licence does not apply to third-party resources linked from the app.
