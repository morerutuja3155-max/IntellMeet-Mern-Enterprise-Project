IntellMeet — AI-Powered Enterprise Meeting & Collaboration Platform
A full-stack meeting and collaboration application using React/Vite, Node.js/Express, MongoDB, Socket.IO, WebRTC and an AI-assisted meeting-notes workflow.
Features
User registration and login
Meeting create/join workflow
Real-time room events and chat using Socket.IO
Browser audio/video using WebRTC
Screen sharing where browser and network permissions allow
AI summary and action items from supplied transcript text
Note: Automatic live speech transcription requires a speech-to-text integration. Confirm this against the actual source code before claiming it is implemented.
Requirements
Node.js and npm
MongoDB local service or MongoDB Atlas
Firefox or Chrome
OpenAI API key for AI notes
Backend setup
cd server
Copy server/.env.example to server/.env, then configure:
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
OPENAI_API_KEY=your_openai_api_key
CLIENT_URL=http://localhost:5173
Install and run:
npm install
npm run dev
Frontend setup
Open a second terminal:
cd client
If client/.env.example exists, copy it to client/.env. Set the API URL using the variable name expected by the client, for example:
VITE_API_URL=http://localhost:5000/api
Then run:
npm install
npm run dev
Open the local Vite URL, commonly http://localhost:5173.
Security
Never commit .env files, API keys, database credentials or JWT secrets. Keep private credentials in the backend environment only. Configure production CORS and HTTPS before public deployment.
Demo checklist
Open the app in two separate browser profiles/devices.
Register/login as two different users.
Have one user create a meeting and the other join.
Show both participants, camera/microphone controls and chat.
Demonstrate screen sharing if working.
Submit transcript text to AI notes and show the generated summary/action items.
Submission links
Live demo: ADD_VERIFIED_DEPLOYMENT_URL
GitHub repository: ADD_REPOSITORY_URL
Demo video: ADD_VIDEO_URL
Document actual test results and do not claim a feature passed unless it has been tested.# IntellMeet Mern Enterprise Project

