# Pages

- file-system routing: nested folders = nested routes
- page.tsx -> special file that contains a react component responsible for the rout

# Layout

- layout.tsx -> special file that contains a component which is shared over multiple pages
- enables [partial rendering](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#3-partial-rendering): layout is preserved while page is rendered on page change
- a root layout is required!