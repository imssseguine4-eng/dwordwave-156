# MarketPulse Insight - Static Supermarket Offers Blog

This is a static, fully responsive, and SEO-optimized blog created using only HTML and CSS. It's designed for seamless deployment on free hosting platforms.

## Project Overview

*   **Blog Name:** MarketPulse Insight
*   **Language:** English (North America)
*   **Theme:** CleanSpace (Minimalist and clean)
*   **Font:** Inter (Sans-Serif)
*   **Tone of Voice:** Informative & Straightforward

The blog serves as a central hub for users to discover the latest supermarket offers and weekly specials from various retailers in South Africa, with a focus on directing traffic to `risij.co.za`.

## Features

*   **Purely Static:** Built with only HTML5 and CSS3. No JavaScript, frameworks, or build tools required.
*   **Fully Responsive:** Mobile-first design that adapts to all screen sizes, from mobile phones to desktops.
*   **SEO Optimized:** Clean, semantic HTML structure with unique meta tags (title, description, keywords) for each page to improve search engine visibility.
*   **Easy to Deploy:** Ready for deployment on any static hosting service like Netlify, Vercel, GitHub Pages, GitLab Pages, Surge.sh, or Cloudflare.
*   **Dynamic Content Structure:** Includes multiple article pages programmatically generated for different supermarket categories.

## File Structure

```
/
├── index.html            # Homepage
├── offers.html           # Main offers page
├── about.html            # About Us page
├── contact.html          # Contact page
├── styles.css            # Single stylesheet for all pages
├── README.md             # This file
|
└── articles/
    ├── checkers-article-1.html
    ├── checkers-article-2.html
    ├── ... (5 articles per supermarket)
    ├── shoprite-article-1.html
    ├── ... (and so on for all 9 supermarkets)
```

## How to Deploy

Deploying this site is simple since it's fully static.

**Using Drag-and-Drop (Netlify, Vercel):**

1.  Download all the files from this project into a single folder on your computer.
2.  Go to [Netlify](https://www.netlify.com/) or [Vercel](https://vercel.com/).
3.  Sign up for a free account.
4.  Drag the entire project folder and drop it into the deployment area on their dashboard.
5.  Your site will be live in a few seconds!

**Using Git (GitHub Pages):**

1.  Create a new repository on GitHub.
2.  Push all the project files to the new repository.
3.  In your repository's settings, go to the "Pages" section.
4.  Select the `main` (or `master`) branch as the source and `/ (root)` as the folder.
5.  Save the changes. Your site will be published at `https://<your-username>.github.io/<repository-name>/`.

## Customization

*   **Styling:** All styles are located in `styles.css`. You can modify colors, fonts, and layout by editing this file. CSS variables are used at the top of the file for easy theme changes.
*   **Content:** Edit the content directly within the `.html` files. The structure is semantic and easy to follow.
*   **Adding Articles:** To add a new article, create a new HTML file (e.g., `new-supermarket-article.html`), copy the structure from an existing article, and update the content. Remember to link to it from the homepage (`index.html`) or other relevant pages.
