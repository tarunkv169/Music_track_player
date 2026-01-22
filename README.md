📂 Project Structure
Code
├── android/          # Native Android code
├── ios/              # Native iOS code
├── src/              # React Native source files
│   ├── components/   # UI components
│   ├── services/     # Audio playback services
│   └── SongPlayer.js # Core player logic
├── App.js            # Entry point
├── Service.js        # Background services
├── package.json      # Dependencies
└── README.md         # Project documentation
⚙️ Installation & Setup
Clone the repository:

bash
git clone https://github.com/tarunkv169/Music_track_player.git
cd Music_track_player
Install dependencies:

bash
npm install
Run on Android:

bash
npx react-native run-android
Run on iOS:

bash
npx react-native run-ios
🧪 Testing
This project uses Jest for unit testing.
Run tests with:

bash
npm test
