# Blog Website

A modern, responsive blog platform built with Next.js, Tailwind CSS, and shadcn/ui components. Perfect for sharing programming tutorials, technology comparisons, and technical content with your audience.

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works seamlessly on desktop, tablet, and mobile devices
- **Markdown Support**: Write blog posts in Markdown with syntax highlighting
- **Modern UI Components**: Leverages shadcn/ui components for a polished interface
- **Smooth Navigation**: Top loading bar indicator for better UX during page transitions
- **Mobile-Friendly Navigation**: Hamburger menu for mobile users with sheet navigation
- **Table of Contents**: Automatic "On This Page" navigation for blog posts
- **Fast Performance**: Optimized with Next.js and Tailwind CSS for blazing-fast load times
- **SEO Ready**: Proper metadata configuration for search engine optimization
- **Customizable Theme**: Easy-to-customize color scheme and design tokens

## 🛠️ Tech Stack

- **Framework**: [Next.js 13+](https://nextjs.org/) - React framework with App Router
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/) - High-quality React components
- **Theme Management**: [next-themes](https://github.com/pacocoursey/next-themes) - Theme switching library
- **Animation**: [react-top-loading-bar](https://www.npmjs.com/package/react-top-loading-bar) - Page loading indicator
- **Type Hints**: [clsx](https://www.npmjs.com/package/clsx) & [tailwind-merge](https://www.npmjs.com/package/tailwind-merge) - Utility helpers
- **Font**: [Inter Font](https://fonts.google.com/specimen/Inter) from Google Fonts

## 📁 Project Structure

```
.
├── app/
│   ├── layout.js              # Root layout with theme provider and navbar
│   ├── page.js                # Home page with hero section and blog preview
│   └── globals.css            # Global styles and CSS variables
├── components/
│   ├── Navbar.js              # Navigation component with mobile menu
│   ├── theme-provider.js      # Theme provider wrapper
│   ├── theme-btn.js           # Theme toggle button
│   ├── onthispage.js          # Table of contents component
│   └── ui/                    # shadcn/ui components
├── lib/
│   └── utils.js               # Utility functions (cn helper)
├── public/                    # Static assets
├── content/
│   ├── c-programming-tutorial.md
│   ├── cpp-programming-tutorial.md
│   ├── css-tutorial.md
│   ├── chatgpt-vs-gemini.md
│   └── ...                    # Additional blog posts
├── tailwind.config.js         # Tailwind CSS configuration
├── jsconfig.json              # JavaScript path aliases
├── components.json            # shadcn/ui configuration
└── next.config.mjs            # Next.js configuration
```

## 🚀 Getting Started

### Prerequisites

- Node.js 16+ 
- npm or yarn package manager

### Installation

1. **Clone the repository** (or extract files if provided as archive)
```bash
git clone <repository-url>
cd blog-website
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Run the development server**
```bash
npm run dev
# or
yarn dev
```

4. **Open your browser**
Navigate to [http://localhost:3000](http://localhost:3000) to see your blog in action!

## 📝 Writing Blog Posts

Blog posts are written in Markdown format. Each post should include frontmatter with metadata:

```markdown
---

## Section Heading

More content...
```

**Supported Features:**
- Standard Markdown syntax
- Code blocks with syntax highlighting
- Line numbers with `showLineNumbers`
- Line highlighting
- Emphasis on specific text

### Code Block Example

````markdown
```javascript showLineNumbers {1-3} /console/
const greeting = "Hello, World!";
console.log(greeting);
```
````

## 🎨 Customization

### Colors & Theme

Edit the CSS variables in `app/globals.css` to customize your color scheme:

```css
:root {
  --background: 0 0% 100%;
  --foreground: 224 71.4% 4.1%;
  --primary: 220.9 39.3% 11%;
  /* ... more variables ... */
}
```

### Navigation Links

Update navigation links in `components/Navbar.js`:

```javascript
<Link href="/your-route">Your Page</Link>
```

### Tailwind Configuration

Modify `tailwind.config.js` to adjust border radius, spacing, and other design tokens.

## 🔧 Build & Deploy

### Build for Production

```bash
npm run build
npm start
```

### Deploy to Vercel

The easiest way to deploy is with [Vercel](https://vercel.com):

1. Push your code to GitHub/GitLab/Bitbucket
2. Import the project in Vercel
3. Deploy with one click!

```bash
# Or using Vercel CLI
npm install -g vercel
vercel
```

### Deploy to Other Platforms

- **Netlify**: Connect your GitHub repo and deploy
- **AWS Amplify**: Use AWS Amplify Console for deployment
- **Docker**: Create a Dockerfile for containerized deployment

## 📱 Features in Detail

### Loading Bar

A smooth loading bar appears at the top of the page during navigation, providing visual feedback to users.

### Mobile Navigation

On mobile devices, the navigation menu collapses into a hamburger icon with a sheet drawer menu.

### Responsive Blog Cards

Blog previews are displayed in a responsive grid that adapts to different screen sizes:
- 1 column on mobile
- 2 columns on tablets
- 3 columns on desktop

## 🔗 Navigation Structure

```
Home (/)
├── About (/about)
├── Blog (/blog)
└── Contact (/contact)
```

Update these routes in your `app/` directory as needed.

## 📚 Available Components

All shadcn/ui components are available for use:
- Button
- Sheet (Mobile navigation)
- Dropdown Menu
- And many more...

Import them from `@/components/ui/`.

## 🎯 Performance Tips

1. **Optimize Images**: Use WebP format and responsive images
2. **Lazy Load**: Use Next.js Image component for automatic optimization
3. **CSS**: Tailwind automatically purges unused CSS in production
4. **Code Splitting**: Next.js automatically code-splits by route

### Styles not applying?
- Rebuild Tailwind with `npm run build`
- Check that class names are spelled correctly
- Ensure Tailwind content paths include all files

### Build errors?
- Delete `.next` folder and `node_modules`
- Run `npm install` again
- Try `npm run build`

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
- [Radix UI](https://www.radix-ui.com/)

---
