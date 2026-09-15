# 🍲 RasoiMitra - Smart Recipe Companion

A modern, interactive web application for discovering recipes with detailed nutritional information, step-by-step cooking instructions, and video tutorials.

RasoiMitra helps users explore recipes, understand nutritional information, watch cooking tutorials, and save their favorite dishes in one place.

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://rasoi-mitra-web-app.vercel.app)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)](https://github.com/manohar-mayank/RasoiMitra-Web-App)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

## 🌐 Live Demo

Explore the deployed application:

👉 [Visit RasoiMitra](https://rasoi-mitra-web-app.vercel.app)

## ✨ Features

### 🎨 User Interface

- Interactive landing page with animated floating food emojis
- Responsive design for desktop, tablet, and mobile devices
- Clean and modern recipe-focused interface
- Smooth transitions and hover animations
- Sticky navigation and accessible back navigation
- Separate pages for browsing, searching, viewing details, and managing liked recipes

### 🔍 Recipe Discovery

- Browse popular recipes
- Search recipes by name, ingredients, or cuisine
- Display recipes through interactive recipe cards
- View complete recipe details
- Explore ingredients and step-by-step cooking instructions

### 📊 Nutritional Information

The application provides nutritional information such as:

- Calories
- Protein
- Carbohydrates
- Fat
- Fiber
- Sugar
- Sodium
- Cholesterol
- Saturated Fat
- Potassium
- Vitamins and minerals

### 🎥 Video Tutorials

- Embedded YouTube cooking tutorials
- Smart video selection based on the recipe
- Responsive video player
- Watch cooking instructions directly from the recipe details page

### ❤️ Personalization

- Like and unlike recipes
- Save favorite recipes
- View all liked recipes on a separate page
- Store liked recipe preferences through the backend during the session

## 🛠️ Technology Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript
- Responsive Design
- CSS Animations and Transitions
- Google Fonts

### Backend

- Node.js
- Express.js
- REST APIs
- CORS
- dotenv

### External APIs

- [Spoonacular API](https://spoonacular.com/food-api) — Recipe data and nutritional information
- [YouTube Data API v3](https://developers.google.com/youtube/v3) — Cooking video tutorials
- [API Ninjas](https://api-ninjas.com/) — Additional nutritional data

## 📁 Project Structure

```text
RasoiMitra-Web-App/
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── .env
│   └── .gitignore
│
├── frontend/
│   ├── index.html
│   ├── home.html
│   ├── search-results.html
│   ├── recipe-details.html
│   ├── liked-recipes.html
│   │
│   ├── css/
│   │   ├── index.css
│   │   ├── common.css
│   │   ├── home.css
│   │   ├── search-results.css
│   │   ├── recipe-details.css
│   │   └── liked-recipes.css
│   │
│   ├── js/
│   │   ├── index.js
│   │   ├── home.js
│   │   ├── search-results.js
│   │   ├── recipe-details.js
│   │   └── liked-recipes.js
│   │
│   └── images/
│       └── rasoimitra-logo.png
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure the following are installed:

- Node.js version 14 or higher
- npm
- Spoonacular API key
- YouTube Data API key
- API Ninjas API key, if required by the backend

### Installation

#### 1. Clone the repository

```bash
git clone https://github.com/manohar-mayank/RasoiMitra-Web-App.git
cd RasoiMitra-Web-App
```

#### 2. Install backend dependencies

```bash
cd backend
npm install
```

#### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=3000
SPOONACULAR_API_KEY=your_spoonacular_api_key
NINJA_API_KEY=your_api_ninjas_key
YOUTUBE_API_KEY=your_youtube_api_key
```

> Never upload your `.env` file or API keys to GitHub.

#### 4. Start the backend server

```bash
npm start
```

The backend should start on:

```text
http://localhost:3000
```

#### 5. Open the application

Open the application in your browser:

```text
http://localhost:3000
```

## 🔑 Getting API Keys

### Spoonacular API

1. Visit the [Spoonacular API](https://spoonacular.com/food-api).
2. Create an account.
3. Generate an API key.
4. Add the key to your `.env` file.

### YouTube Data API v3

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a project.
3. Enable **YouTube Data API v3**.
4. Create an API key.
5. Add the key to your `.env` file.

### API Ninjas

1. Visit [API Ninjas](https://api-ninjas.com/).
2. Create an account.
3. Generate an API key.
4. Add it to your `.env` file.

## 📖 Usage Guide

### Browsing Recipes

1. Open the landing page.
2. Click **Start Cooking**.
3. Browse popular recipes.
4. Select a recipe card to view its details.

### Searching Recipes

1. Use the search bar.
2. Enter a recipe name, ingredient, or cuisine.
3. Press Enter or click the search button.
4. Explore the displayed search results.

### Viewing Recipe Details

1. Select any recipe.
2. View ingredients and cooking instructions.
3. Check nutritional information.
4. Watch the embedded cooking tutorial.
5. Click the heart icon to save the recipe.

### Managing Liked Recipes

1. Click the heart icon on a recipe.
2. Open the **Liked Recipes** page.
3. View your saved recipes.
4. Click the heart icon again to remove a recipe.

## 🔒 Security and Best Practices

- API keys are stored in environment variables.
- The `.env` file is excluded through `.gitignore`.
- API requests are handled through the backend.
- Sensitive credentials are not exposed in frontend code.
- Environment variables should be configured separately during deployment.

Before pushing code to GitHub, verify that the `.env` file is not being tracked:

```bash
git status
```

## 📡 API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/popular-recipes` | GET | Fetch popular recipes |
| `/api/search?query=paneer` | GET | Search recipes by query |
| `/api/recipe/:id` | GET | Fetch detailed recipe information |
| `/api/liked` | GET | Fetch liked recipes |
| `/api/liked/:id` | POST | Add a recipe to the liked list |
| `/api/liked/:id` | DELETE | Remove a recipe from the liked list |

## 🎨 Design Highlights

- Warm food-inspired color palette
- Responsive recipe cards
- Animated landing page
- Floating food emoji effects
- Smooth page transitions
- Interactive buttons and heart animations
- Separate CSS files for better maintainability
- Mobile-friendly layout

## 🐛 Troubleshooting

### Recipes are not loading

- Make sure the backend server is running.
- Check the API keys in the `.env` file.
- Check the browser console for errors.
- Verify that the API request limits have not been exceeded.

### API quota exceeded

- Wait until the API quota resets.
- Check the API provider’s usage dashboard.
- Use another valid API key if available.

### Videos are not playing

- Verify the YouTube API key.
- Make sure YouTube Data API v3 is enabled.
- Some videos may have embedding restrictions.

### Module not found

Run:

```bash
cd backend
npm install
```

### PowerShell execution error

If PowerShell blocks npm scripts, run:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 🚀 Deployment

The frontend is deployed using Vercel.

### Frontend Deployment

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Set the Root Directory to:

```text
frontend
```

4. Select **Other** as the framework preset.
5. Leave the build command empty.
6. Deploy the project.

### Important Deployment Notes

- Use lowercase folder names such as `css`, `images`, and `js`.
- Make sure file paths match the exact filename and capitalization.
- Do not expose API keys in frontend files.
- Configure backend environment variables separately on the backend hosting platform.

## 🎯 Future Enhancements

- [ ] User authentication
- [ ] Database integration for persistent user preferences
- [ ] Recipe ratings and reviews
- [ ] Shopping list generation
- [ ] Meal planning
- [ ] Recipe categories and advanced filters
- [ ] Print recipe functionality
- [ ] Social sharing
- [ ] Dark mode
- [ ] User recipe uploads

## 📝 Development Practices

- ES6+ JavaScript
- Async/await for API requests
- Arrow functions
- Template literals
- Modular CSS structure
- Separate JavaScript files for each page
- Shared styles through `common.css`
- Backend-based API integration
- Environment-based configuration

## 🤝 Contributing

Contributions are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch:

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Commit your changes:

```bash
git commit -m "Add your feature"
```

5. Push the branch:

```bash
git push origin feature/your-feature
```

6. Open a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👏 Acknowledgments

- Spoonacular API for recipe and nutritional data
- YouTube Data API for cooking tutorials
- API Ninjas for additional nutritional information
- Google Fonts for typography resources

## 📧 Contact

For questions, suggestions, or issues, please open an issue in the repository:

[Create an Issue](https://github.com/manohar-mayank/RasoiMitra-Web-App/issues)

## 🌟 Show Your Support

If you find this project useful, consider giving it a ⭐ on GitHub.

<div align="center">

Made with ❤️ for food lovers.

**Happy Cooking! 🍳**

</div>
