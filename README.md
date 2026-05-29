# ST10468730_PROG6221_PART2
# 🔐 CyberAware Chatbot Application

## 📌 Overview

CyberAware is a chatbot application that can be developed using C# and the .NET (WPF) interface, based on cybersecurity awareness.
The app helps Internet users understand some of the subjects covered by online safety, including:

* Password security
* Phishing attacks
* Malware and viruses
* Privacy protection
* Safe WiFi usage

Features AI like interaction, speech synthesis, user authentication, memory storage and customizable UI themes.

---

## 🚀 Features

### 🔑 User Authentication System

* Calendar, Favicon support and View theme skin option
* Secure password validation:

  * Max 8 characters
  At least 1 Presentable upper case letter
  Required numbers of special characters: at least 1.Special characters 1 or more.
* Password hashing using:

  A modern and secure hashing.A modern and secure hashing (PBK2).
  Use legacy SHA-256 fallback (auto-migration).
All user data is now locally stored in JSON.All user data is now local and is stored in JSON format.

---

### 🤖 Chatbot Engine

* Keyword-based intelligent responses
* Topics supported:

  * Passwords
  * Phishing
  * Malware
  * Privacy
  * WiFi safety
* Randomized responses to avoid repetition
* Follow-up suggestion system
* Overall database check (Did the database request change?)

---

### 🧠 Memory System

Handles all conversations in full.
* Tracks:

  * User messages
  * Bot responses
  * Timestamps
* Features:

  Record conversation to file
  * Load previous sessions
  * Clear chat history
  A powerful search of memory.

---

### 🔊 Speech (Text-to-Speech)

* Built using `System.Speech`
* Features:

  * Enable/Disable speech
  * Voice selection (Male/Female)
  * Adjustable:

    * Volume
    * Speech rate
  * Voice preview functionality
* Speaks the chatbot responses to her/himself

---

### 🎨 UI & Themes

Multiple UI themes and customizable.Multiple UI themes and customizable.

* 🌌 Dark Neon (default)
* 🌇 Sunset
* 🌊 Ocean

Features:

* Gradient backgrounds
Collaborators can add custom Chat Bubbles, both for Users and Bot.
* Sidebar navigation
* Smooth UI transitions

---

### 💬 Chat Interface

Spectators can input and insert their own chat bubbles as well as those from the AI bot.
* Typing indicator simulation
* Auto-scroll functionality
Response splitting for easy reading.
* Timestamp tracking

---

### ⚙️ User Settings Panel

Available through User Info Window

Includes:

* View user profile:

  * Username
  * Creation date
  * Favourite topic
* Change theme
* Configure speech settings
Set a custom welcome message
* Export chat history
* Clear conversation history

---

### 📁 Data Storage

All data is locally stored in:

```
AppData/Roaming/CyberAware/
```

Files:

* `users.json` → user profiles
* `conversation.json` → chat memory

---

## 🏗️ Project Structure

```
CyberAware/
│
├── Models/
│   ├── ChatMessage.cs
│   ├── Sentiment.cs
│   ├── Theme.cs
│
├── Logic/
│   ├── UsersStore.cs
│   ├── MemoryStore.cs
│   ├── KeywordResponder.cs
│
├── Views/
│   ├── LoginWindow.xaml
│   ├── UserInfoWindow.xaml
│
├── MainWindow.xaml
├── App.xaml
├── .csproj
```

---

## 🧩 Key Components

### 🧾 ChatMessage Model

Represents each message of a chat:

* Message content
* Sender (User/Bot)
* Timestamp
* Bubble color and bubble angle

---

### 👤 UsersStore

Handles:

* User creation
* Login validation
* Password hashing & verification
* Data persistence

---

### 🧠 MemoryStore

Handles:

* Conversation tracking
* Save/load functionality
- Keyword search in history.

---

### 💡 KeywordResponder

* Returns user input that is appropriate based on the keywords
Randomly returns cyber security tips
* Prevents repeated responses

---

### 🎨 Theme System

Defines:

* Background gradients
* Chat bubble colors
* Accent colors
* Text styling

---

## ▶️ How to Run

### Requirements

* Visual Studio
* .NET 10.0 (Windows)
* WPF support enabled

### Steps

1. Open project in Visual Studio
2. Restore NuGet packages
3. Build solution
4. Run application

---

## 🧪 Usage Guide

### 🔐 Register

Determine the rules and parameters for defining a new profile using a valid password.

### 🔓 Login

Enter login details for accessing the Chatbot.

### 💬 Chat

* Ask questions like:

  * "What is phishing?"
  How to keep my password safe?

### ⚙️ Customize

* Change theme
* Enable speech
* Set favourite topic

---

## 📤 Export Feature

To export conversation history to:

```
Desktop/cyberaware_conversation.txt
```

---

## 🛡️ Security Features

* PBKDF2 password hashing
* Salted password storage
* Input validation
Exception handling (global + UI)

---

## ⚠️ Known Limitations

* Explain in plain English how it functions.* Describe using simple language how it works.
Only local storage storage, does not sync to cloud.
* Limited topic coverage

---

## 🔮 Future Improvements

* Processing large sets of open-ended responses (NLU/NLP).
* Cloud-based user accounts
* Mobile version
* Voice input (speech-to-text)
* Advanced analytics dashboard

---

## 👨‍💻 Author

CyberAware Project
The application has been developed in C#, WPF, and .NET

---

## 📜 License

The educational use of this project.
