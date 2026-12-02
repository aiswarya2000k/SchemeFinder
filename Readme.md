# 🌍 SchemeFinder – Local Language Government Scheme Finder

### Discover Government Schemes. Understand Benefits. Apply with Ease.

SchemeFinder is a web-based application designed to help citizens easily discover and understand government welfare schemes. It provides scheme information in multiple languages, making government services more accessible to people who may find English-based government portals difficult to understand.

The application integrates government scheme data through the **data.gov.in API** and provides language translation and voice-based features for a simple and user-friendly experience.

---

## ✨ Key Features

- 🌐 **Multilingual Support** – Switch between English, Tamil and Hindi.
- 🔍 **Smart Search** – Search government schemes using keywords.
- 🎤 **Voice Search** – Search schemes using speech recognition.
- 🔊 **Text-to-Speech** – Listen to scheme information.
- 📋 **Scheme Information** – View scheme descriptions, eligibility criteria and application procedures.
- 🔗 **Direct Application Links** – Access official scheme websites through Apply Now.
- 🔄 **Live API Integration** – Retrieve government scheme information using data.gov.in.
- 🛡️ **Fallback Support** – Displays fallback scheme information when the API is unavailable.
- 📱 **Responsive Layout** – Flexible card-based interface for different screen sizes.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Application functionality |
| data.gov.in API | Government scheme data |
| LibreTranslate API | Language translation |
| Web Speech API | Voice recognition |
| Speech Synthesis API | Text-to-speech |

---

## ⚙️ How It Works

1. The application requests government scheme data from the data.gov.in API.
2. Retrieved scheme information is displayed as individual cards.
3. Users can search for schemes using keywords.
4. Users can select English, Tamil or Hindi.
5. The translation service translates the scheme information into the selected language.
6. Voice search allows users to search using speech.
7. The Listen button reads scheme information aloud.
8. Apply Now directs users to the available scheme website.

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser.
- Internet connection.
- Code editor such as Visual Studio Code.

### Installation

**Step 1:** Clone the repository.

```bash
git clone https://github.com/aiswarya2000k/SchemeFinder.git
```

**Step 2:** Navigate to the project folder.

```bash
cd SchemeFinder
```

**Step 3:** Open the project in VS Code.

```bash
code .
```

**Step 4:** Configure the API credentials.

Open `gov.html` and update the following values with your data.gov.in API credentials:

```javascript
const API_KEY = "YOUR_API_KEY";
const RESOURCE_ID = "YOUR_RESOURCE_ID";
```

**Step 5:** Run the application.

Open `gov.html` in your browser or use the VS Code Live Server extension.

---

## 📁 Project Structure

```text
SchemeFinder/
│
├── gov.html
└── README.md
```

---

## 🎯 Project Objectives

- Make government welfare scheme information easier to access.
- Reduce language barriers in understanding government services.
- Help users discover scheme eligibility and application procedures.
- Improve accessibility through voice-based interaction.
- Simplify the process of finding relevant government schemes.

---

## 🔮 Future Enhancements

- Add more Indian regional languages.
- Introduce category-based scheme filtering.
- Add advanced search and recommendation features.
- Improve accessibility for visually impaired users.
- Add user authentication and personalized scheme recommendations.
- Integrate more verified government scheme databases.

---

## 👩‍💻 Developer

**K. Aiswarya**

Final-Year Computer Science and Engineering Student

Interested in Web Development and building technology solutions that solve real-world problems.

---

## 📜 License

This project is developed for educational and learning purposes.

---

### ⭐ If you find this project useful, consider giving this repository a star!
