# 🤖 TalentScout Hiring Assistant

<div align="center">

### 🌐 **Live Demo & Resources**

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Try_Now-success?style=for-the-badge&logo=streamlit)](https://talentscouts-hiring-assistant.streamlit.app)
[![Demo Video](https://img.shields.io/badge/🎬_Demo_Video-Watch_Now-red?style=for-the-badge&logo=youtube)](https://youtu.be/lrc5D28AdkU)

**Experience the AI-powered hiring process in action!**

</div>

</div>


<div align="center">

![TalentScout Logo](https://img.shields.io/badge/TalentScout-AI%20Hiring%20Assistant-blue?style=for-the-badge&logo=robot)
![Python](https://img.shields.io/badge/Python-3.9+-green?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red?style=for-the-badge&logo=streamlit)
![GDPR](https://img.shields.io/badge/GDPR-Compliant-success?style=for-the-badge&logo=shield)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**An AI-Powered Hiring Assistant for Automated Candidate Screening & Structured Data Workflows**

---

## 📋 Table of Contents

- [🌟 Project Overview](#-project-overview)
- [✨ Key Features & Capabilities](#-key-features--capabilities)
- [🚀 Quick Start](#-quick-start)
- [📖 Installation Instructions](#-installation-instructions)
- [🎯 Usage Guide](#-usage-guide)
- [🏗️ Technical Details](#️-technical-details)
- [🧠 Prompt Design](#-prompt-design)
- [🚧 Challenges & Solutions](#-challenges--solutions)
- [📊 Performance Metrics](#-performance-metrics)
- [🔒 Privacy and Data Protection](#-privacy-and-data-protection)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---


## 🌟 Project Overview

**TalentScout Hiring Assistant** is an AI-powered candidate screening application built using Python, Streamlit, and Groq API. It automates the initial HR screening process through contextual conversations, candidate profiling, and role-specific technical assessments.

The application uses Llama 3.1 8B Instant to conduct structured screening conversations, collect candidate information, and generate technical questions based on the candidate's desired role, experience level, and technology stack.

### 🎯 Key Objectives

- Automate repetitive initial HR screening conversations.
- Collect and validate structured candidate information.
- Generate role-specific technical and behavioral questions.
- Streamline candidate data management through Google Sheets integration.
- Incorporate privacy-focused data handling and encryption.

### 🏗️ Core Capabilities

1. **LLM-Powered Conversations:** Context-aware screening conversations using Groq API.
2. **Dynamic Question Generation:** Role- and experience-specific technical questions.
3. **Candidate Profiling:** Structured collection of education, experience, and technical skills.
4. **Data Integration:** Candidate information export through Google Sheets API.
5. **Privacy Controls:** Consent management and encryption of sensitive candidate information.


---


## ✨ Key Features & Capabilities

### 🤖 AI-Powered Screening
- Context-aware conversations powered by Groq API and Llama 3.1 8B Instant.
- Dynamic technical question generation based on job role and experience.
- Structured candidate screening with conversational follow-ups.

### 📊 Candidate Data Management
- Collection of personal, educational, and professional information.
- Input validation using Pydantic.
- Google Sheets API integration for candidate data storage and reporting.

### 🧠 Assessment Features
- Role-specific technical question generation.
- Behavioral screening questions.
- TextBlob-based sentiment analysis of candidate responses.

### 🔐 Privacy and Security
- Candidate consent management.
- Fernet-based encryption of sensitive candidate information.
- Environment-based configuration for API keys and credentials.
- Privacy-focused candidate data handling.

---

## 🚀 Quick Start

### **⚡ 5-Minute Setup**

```bash

# Clone the repository
git clone https://github.com/Shriket/TalentscoutAgent.git

# Navigate to the project directory
cd TalentscoutAgent

# Create virtual environment
python -m venv talentscout-env

# Activate environment (Windows)
talentscout-env\Scripts\activate

# Activate environment (macOS/Linux)
source talentscout-env/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Create a .env file using .env.example

# Run the application
streamlit run main.py

```

🎉 **That's it!** Your TalentScout instance is now running at `http://localhost:8501`

---

## 📖 Installation Instructions

### **📋 Prerequisites**

- **Python**: 3.9 or higher
- **Operating System**: Windows, macOS, or Linux
- **Memory**: Minimum 4GB RAM recommended
- **Storage**: 500MB free space
- **Internet**: Stable connection for API calls

### **🔧 Detailed Installation Steps**

#### **Step 1: Environment Setup**

```bash
# Create virtual environment (highly recommended)
python -m venv talentscout-env

# Activate virtual environment
# Windows:
talentscout-env\Scripts\activate
# macOS/Linux:
source talentscout-env/bin/activate
```

#### **Step 2: Install Dependencies**

```bash
# Install all required packages
pip install -r requirements.txt

# Verify installation
python -c "import streamlit; print('✅ Streamlit version:', streamlit.__version__)"
python -c "import groq; print('✅ Groq client installed successfully')"
```

#### **Step 3: API Keys Configuration**

Create a `.env` file in the project root directory:

```env
# AI Configuration
GROQ_API_KEY=gsk_your_groq_api_key_here
GROQ_MODEL=llama-3.1-8b-instant

# Google Sheets Integration
GOOGLE_SHEET_ID=your_google_sheet_id_here
GOOGLE_SERVICE_ACCOUNT_JSON='{"type": "service_account", "project_id": "your-project", ...}'

# Security Keys (generate strong keys)
SECRET_KEY=your-secret-key-minimum-32-characters-long
ENCRYPTION_KEY=your-fernet-encryption-key-32-bytes

# Application Settings
APP_ENV=development
DEBUG_MODE=True
LOG_LEVEL=INFO
```

#### **Step 4: Google Sheets Setup**

1. **Create Google Cloud Project**:
   - Visit [Google Cloud Console](https://console.cloud.google.com/)
   - Create new project: "TalentScout-Hiring"
   - Enable Google Sheets API

2. **Create Service Account**:
   - Navigate to IAM & Admin > Service Accounts
   - Create service account: "talentscout-sheets-service"
   - Download JSON key file
   - Copy JSON content to `GOOGLE_SERVICE_ACCOUNT_JSON` in `.env`

3. **Setup Google Sheet**:
   - Create new Google Sheet: "TalentScout Candidate Data"
   - Share sheet with service account email (Editor permissions)
   - Copy Sheet ID from URL and add to `.env`

#### **Step 5: Launch Application**

```bash
# Test configuration
python -c "from src.config.settings import Settings; print('✅ Configuration loaded successfully')"

# Run application
streamlit run main.py

# Application will be available at: http://localhost:8501
```

---

## 🎯 Usage Guide

### **👤 For HR Professionals**

#### **🎬 Conducting an Interview**

1. **Launch Application**: Open browser to `http://localhost:8501`
2. **Privacy Consent**: Candidate reviews and accepts privacy policy
3. **Personal Information**: System collects basic candidate details
4. **Educational Background**: Graduation year and academic performance
5. **Professional Profile**: Experience, skills, and career goals
6. **Technical Assessment**: Role-specific technical questions (5-6 questions)
7. **Behavioral Questions**: Work experience and motivation assessment
8. **Interview Summary**: Complete profile generation and data export

#### **📊 Interview Process Flow**

```
Candidate Arrives → Privacy Consent → Personal Information → 
Educational Background → Professional Experience → Technical Skills → 
Technical Assessment → Behavioral Questions → Interview Summary → 
Data Export to Google Sheets
```

#### **📈 Accessing Results**

- **Google Sheets**: Real-time data export with 21+ candidate fields
- **Sentiment Analysis**: Behavioral assessment scores and communication style
- **Technical Evaluation**: Detailed responses to role-specific questions
- **Compliance Reports**: GDPR audit trails and consent management records

### **👨‍💻 For Developers**

#### **🔧 Development Workflow**

```bash
# Run comprehensive tests
python test_real_sheets_save.py

# Run automated interview simulation
python final_test.py

# Check code quality
flake8 src/
black src/

# Generate documentation
sphinx-build -b html docs/ docs/_build/
```

#### **🧪 Testing the System**

```bash
# Test Google Sheets integration
python test_sheets_connection.py

# Run end-to-end interview simulation
python final_test.py

# Expected output format:
# Q1 bot: What's your full name?
# A1 user: John Smith
# Q2 bot: What's your email address?
# A2 user: john.smith@email.com
# ... (complete interview flow)
```

---

## 🏗️ Technical Details

### **🎯 System Architecture**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend UI   │    │  Business Logic │    │   Data Layer    │
│   (Streamlit)   │◄──►│   (Managers)    │◄──►│  (Handlers)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ GDPR Compliance │    │   LLM Handler   │    │ Google Sheets   │
│    Module       │    │  (Groq API)     │    │     API         │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### **📚 Libraries and Dependencies**

#### **Core Framework**
- **Streamlit** (1.28+): Web application framework for rapid UI development
- **Python** (3.9+): Primary programming language with modern features

#### **AI and Machine Learning**
- **Groq API**: High-performance LLM inference with Llama-3.1-8b-instant model
- **TextBlob**: Natural language processing for sentiment analysis

#### **Data Management**
- **Pydantic** (2.0+): Data validation and serialization with type hints
- **Google Sheets API**: Cloud-based data storage and real-time synchronization
- **Pandas**: Data manipulation and analysis

#### **Security and Compliance**
- **Cryptography**: AES-128 (Fernet) encryption for sensitive data protection
- **Python-dotenv**: Secure environment variable management
- **Logging**: Comprehensive audit trail and error tracking

#### **Testing and Quality**
- **Pytest**: Comprehensive testing framework
- **Black**: Code formatting and style consistency
- **Flake8**: Code linting and quality checks

### **🔧 Architectural Decisions**

#### **1. Modular Design Pattern**
```python
src/
├── chatbot/           # Conversation logic and AI integration
├── data/              # Data models and validation
├── ui/                # User interface components
├── utils/             # Utility functions and GDPR compliance
└── config/            # Settings and prompt templates
```

#### **2. State Management**
- **Streamlit Session State**: Maintains conversation context across interactions
- **Pydantic Models**: Ensures data integrity and type safety
- **Enum-based States**: Clear conversation flow management

#### **3. API Integration Strategy**
- **Groq API**: Chosen for high-performance LLM inference with low latency
- **Google Sheets API**: Selected for real-time collaboration and accessibility
- **Service Account Authentication**: Secure, scalable access control

#### **4. Performance Optimization**
- **Async Processing**: Non-blocking operations for better user experience
- **Caching Strategy**: Efficient prompt and response caching
- **Error Handling**: Graceful degradation and retry mechanisms

### **📊 Data Models**

#### **Candidate Information Schema**
```python
class CandidateInfo(BaseModel):
    # Personal Information (21+ fields)
    full_name: str
    email: EmailStr
    phone: str
    gender: str
    date_of_birth: str
    current_location: str
    
    # Educational Background
    graduation_year: int
    cgpa_10th: float
    cgpa_12th: float
    cgpa_degree: float
    
    # Professional Profile
    experience_years: int
    desired_positions: str
    tech_stack: str
    work_experience: Optional[str]
    why_good_candidate: Optional[str]
    
    # Technical Assessment
    technical_questions: Optional[str]
    candidate_responses: Optional[str]
    questions_answered: str = "0/0"
    
    # Analytics and Metadata
    sentiment_score: Optional[float]
    interview_date: Optional[str]
    interview_duration: Optional[str]
    completion_status: str = "In Progress"
```

---

## 🧠 Prompt Design

### **🎯 Prompt Engineering Strategy**

Our AI system uses carefully crafted prompts to ensure natural, contextual conversations while maintaining professional assessment standards. The prompt design follows a multi-layered approach:

#### **🏗️ Prompt Architecture**

```python
# Base System Prompt Template
SYSTEM_PROMPT = """
You are a professional, friendly HR interviewer conducting a candidate screening interview.

Your role:
- Conduct a structured interview to collect candidate information
- Ask clear, professional questions
- Validate responses and provide helpful feedback
- Maintain a supportive and encouraging tone
- Guide candidates through the process step-by-step

Conversation Guidelines:
- Be concise and clear in your questions
- Show empathy for nervous candidates
- Provide context for why information is needed
- Offer help if candidates seem confused
- Maintain professional boundaries
"""
```

#### **🎨 Prompt Design Principles**

1. **Context Awareness**: Prompts adapt based on candidate responses and conversation history
2. **Progressive Difficulty**: Technical questions scale with declared experience level
3. **Role Specificity**: Customized content for different job positions and tech stacks
4. **Empathetic Communication**: Supportive tone for nervous or uncertain candidates
5. **Cultural Sensitivity**: Inclusive language that works across different backgrounds

#### **📝 Information Gathering Prompts**

```python
# Personal Information Collection
INFO_PROMPTS = {
    'greeting': """
    Hello! 👋 Welcome to the TalentScout interview process. 
    I'm here to learn about your background and skills. 
    The entire process takes about 5-10 minutes. 
    Are you ready to get started?
    """,
    
    'full_name': """
    Great! Let's start with your full name. 
    Please provide your first and last name.
    """,
    
    'email': """
    What's your email address? 
    This will be used for follow-up communications.
    """,
    
    'experience_validation': """
    I notice you mentioned {years} years of experience. 
    Could you briefly describe your work experience? 
    This helps me ask more relevant technical questions.
    """
}
```

#### **🔧 Technical Question Generation**

```python
# Role-Specific Question Templates
TECHNICAL_PROMPTS = {
    'data_analyst': {
        'junior': [
            "Explain the difference between a primary key and a foreign key in databases.",
            "How would you handle missing values in a dataset?",
            "What's the difference between INNER JOIN and LEFT JOIN in SQL?"
        ],
        'mid': [
            "Describe your approach to data cleaning and preprocessing.",
            "How would you optimize a slow-running SQL query?",
            "Explain the concept of data normalization and when to use it."
        ],
        'senior': [
            "Design a data pipeline for real-time analytics processing.",
            "How would you implement data quality monitoring in production?",
            "Describe your approach to A/B testing analysis and statistical significance."
        ]
    }
}
```

#### **🤖 Dynamic Question Generation**

```python
# AI-Powered Question Customization
QUESTION_GENERATION_PROMPT = """
Generate a technical interview question for a {role} position.

Candidate Profile:
- Role: {desired_position}
- Experience Level: {experience_level}
- Tech Stack: {tech_stack}
- Years of Experience: {experience_years}

Requirements:
1. Question should match their declared skill level
2. Must be relevant to their tech stack: {tech_stack}
3. Should be answerable in 2-3 minutes
4. Include practical, scenario-based elements
5. Progressive difficulty based on experience

Format: Provide one clear, specific question that tests both knowledge and practical application.
"""
```

---

## 🚧 Challenges & Solutions

### **🎯 Development Journey**

Building TalentScout presented unique challenges that required innovative solutions:

#### **Challenge 1: Natural Conversation Flow**

**🔴 Problem**: Creating human-like, contextual conversations while maintaining structured data collection and professional assessment standards.

**💡 Solution Approach**:
- **State-Based Architecture**: Implemented finite state machine for conversation flow
- **Context Preservation**: Maintained conversation history and candidate profile throughout session
- **Adaptive Responses**: Dynamic prompt generation based on user responses and experience level
- **Empathetic Error Handling**: Supportive feedback for incomplete or unclear responses

**🛠️ Technical Implementation**:
```python
class ConversationManager:
    def __init__(self, session_state):
        self.state = ConversationState.GREETING
        self.context = {}
        self.conversation_history = []
    
    def process_user_input(self, user_input: str) -> str:
        # Context-aware response generation
        if self.is_clarification_request(user_input):
            return self.provide_clarification()
        elif self.is_incomplete_answer(user_input):
            return self.request_more_details()
        else:
            return self.process_valid_input(user_input)
```

**📈 Impact**: Provides smooth interview experience with natural conversation flow and comprehensive candidate assessment


#### **Challenge 2: Privacy-Focused Data Handling**

**🔴 Problem:** Handling sensitive candidate information while maintaining data protection and transparency.

**💡 Solution Approach:**
- Implemented candidate consent collection before screening.
- Used Fernet encryption to protect sensitive candidate information.
- Integrated environment variables for secure credential configuration.
- Added structured candidate data validation.
- Incorporated consent and activity logging.

**🛠️ Technical Implementation:**
- Python Cryptography (Fernet)
- Environment-based configuration
- Pydantic data validation
- Consent management workflows

** 📈 Outcome:** Established privacy-focused data handling mechanisms and structured candidate information management.


#### **Challenge 3: Real-Time Data Validation**

**🔴 Problem**: Validating diverse user inputs while providing helpful, non-frustrating feedback that guides users toward correct responses.

**💡 Solution Approach**:
- **Intelligent Validation**: Context-aware validation rules with smart error messages
- **Progressive Validation**: Guide users step-by-step rather than rejecting outright
- **Auto-Correction**: Automatic fixing of common mistakes (e.g., email semicolon → dot)
- **Helpful Suggestions**: Provide examples and format guidance

**🛠️ Technical Implementation**:
```python
def validate_email(self, email: str) -> tuple[bool, str]:
    # Auto-correct common mistakes
    corrected_email = email.replace(';', '.')
    
    if not self.is_valid_email_format(corrected_email):
        return False, "Please provide a valid email address (e.g., john@company.com)"
    
    return True, corrected_email
```

**📈 Impact**: Ensures accurate data collection with user-friendly validation and clear error messaging

---

## 📊 Implementation Highlights

| Feature | Implementation |
|---|---|
| LLM Integration | Groq API with Llama 3.1 8B Instant |
| Conversation Management | Context-aware screening workflow |
| Question Generation | Role- and experience-based prompts |
| Data Validation | Pydantic |
| Data Integration | Google Sheets API |
| Sentiment Analysis | TextBlob |
| Data Encryption | Fernet encryption |
| User Interface | Streamlit |

---


## 🔒 Privacy and Data Protection

TalentScout incorporates privacy-focused design principles and GDPR-informed data protection controls to support responsible handling of candidate information.

### 🛡️ Implemented Privacy Controls

| Area | Implementation |
|---|---|
| Candidate Consent | Consent collection before screening |
| Data Protection | Fernet-based encryption of sensitive information |
| Data Validation | Structured input validation using Pydantic |
| Credential Security | Environment-based API key configuration |
| Data Storage | Google Sheets API integration |
| Activity Tracking | Consent and application activity logging |

### 👤 Candidate Data Rights

The application includes workflows designed to support candidate data requests:

- **Right to Access:** Candidate data retrieval/export workflow.
- **Right to Rectification:** Data correction request workflow.
- **Right to Erasure:** Data deletion request workflow.
- **Right to Data Portability:** Structured candidate data export.

### ⚠️ Compliance Disclaimer

This project demonstrates technical privacy and data protection controls inspired by GDPR principles. It has not undergone an independent legal compliance assessment or certification. Actual GDPR compliance depends on the complete data processing environment, organizational policies, and applicable legal requirements.

*Note: Data correction and deletion requests are processed manually by administrators for security compliance.*

---

## 🤝 Contributing

We welcome contributions to TalentScout! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### **🔧 Development Setup**
```bash
# Fork and clone the repository
git clone https://github.com/Shriket/TalentscoutAgent.git
cd TalentscoutAgent

# Install development dependencies
pip install -r requirements.txt

# Run tests
python test_real_sheets_save.py

# Submit pull request
```

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Made with ❤️ by [Shriket](https://shriketraut.netlify.app/)**

[🌟 Star this repo](https://github.com/shriket/talentscout-hiring-assistant) • [🐛 Report Bug](https://github.com/shriket/talentscout-hiring-assistant/issues) • [💡 Request Feature](https://github.com/shriket/talentscout-hiring-assistant/issues)

</div>
