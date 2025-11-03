# ALX Listing App

This project is an Airbnb clone listing page built with Next.js, TypeScript, and Tailwind CSS. The main goal is to create a well-structured, maintainable application that displays property listings.

## Project Structure

This project uses the Next.js Pages Router. Key directories include:

* `/pages`: Contains all app pages. Each file becomes a route (e.g., `pages/index.tsx` is the homepage).
* `/components`: Contains all reusable React components.
    * `/components/common`: Contains very generic, reusable components like Buttons, Cards, and Inputs.
* `/interfaces`: Contains all TypeScript interface definitions for the project.
* `/constants`: Contains all constant values, such as API URLs or site-wide text.
* `/public/assets`: Contains all static assets like images, icons, and SVGs.
* `/styles`: Contains global stylesheets.

## How to Run Locally

1.  **Install dependencies:**
    ```bash
    npm install
    ```
    (or `yarn install`)

2.  **Run the development server:**
    ```bash
    npm run dev
    ```
    (or `yarn dev`)

3.  Open [http://localhost:3000](http://localhost:3000) in your browser to see the running application.