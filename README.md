# Nuxt 4 Demo App

A simple Nuxt 4 application demonstrating:
- Static SVG assets
- Data fetching from multiple open APIs
- Modern UI with TailwindCSS
- Multiple pages with routing
- Reusable Vue components

## Features

### Pages
- **Home** (`/`) - Landing page with navigation cards
- **Users** (`/users`) - Fetches and displays random user profiles from [RandomUser.me API](https://randomuser.me/)
- **Posts** (`/posts`) - Shows blog posts from [JSONPlaceholder API](https://jsonplaceholder.typicode.com/)
- **Photos** (`/photos`) - Photo gallery using [Picsum Photos API](https://picsum.photos/)

### Static Assets
- Custom SVG logo in `/public/logo.svg`
- Icon set in `/public/icons/` (star, users, activity)

### Components
- `LoadingSpinner.vue` - Reusable loading indicator with color variants
- `ErrorMessage.vue` - Error display component

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:3000`

### Build for Production

```bash
# Build the application
npm run build

# Preview production build
npm run preview

# Generate static site
npm run generate
```

## Tech Stack

- **Nuxt 4** - Vue.js framework
- **Vue 3** - Progressive JavaScript framework
- **TailwindCSS** - Utility-first CSS framework
- **TypeScript** - Type safety

## Project Structure

```
frontend/
├── app.vue                 # Root component
├── nuxt.config.ts         # Nuxt configuration
├── tailwind.config.js     # TailwindCSS configuration
├── package.json           # Dependencies
├── components/            # Reusable Vue components
│   ├── LoadingSpinner.vue
│   └── ErrorMessage.vue
├── pages/                 # Application pages (auto-routed)
│   ├── index.vue
│   ├── users.vue
│   ├── posts.vue
│   └── photos.vue
└── public/                # Static assets
    ├── logo.svg
    └── icons/
        ├── star.svg
        ├── users.svg
        └── activity.svg
```

## APIs Used

1. **RandomUser.me** - Generates random user data
2. **JSONPlaceholder** - Fake REST API for testing
3. **Picsum Photos** - Lorem Ipsum for photos

## License

MIT
