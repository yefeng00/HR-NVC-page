# HR-NVC Project Page

Project page for **High Resolution Neural Video Coding with Bi-directional Confidence-Guided Reference Information Modeling**, CVPR 2026 Highlight.

- Paper: https://openaccess.thecvf.com/content/CVPR2026/html/Ye_High_Resolution_Neural_Video_Coding_with_Bi-directional_Confidence-Guided_Reference_Information_CVPR_2026_paper.html
- Code: https://github.com/yefeng00/HR-NVC

The site is built with Astro, React, Tailwind CSS, and MDX. Page content is in `src/paper.mdx`; figures extracted from the paper are in `src/assets/`.

## Local development

Node.js 24 or later is required.

```bash
npm ci
npm run dev
```

Open `http://localhost:4321` in a browser.

## Validation and build

```bash
npm run check
npm run lint
npm run build
```

The static site is generated in `dist/`.

## GitHub Pages deployment

The included workflow deploys the site when changes are pushed to `main`. In the GitHub repository, open **Settings → Pages** and select **GitHub Actions** as the source. The workflow automatically supplies the repository-specific base path.

## Credits

Built with [Roman Hauksson-Neill's Academic Project Astro Template](https://github.com/RomanHauksson/academic-project-astro-template), adapted from Eliahu Horwitz's Academic Project Page Template and the Nerfies project page. The template is licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
