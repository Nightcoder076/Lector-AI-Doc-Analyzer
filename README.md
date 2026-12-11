# Lector

Lector is a document intelligence web app backed by the Groq API.

## Deploy

1. Import this public GitHub repository into [Vercel](https://vercel.com/new).
2. In the Vercel project settings, add the `GROQ_API_KEY` environment variable with your Groq API key.
3. Deploy the project and open the deployment URL.

The Groq key must be configured as a server-side environment variable. Do not commit `.env` or paste the key into client-side code.

For local development, copy `.env.example` to `.env`, add your key, and run the project with the Vercel CLI (`vercel dev`).
