# GestureHeal AI

GestureHeal AI is an AI-powered emergency healthcare communication platform that helps patients send emergency alerts using hand gestures. It is designed for situations where a patient may not be able to speak, type, or call for help. By using real-time gesture recognition, the application allows patients to communicate urgent medical needs quickly and helps doctors respond faster.

## Live Demo

Live Website: https://gesture-heal.vercel.app/

GitHub Repository: https://github.com/Rohithsaravanan26/GestureHeal-AI

## About the Project

In emergency healthcare situations, communication speed is very important. Some patients may be unable to speak because of pain, disability, panic, injury, or medical conditions. GestureHeal AI helps solve this problem by allowing patients to use simple hand gestures to trigger emergency alerts.

The application uses camera-based hand tracking and AI gesture recognition to identify patient gestures. Once a gesture is detected, the emergency information is displayed on the doctor dashboard so medical staff can understand the patient’s condition and respond quickly.

GestureHeal AI combines artificial intelligence, healthcare technology, real-time web communication, and assistive accessibility features into one platform.

## Key Features

- Real-time hand gesture recognition
- AI-powered emergency alert detection
- Patient dashboard
- Doctor dashboard
- Role-based user flow
- Emergency status tracking
- Gesture confidence display
- Patient emergency type detection
- Doctor response handling
- Chat history support
- Camera-based gesture input
- Supabase integration
- TensorFlow.js model support
- MediaPipe Hands integration
- Local sync server support
- Vercel deployment-ready structure
- Responsive web interface

## Tech Stack

### Frontend

- React
- Vite
- JavaScript
- CSS

### AI and Machine Learning

- TensorFlow.js
- MediaPipe Hands
- Custom gesture recognition model

### Backend and Database

- Supabase
- Node.js
- Local HTTP sync server

### Communication

- Daily.co JavaScript SDK

### Deployment

- Vercel

## Project Workflow

1. The patient opens the web application.
2. The patient logs in or accesses the patient interface.
3. The camera detects the patient’s hand movement.
4. MediaPipe Hands identifies hand landmarks.
5. TensorFlow.js processes the gesture model.
6. The system predicts the emergency gesture.
7. The emergency status is updated.
8. The doctor dashboard receives the emergency information.
9. The doctor can view the patient status and respond.

## Folder Structure

```text
GestureHeal-AI/
│
├── docs/
│   └── Project documentation and screenshots
│
├── public/
│   └── Static public assets
│
├── src/
│   ├── components/
│   │   └── Reusable UI components
│   │
│   ├── contexts/
│   │   └── Global state and authentication context
│   │
│   ├── pages/
│   │   └── Application pages
│   │
│   └── App.jsx
│       └── Main application component
│
├── supabase/
│   └── migrations/
│       └── Database migration files
│
├── group1-shard1of1.bin
│   └── TensorFlow model weight file
│
├── model.json
│   └── TensorFlow model configuration
│
├── index.html
├── package.json
├── server.js
├── vite.config.js
├── vercel.json
└── README.md
```

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Rohithsaravanan26/GestureHeal-AI.git
```

### 2. Navigate to the Project Folder

```bash
cd GestureHeal-AI
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

The project will run locally using Vite.

Default local URL:

```text
http://localhost:5173
```

## Running the Local Sync Server

The project includes a simple Node.js sync server for storing and sharing emergency state between devices during local testing.

To start the server:

```bash
node server.js
```

Default server URL:

```text
http://localhost:3000
```

The sync server supports the following endpoints:

```text
GET /state
POST /state
```

The server can store and update:

- Emergency active status
- Patient location
- Detected gesture
- Gesture confidence
- Emergency type
- Doctor response
- Chat history

## Available Scripts

### Start Development Server

```bash
npm run dev
```

Runs the app in development mode.

### Build for Production

```bash
npm run build
```

Creates an optimized production build.

### Preview Production Build

```bash
npm run preview
```

Previews the production build locally.

### Run Lint Check

```bash
npm run lint
```

Runs ESLint to check code quality.

## Environment Variables

If Supabase or other API credentials are required, create a `.env` file in the root directory.

Example:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Do not upload your `.env` file to GitHub.

Add `.env` to `.gitignore` if it is not already included.

## Main Dependencies

```json
{
  "@daily-co/daily-js": "^0.87.0",
  "@mediapipe/camera_utils": "^0.3.1675466862",
  "@mediapipe/hands": "^0.4.1675469240",
  "@supabase/supabase-js": "^2.95.1",
  "@tensorflow/tfjs": "^4.22.0",
  "react": "^19.2.0",
  "react-dom": "^19.2.0"
}
```

## Use Cases

GestureHeal AI can be useful in:

- Emergency patient communication
- Non-verbal medical assistance
- Assistive healthcare technology
- Smart hospital systems
- Doctor-patient emergency monitoring
- AI-based accessibility solutions
- Patient distress signal detection
- Remote healthcare support

## Screenshots

Add your project screenshots inside the `docs` folder and update the image paths below.

```markdown
![Home Page](docs/home.png)
![Patient Dashboard](docs/patient-dashboard.png)
![Doctor Dashboard](docs/doctor-dashboard.png)
![Gesture Detection](docs/gesture-detection.png)
```

## Deployment

The project is deployed on Vercel.

Live website:

```text
https://gesture-heal.vercel.app/
```

To deploy your own version:

1. Push the project to GitHub.
2. Open Vercel.
3. Import the GitHub repository.
4. Add required environment variables.
5. Deploy the project.

## Future Improvements

- Add more emergency gesture classes
- Improve gesture detection accuracy
- Train the model with a larger dataset
- Add real-time database synchronization
- Add live video consultation
- Add ambulance alert integration
- Add SMS and email emergency notifications
- Add patient medical history
- Add doctor availability status
- Add multilingual voice alerts
- Add mobile app version
- Add admin dashboard
- Improve accessibility features
- Add hospital management integration
- Add emergency priority classification

## Project Status

GestureHeal AI is currently under development. The core application structure, gesture model files, patient flow, doctor flow, emergency sync logic, and deployment configuration are included.

## Author

Rohith Saravanan

GitHub: https://github.com/Rohithsaravanan26

## Acknowledgement

This project was created to explore how artificial intelligence, gesture recognition, and web technologies can be used to improve emergency healthcare communication. GestureHeal AI aims to make emergency interaction faster, simpler, and more accessible for patients who may not be able to communicate through normal methods.

## License

This project can be released under the MIT License.

You can add a `LICENSE` file to the repository if you want others to use, modify, and contribute to the project.

Recommended license:

```text
MIT License
```
