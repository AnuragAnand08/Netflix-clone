# 🎬 Netflix Clone

A full-stack Netflix clone built with **React JS** and **Firebase**, replicating core features like user authentication, movie browsing, and a Netflix-style UI.

![Netflix Clone Banner]
<img width="945" height="533" alt="image" src="https://github.com/user-attachments/assets/5416ff94-01dc-4eda-a7cc-bd655a1df709" />

## ✨ Features

- 🔐 User authentication (Sign up / Login) with Firebase Auth
- 🎥 Browse movies and TV shows by category (Trending, Top Rated, etc.)
- 🖼️ Netflix-style responsive UI with hover previews
- 🎞️ Movie details fetched from TMDB API
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🔥 Real-time data with Firebase Firestore
<!-- Edit this list to match what your project actually does -->

## 🛠️ Tech Stack

- **Frontend:** React JS, React Router, CSS3 / Tailwind CSS
- **Backend & Auth:** Firebase (Authentication, Firestore, Hosting)
- **API:** TMDB (The Movie Database) API
- **Deployment:** Firebase Hosting / Vercel / Netlify

## 📸 Screenshots

| Login Page | Home Page | Movie Details |
|------------|-----------|----------------|
| <img width="953" height="826" alt="image" src="https://github.com/user-attachments/assets/6e862cbc-f963-4029-8fe1-1c728f5f5d55" />
 | <img width="1567" height="824" alt="image" src="https://github.com/user-attachments/assets/de9256c8-6f85-4182-b0a9-5f6617008d7a" />
 | <img width="1570" height="849" alt="image" src="https://github.com/user-attachments/assets/2e75d43e-e3d9-476d-83e4-2761b35983a5" />
 |

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/netflix-clone.git
   cd netflix-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Firebase**
   - Create a project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication and Firestore
   - Copy your Firebase config into a `.env` file:
     ```
     REACT_APP_FIREBASE_API_KEY=your_api_key
     REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
     REACT_APP_FIREBASE_PROJECT_ID=your_project_id
     REACT_APP_FIREBASE_STORAGE_BUCKET=your_storage_bucket
     REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
     REACT_APP_FIREBASE_APP_ID=your_app_id
     ```

4. **Add your TMDB API key** (if used)
   ```
   REACT_APP_TMDB_API_KEY=your_tmdb_key
   ```

5. **Run the app locally**
   ```bash
   npm start
   ```
   The app will run at `http://localhost:3000`

## 📁 Project Structure

```
netflix-clone/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── firebase/
│   ├── context/
│   └── App.js
├── .env
├── package.json
└── README.md
```
<!-- Update this to match your actual folder structure -->

## 🚀 Future Improvements

- Add payment/subscription simulation
- Watchlist / "My List" feature
- Improve search functionality
- Add video playback for trailers

## 📄 License

This project is for educational purposes only and is not affiliated with Netflix. All movie data is provided by TMDB.

## 👤 Author

**Anurag**
- GitHub: [@AnuragAnand08](https://github.com/yourusername)
- LinkedIn: [anuraganand08](https://linkedin.com/in/your-profile)
