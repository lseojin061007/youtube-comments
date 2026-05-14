# YouTube Comment

A Next.js web application built with React 19, Tailwind CSS v4, and the Vercel AI SDK. This project appears to be designed for handling, analyzing, or generating YouTube comments using Google's Generative AI.

## 🚀 Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (v16.2.6)
- **UI Library:** [React](https://react.dev/) (v19.2.4)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (v4)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **AI Integration:** [Vercel AI SDK](https://sdk.vercel.ai/docs) (`@ai-sdk/google`, `@ai-sdk/react`, `ai`)
- **Schema Validation:** [Zod](https://zod.dev/)
- **Icons:** [Lucide React](https://lucide.dev/)

## 🛠️ Getting Started

First, install the dependencies if you haven't already:

```bash
npm install
# or
yarn install
# or
pnpm install
```

Then, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

## ⚙️ Environment Variables

Since this project uses `@ai-sdk/google`, you will likely need to set up environment variables for the Google Gemini API.

Create a `.env.local` file in the root directory and add your API keys (refer to `.env.local` if it exists):

```env
GOOGLE_GENERATIVE_AI_API_KEY=your_api_key_here
```

## 📁 Project Structure

- `app/`: Contains the Next.js App Router layout and pages.
- `package.json`: Lists the project dependencies and scripts.

## 📚 Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!
