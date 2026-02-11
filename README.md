# Lab: Building a Next.js AI Page

### Lab Goal

Students will build a Next.js page that calls an AI API from the server and displays AI-generated text or images in the browser. By the end, you’ll understand how AI fits into a modern React + Next.js workflow.

---

## Learning Objectives

By completing this lab, you will be able to:

* Create a Next.js app using the App Router
* Build a server-side API route in Next.js
* Call an AI API securely from the backend
* Display AI-generated content in a React component
* Understand client vs server responsibilities in AI apps

---

## Prerequisites

You should already know:

* Basic React (components, state, props)
* JavaScript ES6+
* How APIs work (requests & responses)
* How to use environment variables

---

## Lab Scenario

You’re building a simple AI-powered page where users can enter a prompt and receive AI-generated output—such as a short paragraph, idea list, or image description.

---

## Step-by-Step Instructions

### Part 1: Project Setup

1. Create a new Next.js app:

   ```bash
   npx create-next-app ai-next-lab
   cd ai-next-lab
   npm run dev
   ```

2. Open the project in your code editor.

3. Verify the app runs at `http://localhost:3000`.

---

### Part 2: Environment Configuration

1. Create a `.env.local` file:

   ```env
   OPENAI_API_KEY=your_api_key_here
   ```

2. Explain:

   * Why API keys **must not** be exposed to the client
   * How Next.js protects server-side environment variables

---

### Part 3: Create an AI API Route

1. Inside the `app/api` folder, create:

   ```
   app/api/ai/route.js
   ```

2. Implement a POST handler that:

   * Accepts a prompt from the request body
   * Sends it to the AI API
   * Returns the generated result as JSON

3. Discuss:

   * Server-only execution
   * Why AI calls belong in API routes, not components

---

### Part 4: Build the AI Page UI

1. Create a new page:

   ```
   app/ai/page.jsx
   ```

2. Add:

   * A text input or textarea for the prompt
   * A button to submit
   * A loading indicator
   * A section to display AI output

3. Use `fetch()` to call `/api/ai` from the client.

---

### Part 5: Display AI Output

1. Store the AI response in React state.
2. Render the generated text or image dynamically.
3. Handle:

   * Empty input
   * Loading state
   * Error messages

---

## Expected Output

Students should have a working page where:

* A user enters a prompt
* Clicks a button
* Receives AI-generated content on the page

Example:

> **Prompt:** “Give me 3 startup ideas using AI”
> **Result:** AI-generated response displayed below the form
