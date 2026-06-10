NutriLens
Ever picked up a packet of chips and tried reading the ingredients? It's basically a chemistry exam. We built NutriLens so you don't have to decode it yourself — just take a photo of the label and let the app explain what's actually inside.

The idea
We noticed that most food safety apps either need a barcode (useless for local Indian brands) or just show nutrition numbers without explaining what the ingredients actually do to your body. NutriLens is different — it reads the full ingredients list from a photo, cross-checks it against a safety database, and gives you a plain summary in normal English.
No barcode. No manual typing. Just a photo.

What it does

Upload a photo of any food label
Tesseract OCR pulls out the text from the image
Ingredients get matched against our MongoDB database
Groq's Llama 3.1 writes a health summary you can actually understand
If you've set allergies during signup, you get a personalised warning


Tech stack
LayerTechnologyFrontendReact 19 + Vite + Tailwind CSSBackendNode.js + ExpressDatabaseMongoDB + MongooseOCRTesseract.jsAIGroq API (Llama 3.1)AuthJWT + Bcrypt + Google OAuthFile UploadMulter + CloudinaryState ManagementZustand

Running it locally
What you need

Node.js v18+
MongoDB running on your machine
A Groq API key — free at console.groq.com

Backend
bashcd backend
npm install
Make a .env file and fill these in:
PORT=8005
FRONTEND_URL=http://localhost:5173
JWT_KEY=your_jwt_secret
GROQ_API_KEY=your_groq_api_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret
bashnode index.js
Frontend
bashcd frontend
npm install
npm run dev

How a scan actually works
User uploads food label photo
        ↓
Axios sends image to POST /upload
        ↓
Multer saves it to the server
        ↓
Tesseract reads the text from the image
        ↓
output.js checks which ingredients are in our database
        ↓
Groq Llama 3.1 writes a health summary
        ↓
ScanResults.jsx shows it on screen

Folder structure
backend/
├── index.js              # Server starts here
├── connectDB.js          # MongoDB connection
├── routes/
│   └── user.js           # All API endpoints
├── controllers/
│   ├── output.js         # Ingredient matching
│   └── GenAI.js          # Groq AI call
├── middleware/
│   ├── ocr.js            # Tesseract OCR
│   └── auth.js           # JWT verification
└── models/
    ├── user.js           # User schema
    └── ingredient.js     # Ingredient schema

frontend/
├── src/
│   ├── pages/
│   │   ├── Register.jsx      # Signup + allergy selection
│   │   ├── Login.jsx         # Login + Google OAuth
│   │   └── ScanResults.jsx   # Shows the AI analysis
│   ├── store/                # Zustand global state
│   └── main.jsx              # React entry point
└── index.html

Why we made certain choices
Tesseract instead of a cloud OCR service
We wanted the whole pipeline to run on our server. No external OCR API means no per-request cost and no food data being sent to third parties.
Groq instead of OpenAI
Groq runs Llama 3.1 on custom LPU hardware, so responses come back faster. The free tier was enough for building and testing the whole thing.
MongoDB instead of SQL
Ingredient documents don't all have the same fields. MongoDB's flexible schema meant we could just add new fields as needed without writing migration scripts every time.
Photos instead of barcodes
Barcode databases like Open Food Facts mostly cover international products. A lot of Indian brands — especially regional ones — aren't listed. Any label with readable text works with our approach.

