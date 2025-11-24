## 1. What is Next.js?
Next.js is a **React framework** that adds powerful features like:
- Server-side rendering (SSR)
- Static site generation (SSG)
- API routes
- File-based routing
- Image optimization  
It improves SEO, performance, and developer experience.

---
## 2. Difference between React and Next.js

| Feature | React | Next.js |
|--------|--------|---------|
| Type | JavaScript Library | Full React Framework |
| Rendering | CSR only | CSR, SSR, SSG, ISR |
| Routing | Uses React Router | Built-in file-based routing |
| SEO | Weak | Strong (SSR/SSG) |
| Performance | Manual optimization | Automatically optimized |
| Backend | Not included | API routes built-in |

---
## 3. What is Server-Side Rendering (SSR)?
Server-Side Rendering means:
- The page is **rendered on the server** for every request.
- Server returns fully prepared HTML.
- Faster initial load + better SEO.

---
## 4. What is Client-Side Rendering (CSR)?
Client-Side Rendering means:
- Browser loads a blank HTML page.
- JavaScript runs on the client and renders UI.
- SEO is weaker because page content loads after JS execution.

---
## 5. How does routing work in Next.js?
Next.js uses **file-based routing**, meaning:
- Every file inside the `pages/` or `app/` directory becomes a route.
- Example:  
  - `pages/index.js` → `/`  
  - `pages/about.js` → `/about`

---

## 6. What is a dynamic route?
Dynamic routes allow you to create pages for dynamic data using **square brackets**.

Example: pages/products/[id].js


---

## 7. What are API Routes in Next.js?
API Routes allow you to create backend endpoints inside your Next.js project.

Example file:pages/api/user.js
---

## 8. What is getStaticProps used for?
`getStaticProps` is used for **Static Site Generation (SSG)**.  
It runs **at build time** and returns props for the page.

Used for:
- Fetching data once  
- Fast pages  
- SEO-focused content  

---

## 9. What is the purpose of the app directory in Next.js?
The `app/` directory (Next.js 13+) supports:

- React Server Components  
- Layouts  
- Improved routing  
- Server actions  
- Better performance and structure  

It replaces the old `pages/` directory for modern apps.

---
## 10. What is the use of the Image component in Next.js?
The `Image` component provides:
- Automatic image optimization  
- Lazy loading  
- Responsive images  
- Better performance  
- Faster page load  

Example:
```jsx
import Image from 'next/image';

<Image src="/logo.png" width={200} height={200} alt="Logo" />