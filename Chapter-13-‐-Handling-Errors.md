# Good practice

- use try ... catch
- [error handling in general](https://nextjs.org/docs/app/building-your-application/routing/error-handling)

# [error.tsx](https://nextjs.org/docs/app/api-reference/file-conventions/error)

- catch-all for every error in one route segment
- renders a fallback UI 
- must be a client component
- two props: the error and a reset function to rerender the route correctly (hopefully)

# [notFound](https://nextjs.org/docs/app/api-reference/functions/not-found)

- use the next notFound() function for specific error handling
- notFound() throws an error, terminates the rendering and renders the UI specified in the [not-found.tsx](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) file
