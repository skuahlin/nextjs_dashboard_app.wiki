# Fonts

- if a custom font needs to be loaded and the loading is slow the page switches the layout as soon as the custom font is loaded
- this might lead to bad user experience as for example buttons might move
- [Cumulative Layout Shift](https://web.dev/articles/cls?hl=de) -> evaluate performance
- use `next/font` module for optimization -> downloads font at build time

# Images

- use Next.js `<Image>` component for omptimization
- `import Image from 'next/image'`
- lazy loading by default
- prevents layout shifts
- resizes images automatically