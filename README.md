# GymCrewBuddies for the web: website

Public site for the GymCrewBuddies **web app**, served with GitHub Pages from the `main` branch at https://datawhisperers2.github.io/gymcrewbuddies-web-site/ (the app is at [`/app/`](https://datawhisperers2.github.io/gymcrewbuddies-web-site/app/)). The iPhone app has its own site, [gymcrewbuddies-site](https://github.com/DataWhisperers2/gymcrewbuddies-site).

- `index.html`: home page (features, screenshots, how to join a crew)
- `privacy.html`: privacy policy for the web app
- `support.html`: FAQ and contact
- `app/`: the web app itself. **Generated; don't edit by hand.** Rebuild it from the web app repo ([gymcrewbuddies-web](https://github.com/DataWhisperers2/gymcrewbuddies-web)) with `scripts/site.sh`, which builds its latest commit here and records which one in `app/BUILD.txt`.

Plain HTML and CSS, with no build step of its own. `style.css` and the icons match the iPhone site. Screenshots in `images/` come from the web app's demo mode.

To publish a new version of the web app: in `../gymcrewbuddies-web`, commit, then run `scripts/site.sh preview` and try it at http://localhost:4174/. Then commit and push here; Pages republishes in about a minute.
