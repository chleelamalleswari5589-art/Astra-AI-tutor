# Put Astra online

This project is prepared for a free Render web service.

## 1. Create a private GitHub repository

Create a **private** repository, then upload the contents of this `astra-ai-tutor` folder. Do not upload `.env`; it contains your Gemini key. The `.gitignore` file excludes it.

## 2. Connect it to Render

1. Sign in to Render and choose **New → Blueprint**.
2. Connect the private GitHub repository that contains `render.yaml`.
3. Render reads the file and asks for `GEMINI_API_KEY`. Enter the same Google AI Studio key from your local `.env`.
4. Choose the **Free** plan and deploy.

When the deploy finishes, Render gives you a public `onrender.com` link. Open that link to use Astra.

Free Render web services sleep after 15 minutes without visitors. The first visit after sleep can take about a minute to wake the service. Gemini free-tier availability and limits are controlled by Google and may vary by project.

Keep the repository private and never commit `.env` or share your API key. If you want the site visible to other people, share the public Render link, not the key.
