# Bitlinks - URL Shortener

A modern, privacy-focused URL shortener built with Next.js and MongoDB. No tracking, no login required, just simple and straightforward URL shortening.

## About

Bitlinks is the most straightforward URL shortener in the market. Unlike other services that track your behavior or require personal information, Bitlinks respects your privacy and lets you shorten URLs with zero friction.

**Key Features:**
- ✨ No registration or login required
- 🔒 Privacy-first approach - no tracking
- ⚡ Fast and lightweight
- 📱 Clean, intuitive UI
- 🎨 Built with modern web technologies

## Tech Stack

- **Frontend:** Next.js 15, React 19, Tailwind CSS
- **Backend:** Next.js API Routes
- **Database:** MongoDB with Mongoose
- **Styling:** Tailwind CSS v4
- **Build Tool:** Turbopack (for faster builds)

## Getting Started

### Prerequisites

- Node.js 18+ 
- MongoDB instance (local or cloud-based)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd bitlinks
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:

Create a `.env.local` file in the root directory and add:
```
MONGODB_URI=<your-mongodb-connection-string>
NEXT_PUBLIC_HOST=http://localhost:3000
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Usage

### Shortening a URL

1. Navigate to [http://localhost:3000/shorten](http://localhost:3000/shorten)
2. Enter your long URL
3. Enter your desired short URL
4. Click "Generate"
5. Copy and share your shortened URL

### Accessing Shortened URLs

Simply visit `http://localhost:3000/<shorturl>` and you'll be automatically redirected to the original URL.

## Project Structure

```
bitlinks/
├── app/
│   ├── api/
│   │   └── generate/
│   │       └── route.js          # API endpoint for URL generation
│   ├── [shorturl]/
│   │   └── page.js               # Dynamic route for redirects
│   ├── shorten/
│   │   └── page.js               # URL shortening interface
│   ├── layout.js                 # Main layout
│   ├── page.js                   # Home page
│   └── globals.css               # Global styles
├── components/
│   └── Navbar.js                 # Navigation component
├── lib/
│   └── mongodb.js                # MongoDB connection
├── public/                        # Static assets
└── package.json                  # Dependencies
```

## API Endpoints

### POST `/api/generate`

Generate a new short URL.

**Request Body:**
```json
{
  "url": "https://example.com/very/long/url",
  "shorturl": "myshort"
}
```

**Response:**
```json
{
  "success": true,
  "error": false,
  "message": "URL generated successfully"
}
```

**Error Response (if short URL already exists):**
```json
{
  "success": false,
  "error": true,
  "message": "URL already exist"
}
```

## Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm start` - Run production server
- `npm run lint` - Run ESLint

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or suggestions, please open an issue on the GitHub repository.
