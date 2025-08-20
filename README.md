# AI Chatbot Interface

A modern, responsive AI chatbot interface that integrates with Google's Gemini API for intelligent conversations. This project features a sleek design with support for text messages, image uploads, and emoji reactions.

![AI Chatbot Interface](https://img.shields.io/badge/Version-1.0.0-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue)

## Features

- **Modern UI/UX**: Clean, gradient background with a floating chat button  
- **Responsive Design**: Works seamlessly on desktop and mobile devices  
- **Multi-modal Input**: Support for text messages and image attachments  
- **Real-time Previews**: Instant image preview before sending  
- **Emoji Picker**: Integrated emoji selection using Emoji Mart  
- **API Integration**: Connects with Google's Gemini AI for intelligent responses  
- **Visual Feedback**: Animated typing indicators and error handling  

## Technical Implementation

### Architecture
The project is built with a component-based architecture:
- **HTML**: Semantic structure with clear separation of header, body, and footer  
- **CSS**: Modern styling with CSS variables, flexbox, and smooth animations  
- **JavaScript**: ES6+ features with modular functionality for different components  

### Key Technical Challenges Solved

1. **Asynchronous API State Management**
   - Implemented robust error handling with try-catch blocks  
   - Maintained conversation history for context-aware responses  
   - Managed loading states with visual feedback  

2. **File Processing Pipeline**
   - Real-time image validation and preview generation  
   - Base64 encoding for API compatibility  
   - Memory-efficient file handling  

3. **Dynamic UI State Management**
   - Complex state transitions between chat modes  
   - CSS-driven animations and transitions  
   - Responsive behavior across device sizes  

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
```

2. Open the project directory:
```bash
cd ai-chatbot-interface
```

3. Open index.html in your browser or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server
```

## Configuration
To use the Gemini API, you need to add your API key:

1. Get an API key from Google AI Studio  
2. Replace the placeholder in script.js:

```javascript
const API_KEY = "your-api-key-here";
```

## Usage
- Click the chat button in the bottom-right corner to open the chat interface  
- Type your message in the input field  
- Optional: Attach an image using the paperclip icon  
- Optional: Add emojis using the smiley face icon  
- Press Enter or click the send button to submit your message  
- The chatbot will respond with AI-generated content  

## File Structure
```bash
ai-chatbot/
├── index.html          # Main HTML file
├── style.css           # All styling and responsive design
├── script.js           # Application logic and API integration
└── README.md           # Project documentation
```

## Browser Compatibility
This project works on all modern browsers including:
- Chrome (recommended)
- Firefox
- Safari
- Edge

## API Reference
This project uses the Google Gemini API for generating responses. The specific endpoint used is:

```bash
https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent
```

## Contributing
1. Fork the project  
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)  
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)  
4. Push to the branch (`git push origin feature/AmazingFeature`)  
5. Open a Pull Request  

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments
- Google Gemini API for AI capabilities  
- Emoji Mart for the emoji picker component  
- Google Fonts for the icon system  
