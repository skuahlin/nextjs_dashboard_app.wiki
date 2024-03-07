# React Server Actions
- run directly on the server
- enhance security of the website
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