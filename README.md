<h1 align="center">💬 Text Time Machine</h1>

<h3 align="center">WhatsApp Chat Parser & Conversation Viewer</h3>

<p align="center">
  Transform exported WhatsApp chat logs into structured, readable and interactive conversations.
</p>

<p align="center">
  <a href="https://marellasiva.netlify.app/">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_Website-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" alt="Live Demo"/>
  </a>
  <a href="https://github.com/marellasiva/WhatsApp-Chat-Parser">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"/>
  </a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,typescript,javascript,vite,html,css,git,github,netlify" alt="Technology Stack"/>
</p>

---

## 📌 Project Overview

**Text Time Machine** is a web-based application designed to convert exported WhatsApp chat files into a structured and readable conversation format.

The application provides a simple interface for importing chat exports, processing message information and exploring conversations through a visually organized interface.

This project focuses on frontend development, file handling, text processing, data organization and user experience.

### 🌐 Live Demo

**[Click here to explore the application](https://marellasiva.netlify.app/)**

---

## 📸 Application Preview

<p align="center">
  <img src="homepage.webp.png" alt="Text Time Machine WhatsApp Chat Parser Homepage" width="100%"/>
</p>

<p align="center">
  <i>Application homepage featuring drag-and-drop file upload and chat export instructions.</i>
</p>

---

## ✨ Key Features

### 📂 File Management

- TXT and ZIP file upload options
- Drag-and-drop file selection
- Browser-based file selection
- Downloadable example chat
- Built-in chat export instructions

### 💬 Chat Processing

The application is designed to support:

- WhatsApp chat export parsing
- Message extraction
- Sender identification
- Date and timestamp recognition
- Chronological message organization
- Structured conversation presentation

### 🎨 User Interface

- Modern neumorphic design
- Soft shadows and rounded components
- Consistent colour palette
- Simple navigation
- Clear typography
- User-friendly upload interface

### 👨‍💻 User Experience

- Straightforward file upload workflow
- Sample chat for demonstrations
- Browser-based interaction
- Instructions for first-time users

---

## 🛠️ Technology Stack

The project configuration includes the following technologies.

| Category | Technologies |
|---|---|
| Frontend Framework | React 18 |
| Programming Languages | TypeScript, JavaScript |
| Web Technologies | HTML5, CSS3 |
| Styling | Styled Components |
| State Management | Jotai |
| Chat Processing | WhatsApp Chat Parser |
| ZIP File Processing | JSZip |
| Link Detection | React Linkify |
| Build Tool | Vite |
| Package Manager | npm |
| Code Quality | ESLint, Prettier |
| Version Control | Git, GitHub |
| Deployment | Netlify |

---

## ⚙️ Application Workflow

The intended application workflow is illustrated below.

```mermaid
flowchart TD
    A[Export WhatsApp Chat] --> B[Upload Chat File]
    B --> C{File Format}
    C -->|TXT| D[Read Text File]
    C -->|ZIP| E[Extract Chat File]
    E --> D
    D --> F[Parse Chat Messages]
    F --> G[Extract Sender and Timestamp]
    G --> H[Organize Messages]
    H --> I[Display Conversation]
```

---

## 📖 How to Use

### Step 1 — Export WhatsApp Chat

1. Open WhatsApp.
2. Select an individual or group conversation.
3. Open the chat menu or contact information.
4. Select **Export Chat**.
5. Choose **Without Media** for a smaller file.
6. Save the exported chat file.

### Step 2 — Open the Application

Visit the live website.

**[Open Text Time Machine](https://marellasiva.netlify.app/)**

### Step 3 — Upload a Chat File

- Click the **Choose File** button.
- Select a supported TXT or ZIP file.
- Alternatively, drag and drop the file into the upload area.

### Step 4 — Explore Conversations

Use the conversation viewer to explore the processed messages.

For demonstrations, use the **Download example chat** option available on the homepage.

---

## 📄 Supported File Formats

| File Extension | Description |
|---|---|
| `.txt` | Plain-text WhatsApp chat export |
| `.zip` | Compressed WhatsApp chat export |

---

## 📝 Sample Input

The following example demonstrates a typical WhatsApp chat export format.

```text
24/12/2026, 10:00 am - Alex: Good morning!
24/12/2026, 10:01 am - Sam: Good morning! How are you?
24/12/2026, 10:02 am - Alex: I'm doing well.
24/12/2026, 10:03 am - Sam: Is the project completed?
24/12/2026, 10:04 am - Alex: Yes, the demo is ready.
24/12/2026, 10:05 am - Sam: Great work!
```

All messages in this example are fictional and intended for demonstration purposes.

---

## 📂 Project Structure

```text
WhatsApp-Chat-Parser/
│
├── whatsapp-chat-parser-main/
│   ├── .eslintrc
│   ├── .gitignore
│   ├── .prettierignore
│   ├── .prettierrc
│   ├── dockerfile
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── homepage.webp.png
├── package-lock.json
└── README.md
```

---

## 🚀 Development Setup

### Prerequisites

- Node.js
- npm
- Git
- Modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/marellasiva/WhatsApp-Chat-Parser.git
```

### 2. Navigate to the Project Directory

```bash
cd WhatsApp-Chat-Parser/whatsapp-chat-parser-main
```

### 3. Install Dependencies

```bash
npm ci
```

### Available Development Commands

| Command | Description |
|---|---|
| `npm start` | Start the Vite development server |
| `npm run build` | Compile TypeScript and generate a production build |
| `npm run lint` | Check source code quality |
| `npm run format` | Format project files using Prettier |

> **Development Status:** The current repository contains project configuration, documentation and application previews. The React source directory must be restored before the application can be built locally. The deployed application is available through the live demo.

---

## 🧪 Testing Scenarios

The following scenarios describe the expected application behaviour.

| Test Scenario | Expected Result |
|---|---|
| Upload a valid TXT file | Display parsed messages |
| Upload a valid ZIP file | Extract and process chat data |
| Upload an empty file | Display a validation message |
| Upload an unsupported file | Display an appropriate error |
| Process multiple participants | Distinguish message senders |
| Process emoji messages | Preserve emoji characters |
| Process multiline messages | Maintain message formatting |
| Download example chat | Provide a demonstration file |
| Open on a mobile device | Display a usable mobile layout |

---

## 💡 Technical Concepts

- Component-based development
- TypeScript programming
- File handling
- Text parsing
- String manipulation
- Data extraction
- ZIP file processing
- State management
- Event handling
- User interface design
- Data organization
- Browser-based applications
- Git version control
- Cloud deployment

---

## 🔐 Privacy Considerations

WhatsApp chat exports may contain private and sensitive information.

- Use fictional or anonymized conversations for demonstrations.
- Avoid uploading confidential chat histories.
- Remove phone numbers and personal information from sample data.
- Keep personal chat exports outside public repositories.
- Verify application data handling before processing sensitive files.

---

## ☁️ Deployment

The application is deployed using Netlify.

| Configuration | Details |
|---|---|
| Hosting Platform | Netlify |
| Application Name | Text Time Machine |
| Application Type | Frontend Web Application |
| Build Tool | Vite |
| Live Website | [Visit Application](https://marellasiva.netlify.app/) |

---

## 🔮 Future Enhancements

- [ ] Restore the complete React source directory
- [ ] Advanced message search
- [ ] Date-based conversation filtering
- [ ] Participant-based filtering
- [ ] Message activity analytics
- [ ] Emoji usage analysis
- [ ] Frequently used word analysis
- [ ] Interactive statistical charts
- [ ] Dark and light mode
- [ ] PDF conversation export
- [ ] Multilingual chat support
- [ ] Automated unit testing
- [ ] Accessibility improvements

---

## 🤝 Contributing

Suggestions and improvements are welcome.

Contributions can include:

- Reporting bugs
- Improving documentation
- Suggesting new features
- Enhancing accessibility
- Improving application performance

Please use fictional conversations when submitting examples or reporting issues.

---

## 👨‍💻 Maintainer

### Marella Siva

**MCA | Java Full Stack Developer | Aspiring Software Engineer**

Interested in Java development, backend engineering, full-stack applications, problem-solving and cloud technologies.

<p align="left">
  <a href="https://github.com/marellasiva">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/marellasiva/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://marellasiva.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-121011?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
  </a>
</p>

---

<p align="center">
  <b>Text Time Machine • WhatsApp Chat Parser</b>
</p>

<p align="center">
  <i>Making exported conversations easier to read and explore.</i>
</p>
