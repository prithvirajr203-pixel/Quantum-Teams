# Omnera – AI-Powered Instagram Automation Agent

An intelligent Instagram automation system that simplifies social media management using AI-powered content generation and workflow automation.

Omnera combines **n8n, Groq LLM, Python, and the Instagram Graph API** to generate Instagram content, obtain human approval through Telegram, and automate publishing.

## 🚀 Features

- **AI Content Generation:** Generates engaging Instagram captions and post content using Groq LLM.
- **Workflow Automation:** Uses n8n to coordinate and automate the content creation process.
- **Human Approval:** Sends generated content to Telegram for review and approval before publishing.
- **Instagram Integration:** Connects with Instagram through the Instagram Graph API.
- **Image Integration:** Supports image sourcing through Pexels and image hosting through ImgBB.
- **Reduced Manual Work:** Streamlines repetitive social media management tasks.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Groq API | AI-powered content generation |
| Python | Backend logic and integrations |
| Flask | Backend API support |
| Telegram Bot API | Human approval workflow |
| Instagram Graph API | Instagram publishing |
| Pexels API | Image sourcing |
| ImgBB API | Image hosting |

## 🔄 How It Works

1. The automation workflow starts in n8n.
2. Groq AI generates Instagram content and captions.
3. Relevant images are sourced using the configured image integration.
4. The generated content is sent to Telegram for human review.
5. The user approves or rejects the content.
6. Approved content is published to Instagram through the Instagram Graph API.

## 🏗️ Project Architecture

```text
          Content Automation
                  |
                  v
             n8n Workflow
                  |
                  v
            Groq AI (LLM)
                  |
                  v
        Caption & Content Generation
                  |
                  v
          Image Integration
           (Pexels / ImgBB)
                  |
                  v
          Telegram Approval
                  |
             +----+----+
             |         |
           Approve    Reject
             |
             v
       Instagram Graph API
             |
             v
       Instagram Publishing
```

## ⚙️ Requirements

Before setting up the project, make sure you have:

- Python installed
- n8n installed or an accessible n8n instance
- Groq API key
- Telegram Bot Token
- Instagram Professional Account
- Meta Developer App with the required Instagram permissions
- Pexels API key and ImgBB API key, if using those integrations

## 📥 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/prithivirajr203-pixel/Omnera-Insta-Agent.git
```

### 2. Navigate to the Project Folder

```bash
cd Omnera-Insta-Agent
```

### 3. Extract Project Files

Extract the provided ZIP archive if it contains additional source files or resources.

### 4. Configure API Credentials

Set up the required API credentials in your environment or n8n credentials manager:

- Groq API Key
- Telegram Bot Token
- Instagram Access Token
- Instagram Account ID
- Pexels API Key
- ImgBB API Key

Never publish API keys, access tokens, passwords, or private credentials in a public repository.

### 5. Import the n8n Workflow

1. Open your n8n instance.
2. Navigate to Workflows.
3. Select Import from File.
4. Import the provided `Omnera (2).json` workflow.
5. Configure the required credentials.
6. Test the workflow before activating it.

## 🔐 Security

- Keep API keys and access tokens private.
- Use environment variables or secure credential storage.
- Never commit `.env` files containing real credentials.
- Review Instagram permissions before enabling publishing.

## 🎯 Project Objective

The objective of Omnera is to simplify Instagram content management by combining AI-generated content, automated workflows, and human approval into a single intelligent automation system.

## 👨‍💻 Developer

**R. Prithiviraj**

- GitHub: https://github.com/prithvirajr203-pixel
- LinkedIn: https://www.linkedin.com/in/prithiviraj-r-5999362a3/

---

**Omnera – Making Instagram Management Smarter with AI Automation.**
