# React Server Actions
- run directly on the server
- enhance [security](https://nextjs.org/blog/security-nextjs-server-components-actions) of the website
- progressive enhancement -> works even if javascript is diasbled on the clients machine
- integrated in Next.js caching

# Example
```javascript
// Server Component
export default function Page() {
  // Action
  async function create(formData: FormData) {
    'use server';
 
    // Logic to mutate data...
  }
 
  // Invoke the action using the "action" attribute
  return <form action={create}>...</form>;
}
```
# Notes
- After adding data use revalidatePath to ensure everything is up to date
- Update the [Client-Side Router Cache](https://nextjs.org/docs/app/building-your-application/caching#router-cache)
- redirect the user after he submitted the data using next.js `redirect` function

# Dynamic Routes
- [Dynamic Route Segements](https://nextjs.org/docs/app/building-your-application/routing/dynamic-routes)
- Syntax: Folder with `[folderName]` for example `[id]`