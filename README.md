# AI Chatbot Project

A multi-functional AI chatbot that provides conversations, motivational quotes, jokes, and Bhagavad Gita verses. The chatbot is modular, allowing for easy addition of new features and scripts.

---

## Table of Contents

- [Features](#features)  
- [Folder Structure](#folder-structure)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Contributing](#contributing)  
- [License](#license)  

---

## Features

- **AI Conversations:** Interactive AI chat through `ai-conversation.js`.  
- **Motivational Quotes:** Displays quotes from `quotes.txt` using `quotes-manager.js`.  
- **Jokes:** Provides random jokes through `joke-bot.js`.  
- **Wisdom Bot:** Offers insights and wisdom from `wisdom-bot.js`.  
- **Bhagavad Gita Verse Bot:** Fetches verses from `Bhagwad_Gita.txt`.  
- **Pop-up Notifications:** Display pop-ups via `popup.js`.  
- **Summarized Conversations:** Stores summarized interactions in `summarized_conversations` folder.  

---

## popup/
│
├─ outputs/ # AI output storage
├─ summarized_conversations/ # Summarized chat logs
├─ ai-conversation.js # Core AI conversation logic
├─ joke-bot.js # Joke bot script
├─ popup.js # Pop-up notification script
├─ quotes.txt # Collection of quotes for motivational bot
├─ quotes-manager.js # Handles quote retrieval
├─ script.js # Main script integrating multiple bots
├─ wisdom-bot.js # Wisdom bot logic
├─ index.html # Main interface
├─ massive-motivationbot.html # Motivational bot interface
├─ wisdom-bot.html # Wisdom bot interface
├─ chat-interface.html # Chat interface
├─ Bhagwad_Gita.txt # Gita verses used by the verse bot
├─ README.md # Project documentation
└─ other auxiliary files...


---

## Installation

1. Clone this repository or download the ZIP file and extract it.  
2. Ensure you have a modern web browser (Chrome, Firefox, Edge) installed.  
3. No backend required; all scripts run in the browser.  

---

## Usage

1. Open `index.html` in your browser to start the main chatbot interface.  
2. Use `chat-interface.html` for a focused chat session.  
3. Access motivational or wisdom bots via `massive-motivationbot.html` and `wisdom-bot.html`.  
4. Ensure `quotes.txt` and `Bhagwad_Gita.txt` are present in the same folder for proper functionality.  
5. Pop-ups and alerts are handled by `popup.js`.  

---

## Contributing

1. Fork the repository.  
2. Make your changes or add new bots/scripts.  
3. Test thoroughly in the browser.  
4. Submit a pull request with clear description.  

---

## License

This project is open-source and free to use for personal and educational purposes.  

---

## Notes

- `test.txt` and `test_gen.txt` are sample test files for debugging and development.  
- All bots are modular and can be connected or extended via `script.js`.  
- `quotes-manager.js` allows dynamic addition of new quotes without modifying core code.  

