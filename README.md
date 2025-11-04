🧠 Feature Flags Management System

A modern and scalable Feature Flag Management System built with Node.js, Express, MongoDB, Redis, and React.
It allows developers to enable or disable features dynamically without redeploying code — perfect for A/B testing, progressive rollouts, and user-specific experiments.

🚀 Key Features

✅ Create, edit, and delete feature flags
✅ Enable/disable flags instantly (real-time control)
✅ Manage flags by project or environment
✅ Redis caching for lightning-fast flag retrieval
✅ RESTful API for integration with any app
✅ Beautiful modern UI built with React & Tailwind CSS
✅ Dockerized setup for easy deployment

🛠️ Tech Stack

Frontend: React.js, Tailwind CSS
Backend: Node.js, Express.js
Database: MongoDB
Cache Layer: Redis
Containerization: Docker & Docker Compose

🧩 Real-Life Use Cases
Scenario	How Feature Flags Help
🎯 A/B Testing	Test new UI with 10% of users before a global launch
🚀 Gradual Rollout	Slowly enable new backend features for stability
🧪 Beta Features	Allow specific users to try experimental tools
🔒 Emergency Toggle	Disable a buggy feature instantly without redeploy
🧍‍♂️ User Segmentation	Different experiences for free vs premium users
⚙️ Project Structure
feature-flags/
│
├── backend/
│   ├── server.js
│   ├── models/
│   │   └── FeatureFlag.js
│   ├── routes/
│   │   └── featureFlags.js
│   ├── config/
│   │   └── db.js
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── FeatureFlagList.js
│   │   │   ├── FeatureFlagForm.js
│   │   │   └── Navbar.js
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   └── package.json
│
├── docker-compose.yml
└── README.md

⚡ Setup Instructions
1️⃣ Clone the repository
git clone https://github.com/yourusername/feature-flags.git
cd feature-flags

2️⃣ Setup backend
cd backend
npm install

3️⃣ Create .env file
MONGO_URI=mongodb://localhost:27017/featureflags
REDIS_URL=redis://localhost:6379
PORT=5000

4️⃣ Run Redis (using Docker)
docker run -d --name featureflags-redis -p 6379:6379 redis

5️⃣ Start backend server
npm run dev


Server will start on http://localhost:5000

6️⃣ Setup frontend
cd ../frontend
npm install
npm start


React app will start on http://localhost:3000

🐳 Run Entire Project with Docker Compose
docker-compose up --build


This will automatically start:

Backend (Node.js)

Frontend (React)

MongoDB

Redis

Access:

Frontend: http://localhost:3000

Backend API: http://localhost:5000

🧠 API Endpoints
Method	Endpoint	Description
GET	/api/flags	Get all feature flags
POST	/api/flags	Create a new feature flag
PUT	/api/flags/:id	Update a feature flag
DELETE	/api/flags/:id	Delete a feature flag
💻 Frontend Features

✨ Clean, minimal design with Tailwind
🧭 Navbar for navigation
📝 Add/edit flags via form
📋 Display all flags with toggle buttons
⚡ Instant status update via API

🧰 Common Errors
❌ ECONNREFUSED 127.0.0.1:6379

Redis isn’t running. Fix:

docker ps  # check if redis is running
docker start featureflags-redis


If duplicate:

docker rm -f featureflags-redis
docker run -d --name featureflags-redis -p 6379:6379 redis

🧪 Example: How Companies Use It

Netflix uses feature flags to release new UI features region by region.

Facebook enables features for internal employees before public rollout.

RoadWare (Example) could test a new car accessory dashboard feature for 5% of users before full release.

🏁 Future Enhancements

✅ Role-based access (Admin/User)

✅ Rollout percentage control

✅ Integration SDKs (React, Android, iOS)

✅ Analytics dashboard

📸 Screenshots

(Add screenshots later when your frontend is finalized)

Dashboard view

Add flag modal

API test in Postman

👨‍💻 Author

Ayush Rana
🚗 Founder of RoadWare | 🧠 Developer | 💻 CSE Student at Chandigarh University

📫 Contact: LinkedIn
 | GitHub
