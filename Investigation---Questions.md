I'm just jotting a few thought down, so I won't forget to look into this. But anyone who stumbles upon this page with answers to to my questions, get in touch!

## 04/04/2021
Strapi needs hosting on a server that provides database options. Heroku is a popular option and has free tiers for small projects. First tests setting it up with PostgreSQL were unsuccessful though, but Heroku is still quite mysterious to me at the moment.

## 29/03/2021
In order to implement certain features we would need things like a *database system*, maybe *user authentication*, and so forth. Since we are using a very simple serverless, static site, we need extra services. I'm currently looking into [Strapi](https://strapi.io/), based on this comment https://github.com/nuxt/content/issues/37#issuecomment-665193675 in a Nuxt issues thread. Can we use this headless API server to get content in the hub? The only block seems the database. Does Netlify support nosql or Mongo or whatever system is cool right now? 