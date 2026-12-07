<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="React Fundamentals: an atom symbol appears, orbit by orbit.">
  </picture>
</p>

A first React project built with Vite while following a course on components, props and rendering lists. It is a work in progress and does not build yet. See [Known issues](#known-issues).

![React](https://img.shields.io/badge/React-19-1A1B3A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-7-1A1B3A?logo=vite&logoColor=F0ABFC)
![Status](https://img.shields.io/badge/status-work_in_progress-F0ABFC?labelColor=1A1B3A)

## What is here

- `src/main.jsx` renders a one-page profile directly into `#root`: a header with the Vite and React logos, a list of goals, a button and a footer.
- `src/app/landing/` (`Header`, `MainBody`, `Footer`, `index`) and `src/components/` (`ProjectCard`, `TechStackCard`, `YellowBorder`) are created for the next step, splitting the page into components. The files are empty so far, as are their stylesheets.
- The git history follows the course: a components assignment, props, and rendering a list with the `key` prop.

## Known issues

`npm run build` fails because `src/main.jsx`:

- imports `./assets/vite.svg`, which is not in `src/assets`,
- imports `./profile.css`, but the file is `src/app/landing/profile.css` (and empty),
- uses `<H1>` where the heading should be the lowercase `<h1>`.

## Run it

```bash
npm install
npm run dev
```

After fixing the three issues above, `npm run build` produces a production build.

## Project structure

```
src/
├── main.jsx            the page, rendered with createRoot
├── index.css
├── app/landing/        empty component files for the split
├── components/         empty card components
└── assets/             github.svg, react.svg, right-arrow.svg
```

Another React practice repository: [React](https://github.com/Nayeemshaik29/React). A finished small app: [WeatherApp.](https://github.com/Nayeemshaik29/WeatherApp.).

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
