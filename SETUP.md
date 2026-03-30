# Setup Instructions for Developers

## Prerequisites
- Ensure you have Node.js and npm installed on your machine.
- Install Firebase CLI globally:
  ```bash
  npm install -g firebase-tools
  ```

## Step 1: Clone the Repository
Clone the repository to your local machine:
```bash
git clone https://github.com/rajaalemi8-png/fridgemind.git
cd fridgemind
```

## Step 2: Install Dependencies
Navigate to the project directory and install the required npm packages:
```bash
npm install
```

## Step 3: Firebase Configuration
1. Go to the Firebase Console: [Firebase Console](https://console.firebase.google.com/)
2. Create a new project or select an existing one.
3. In your project settings, under "General," add your app and follow the instructions to register it.
4. Download the Google services file if applicable (for Android) or configure the web app as necessary.
5. Copy the firebase configuration object and save it in a `.env` file in the root of your project like this:
   ```dotenv
   API_KEY=your_api_key
   AUTH_DOMAIN=your_auth_domain
   DATABASE_URL=your_database_url
   PROJECT_ID=your_project_id
   STORAGE_BUCKET=your_storage_bucket
   MESSAGING_SENDER_ID=your_messaging_sender_id
   APP_ID=your_app_id
   ```

## Step 4: Environment Configuration
Ensure that your environment variables are set up properly. You can use a `.env` file for local development.

## Step 5: Starting the Development Server
Finally, start the development server:
```bash
npm start
```

## Additional Notes
- Make sure to keep your Firebase credentials safe and do not share them publicly.
- For more information, refer to the Firebase documentation: [Firebase Documentation](https://firebase.google.com/docs)